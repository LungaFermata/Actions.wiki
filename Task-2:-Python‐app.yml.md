For this task we are just going to utilise [inputs contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#inputs-context) to allow you to enter an arbitrary string to be 'processed' by the highly advanced hello.py.
To do so we will add inputs: as a nested mapping of workflow_dispatch, which will itself require turning workflow_dispatch from a scalar to a mapping.
inputs will then have nested mappings for any variables we want the user to define when running the workflow, for those who have forgotten this is what a nested mapping looks like.

```
inputs:
  name:
```