For this task we are just going to utilise [inputs contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#inputs-context) to allow you to enter an arbitrary string to be 'processed' by the highly advanced hello.py.
To do so we will add `inputs:` as a nested mapping of workflow_dispatch, which will itself require turning workflow_dispatch from a scalar to a mapping.
`inputs:` will then have nested mappings for each variables we want the user to define when running the workflow, for those who have forgotten this is what a nested mapping looks like.

```
inputs:
  name:
    required: true
    type: string
```
This example would result in a context which can be accessed as `${{ inputs.name }}` and the user is prompted to enter as a string, you can also add other attributes to the context such as  but adding in the same with the type: attribute
Now before we use this context we are going to sanitise it.
When GitHub runs an action it processed and substitutes the contents of `${{ }}` before executing the command it is contained in.
This means that if handled carelessly it can be vulnerable to script injection.
We're going to avoid this by using an environmental variable that contains the context so it is substituted during command execution rather than beforehand.

```
- name: Run python file 
  env:
    name: ${{ inputs.name }}
```
Now `$name` can be used during the step, remember to quote it to avoid splitting.

When complete the workflow should now ask you to enter a string when trying to run it, and the output of the "Run python file" step should include the entered string.

<img width="917" height="394" alt="msedge_K584nhh00U" src="https://github.com/user-attachments/assets/805411fa-a84c-40f5-84f8-e6e5f4486066" />
