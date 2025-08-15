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

### `runfunc` function

### Settings Files

## Submit

### Monitoring

### Re-running Failures

## Data Transfer to Fermilab

### Using Globus

### Globus Data Transfer Node, Declaring Files to SAM