# Running Production Jobs

This page outlines the major considerations for running production jobs.

## Workflow Script

Running jobs with `sbnd_parsl` requires users to write a short workflow script. The script is written in Python and contains a few sections:

- `main` function
- `WorkflowExecutor` subclass
- `runfunc`

The main function is the usual entry point into the workflow script and loads the workflow configuration (see [Settings Files](#settings-files)). This typically does not vary between workflows, aside from the specific `WorkflowExecutor` used.

The `WorkflowExecutor` subclass contains all the information necessary for setting up and running a workflow. This includes lists of `.fcl` files, the order of the workflow stages, and the input source (if any). The complete program execution will consist of multiple runs of a single workflow, e.g., _N_ copies of a sequence of stages. This subclass must implement a `setup_single_workflow` function that returns a `Workflow` object, see [`setup_single_workflow` function](#setup-single-workflow-function).

Finally, the script should define a `runfunc`. This is the block of code that is executed when each workflow stage runs. This function can implement logic based on the type of stage. During the workflow, the return value of this function is automatically passed as input to any dependent stages, so that outputs from one stage become the inputs to the next. See [`runfunc` function](#runfunc-function) for details.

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
        runfunc_ = functools.partial(runfunc, executor=self)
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

- The function signature: The `iteration` argument is the subrun number. This is useful for placing outputs into distinct directories. The `input_files` argument is specifically for workflows that process a list of files from the filesystem or a text file, and can be left `None` for Monte Carlo workflows. Finally, the `last_file` argument is a special hook to control the workflow execution order. Generally, it should not be used unless outputs are required in a certain order.
- The `workflow` object: Workflow stages are added to this, and it is returned at the end of the function. It gets a list of `.fcl` files from the `WorkflowExecutor` object that runs the workflow.
- `Stage` objects: These are added to the workflow, and correspond to different `.fcl` files (see [Settings Files](#settings-files)). Each `Stage` object should be defined in reverse order, i.e., the final stage first, then the preceding stage, etc. The final stage is added to the `Workflow` object with a special function `add_final_stage`. There can be multiple final stages, as long as they do not depend on one another.

The `Stage` objects may be created automatically during the workflow. In the above example, we specify a `CAF` stage and a few `RECO2` stages only. During the workflow, if the `RECO2` stage is found to be missing a parent, a `RECO1` stage will be automatically created (`RECO1` is chosen based on `self.stage_order`). This continues until the end of the `stage_order` list is reached, or a stage that does not require any inputs, e.g., a generator stage, is created.

Each intermediate `Stage` object is linked to its parents using the `add_parents` method. This method can accept a single `Stage` object or a list of `Stage` objects.

Typically, the workflow author will want each `Stage` to execute in a separate directory. This can be accomplished by setting the `run_dir` attribute of the `Stage`. In the above example, the `iteration` variable is used to create a unique run directory for each `Stage`.

### `runfunc` function

### Settings Files

## Submit

### Monitoring

### Re-running Failures

## Data Transfer to Fermilab

### Using Globus

### Globus Data Transfer Node, Declaring Files to SAM