# Running Production Jobs

This page outlines the major considerations for running production jobs.

## Workflow Script

Running jobs with `sbnd_parsl` requires users to write a short workflow script. The script is written in Python and contains a few sections:

- `main` function
- `WorkflowExecutor` subclass
- `runfunc`

The main function is the usual entry point into the workflow script and loads the workflow configuration (see [Settings Files](#settings-files)). This typically does not vary between workflows, aside from the specific `WorkflowExecutor` used.

The `WorkflowExecutor` subclass contains all the information necessary for setting up and running a workflow. This includes lists of `.fcl` files, the order of the workflow stages, and the input source (if any). The complete program execution will consist of multiple runs of a single workflow, e.g., _N_ copies of a sequence of stages. This subclass must implement a `setup_single_workflow` function that returns a `Workflow` object, see [`setup_single_workflow` function](#setup-single-workflow-function).

Finally, and optionally, the script should define a `runfunc`. This is the block of code that is executed when each workflow stage runs. This function can implement logic based on the type of stage. During the workflow, the return value of this function is automatically passed as input to any dependent stages, so that outputs from one stage become the inputs to the next. See [`runfunc` function](#runfunc-function) for details. A `runfunc` for Monte Carlo productions (`mc_runfunc`) is included in `sbnd_parsl` and does not need to be written by the user.

### `setup_single_workflow` function

Below is an example `setup_single_workflow` function that creates a CAF file from a user-specified number of "Reco2" files:

```python
class CAFFromGenExecutor(WorkflowExecutor):
    def __init__(self):
        super().__init__(settings)
        self.stage_order = [DefaultStageTypes.GEN, DefaultStageTypes.G4, DefaultStageTypes.DETSIM, \
            DefaultStageTypes.RECO1, DefaultStageTypes.RECO2, DefaultStageTypes.CAF]
        ...
    
    def setup_single_workflow(self, iteration: int, input_files=None, last_file=None):
        workflow = Workflow(self.stage_order, default_fcls=self.fcls)
        runfunc_ = functools.partial(mc_runfunc, executor=self)
        s = Stage(DefaultStageTypes.CAF)
        s.run_dir = get_caf_dir(self.output_dir, iteration)
        workflow.add_final_stage(s)
        s.runfunc = runfunc_

        for i in range(self.subruns_per_caf):
            inst = iteration * self.subruns_per_caf + i
            # create reco2 file from MC, only need to specify the last stage
            # since there are no inputs
            s2 = Stage(DefaultStageTypes.RECO2)
            s.add_parents(s2, workflow.default_fcls)

            # each reco2 file will have its own directory
            s2.run_dir = get_subrun_dir(self.output_dir, inst)

        return workflow
```

There are some key points for writing this function:

- The function signature: The `iteration` argument is the subrun number. This is useful for placing outputs into distinct directories. The `input_files` argument is specifically for workflows that process a list of files from the filesystem or a text file, and can be left `None` for Monte Carlo workflows. Finally, the `last_file` argument is a special hook to control the workflow execution order. Generally, it should not be used unless the subruns are required to be run in a certain order.
- The `workflow` object: Workflow stages are added to this, and it is returned at the end of the function. It gets a list of `.fcl` files from the `WorkflowExecutor` object that runs the workflow.
- `Stage` objects: These are added to the workflow, and correspond to different `.fcl` files (see [Settings Files](#settings-files)). Each `Stage` object should be defined in reverse order, i.e., the final stage first, then the preceding stage, etc. The final stage is added to the `Workflow` object with a special function `add_final_stage`. There can be multiple final stages, as long as they do not depend on one another.

The `Stage` objects may be created automatically during the workflow. In the above example, we specify a `CAF` stage and a few `RECO2` stages only. During the workflow, if the `RECO2` stage is found to be missing a parent, a `RECO1` stage will be automatically created (`RECO1` is chosen based on `self.stage_order`). This continues until the end of the `stage_order` list is reached, or a stage that does not require any inputs, e.g., a generator stage, is created. In the case that the `Stage` is created automatically, it inherits its child `Stage`'s `runfunc` and `run_dir`.

Each intermediate `Stage` object is linked to its parents using the `add_parents` method. This method can accept a single `Stage` object or a list of `Stage` objects.

Typically, the workflow author will want each `Stage` to execute in a separate directory. This can be accomplished by setting the `run_dir` attribute of the `Stage`. In the above example, the `iteration` variable is used to create a unique run directory for each `Stage`.

### `runfunc` function

The `runfunc` can be nearly arbitrary, though there are often a list of features necessary for production jobs:
- Move the final output files to their own directory
- The option to combine stages into a single task (e.g., if you want to only keep the last file of a sequence of stages)
- Run pre- or post- scripts. A common example is for file metadata generation
- Track task status

The fully featured `mc_runfunc` looks like this:

```python
def mc_runfunc(self, fcl, inputs, run_dir, executor, last_file=None, nevts=-1, nskip=0):
    """Method bound to each Stage object and run during workflow execution."""

    run_dir.mkdir(parents=True, exist_ok=True)

    # decode stage takes a string filename
    if self.stage_type != DefaultStageTypes.GEN:
        first_file_name = None
        if not isinstance(inputs[0][0], parsl.app.futures.DataFuture):
            first_file_name = inputs[0][0].name
        else:
            first_file_name = inputs[0][0].filename

    if self.stage_type != DefaultStageTypes.CAF:
        # from string or posixpath input
        output_filename = ''.join([
            str(self.stage_type.name), '-',
            hash_name(os.path.basename(fcl) + executor.name_salt + str(executor.lar_run_counter)),
            ".root"
        ])
    else:
        output_filename = os.path.splitext(os.path.basename(first_file_name))[0] + '.flat.caf.root'

    output_dir = executor.output_dir / self.stage_type.name / f'{1000*(executor.lar_run_counter // 1000):06d}' \
            / f'{100*(executor.lar_run_counter // 100):06d}'
    executor.lar_run_counter += 1
    output_dir.mkdir(parents=True, exist_ok=True)

    output_file = output_dir / output_filename
    output_file_arg_str = ''
    if self.stage_type != DefaultStageTypes.CAF:
        output_file_arg_str = f'--output {str(output_file)}'


    input_file_arg_str = ''
    parent_cmd = ''
    dummy_input = None
    if last_file is not None:
        dummy_input = last_file[0][0]
    input_arg = [str(fcl), dummy_input]

    if inputs is not None:
        input_files = list(itertools.chain.from_iterable(inputs[0::2]))
        parent_cmds = '&&'.join(inputs[1::2])
        input_file_arg_str = \
            ' '.join([f'-s {str(file)}' if not isinstance(file, parsl.app.futures.DataFuture) else f'-s {str(file.filepath)}' for file in input_files])
        input_arg += [str(f) if not isinstance(f, parsl.app.futures.DataFuture) else f for f in input_files]

    cmd = f'mkdir -p {run_dir} && cd {run_dir} && lar -c {fcl} {input_file_arg_str} {output_file_arg_str} --nevts={executor.larsoft_opts["nevts"]}'

    if parent_cmd != '':
        cmd = ' && '.join([parent_cmd, cmd])

    if self.combine:
        # don't submit work, just forward commands to the next task
        return [[output_file], cmd]

    mg_cmd = ''
    if self.stage_type == DefaultStageTypes.GEN:
        executor.unique_run_number += 1
        run_number = 1 + (executor.unique_run_number // 100)
        subrun_number = executor.unique_run_number % 100
        mg_cmd = '\n'.join([mg_cmd,
            f'echo "source.firstRun: {run_number}" >> {os.path.basename(fcl)}',
            f'echo "source.firstSubRun: {subrun_number}" >> {os.path.basename(fcl)}',
            f'''echo "physics.producers.generator.FluxSearchPaths: \\"/lus/flare/projects/neutrinoGPU/simulation_inputs/FluxFiles/\\"" >> {os.path.basename(fcl)}''',
            f'''echo "physics.producers.corsika.ShowerInputFiles: [ \\"/lus/flare/projects/neutrinoGPU/simulation_inputs/CorsikaDBFiles/p_showers_*.db\\" ]" >> {os.path.basename(fcl)}''',
            f'''echo "physics.producers.corsika.ShowerCopyType: \\"DIRECT\\"" >> {os.path.basename(fcl)}''',
        ])
        mg_cmd += '\n'
    mg_cmd += executor.meta.run_cmd(
        output_filename + '.json', os.path.basename(fcl), check_exists=False)

    future = fcl_future(
        workdir = str(run_dir),
        stdout = str(run_dir / output_filename.replace(".root", ".out")),
        stderr = str(run_dir / output_filename.replace(".root", ".err")),
        template = CMD_TEMPLATE_CONTAINER,
        cmd = cmd,
        larsoft_opts = executor.larsoft_opts,
        inputs = input_arg,
        outputs = [File(str(output_file))],
        pre_job_hook = mg_cmd
    )

    # this modifies the list passed in by WorkflowExecutor
    executor.futures.append(future.outputs[0])

    return [future.outputs, '']
```

While lengthy, at its core, it is primarily setting up file paths for running a command (in this case, `lar`). Surrounding blocks of code are used to modify the .fcl before the run, or modify the command that gets run. The return value at the end of the function `[future.outputs, '']`, simply passes the output file and an empty command to the next stage. If the `Stage` is to be combined with the next stage, instead, its command is passed to the next `Stage` and prepended to that `Stage`'s command. This `runfunc` will work for most Monte Carlo productions.

Work is submitted to the machines once `future = fcl_future(...)` is called. Note that the `outputs` argument of this call wraps the `output_file` (just the name of the file to be created) within a Parsl `File` object. This turns the call into a "future". Parsl handles scheduling the execution order of futures, such that they are not run until their dependencies are complete.

Note that the `runfunc` is defined in the global scope of the program, despite having `self` as its first argument. The `runfunc` is bound to the `Stage` objects are runtime and so `self` references whichever `Stage` is calling `runfunc`. This allows for implementing different logic based on the `Stage`'s type -- in the above example, we prepend some lines that modify paths in the `.fcl` file if the stage has a `GEN` type, and modify the command used if the `Stage` has a `CAF` type.

Users only need to write their own `runfunc` when the logic of what to do at a given stage changes, i.e., changing which stages are run in the workflow, or the order of stages run in the workflow, does not typically require changing the `runfunc`.

### Settings Files

Workflows are configured by `.json` files found within the `settings/` subdirectory of `sbnd_parsl`. The user should specify a unique output directory for each production run, and should use the `nsubruns` setting to control the number of times the `setup_single_workflow` function is run. Users should consult the [ALCF "Running Jobs" instructions](https://docs.alcf.anl.gov/polaris/running-jobs/) for information on how to configure the `queue` settings. Additional settings are passed into the `WorkflowExecutor` and can be specific to the particular workflow program.

## Submit

TODO

### Monitoring

TODO

### Re-running Failures

TODO

## Data Transfer to Fermilab

At the time of writing, data transfer from Argonne to Fermilab involves two steps: A transfer to a GLOBUS endpoint machine at Fermilab, followed by a transfer from the endpoint to dCache locations.

Before beginning, be sure you have an active account at ALCF and a Fermilab services account. You must also be added to the .k5login file of the `sbnd` user on the `if-globusdtn-01 machine` at Fermilab.

### Using Globus

Log in to the [Globus web app](https://app.globus.org/) to move files from Argonne to the Fermilab endpoint machine. In the Globus web app file manager, change the view to show two side-by-side panes. In one pane, search for the "CephFS {experiment} Collection FNAL" endpoint and navigate to `/srv/globus/{experiment}`. Create sub-directories here as needed. In the other pane, open the "alcf#dtn_eagle" endpoint and navigate to the files you wish to transfer. Select all the files or folders to be transferred. When the panes show the selected source files and destination location, press "Start" from the alcf#dtn_eagle pane to begin transferring.

Note that the Globus endpoint machine has limited disk space (~tens of TB) at `/srv/globus`. It may be necessary to transfer large data sets over Globus in batches, making sure to transfer each batch to dCache before clearing files from the Globus endpoint machine.

### Globus endpoint machine, Declaring Files to SAM

Log in as the `sbnd` user to the Globus endpoint machine `if-globusdtn-01.fnal.gov`. Transferring files to dCache from the Globus endpoint machine at Fermilab is managed via a Python program [sam_declare.py](https://github.com/SBN-ALCF/sam_globus_keepup/blob/main/tools/sam_declare/sam_declare.py) which is part of the `sam_globus_keepup` repository, and is installed in the `sbnd` user's home directory. The program checks for files in a directory with associated `.json` metadata files and queues them for transfer to dCache. Modify the `update_metadata` function of the program with any desired overrides to the metadata fields. If the `-d` flag is specified, transferred files and their associated `.json` metadata files are deleted upon successful transfer, or if the file is already present on dCache. This option is recommended to make sure the Globus endpoint machine's disk does not fill up.