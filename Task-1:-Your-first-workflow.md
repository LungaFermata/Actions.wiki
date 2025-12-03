# Step 1: Fork this repository
Starting simple we are going to fork this repository, this task isn't actually going to use anything inside the repository but doing it now ensures that all the workflows that you interact with during this workshop are in the same place.
Navigate to the code tab of this repository and then click the button on the top right labelled "Fork".

<img width="1228" height="201" alt="msedge_qhqhgyDvkR" src="https://github.com/user-attachments/assets/85f36b5d-f182-4f06-a03a-f2bac301b310" />

You can change the fields on the next page if you wish or simply click the "Create fork" button on the bottom right.

<img width="752" height="561" alt="msedge_cfTDrADj4X" src="https://github.com/user-attachments/assets/343947ba-340a-48d1-9309-62fb0dba56ef" />

Once you have done so you will be automatically navigated to your own fork of this repository.


# Step 2: Create a new workflow
Navigate to the "Actions" tab of your repo and enable the workflows in the repository.
Then click the "New workflow" button top left.

<img width="608" height="252" alt="msedge_N65tisuAhy" src="https://github.com/user-attachments/assets/2e43cc2d-0722-4c56-b507-590965c6d708" />

This page shows you pre-made workflows that may be relevant to the repository based on the types of files it contains, in this case C and Python files.
You can also create a blank workflow by clicking the link up the top, but for this task we are going to start with the "Simple workflow" which you can find using the search bar.

<img width="1243" height="466" alt="msedge_a7UVP3O8Su" src="https://github.com/user-attachments/assets/af2ca757-eff0-41b8-a483-06419b496c22" />

This provides a very simple annotated workflow, take this opportunity to familiarise yourself with the structure and formatting of a workflow then rename the workflow "first.yml" at the top and click "Commit changes".

<img width="1245" height="215" alt="msedge_bqMIaY5NUA" src="https://github.com/user-attachments/assets/ecc6ca03-a01f-4ff2-9341-2b403b39d911" />

You will be prompted to create a commit of the changes, for the duration of this workshop I would recommend leaving these as default and committing directly to main.
While this isn't normally best practice it will save a lot of time for no real loss.
Once you commit the workflow will trigger due to you pushing a commit to the branch "main".
When a workflow is triggered by push it will report its status on the associated commit both on the code tab and when viewing commits

<img width="476" height="90" alt="msedge_X5puGfDfuk" src="https://github.com/user-attachments/assets/d01ee0ab-7a36-445c-b22b-3743c32e580e" />


# Step 3: Inspect the workflow run
Navigate back to the actions tab and select the workflow run to see the full summary.
The summary won't be particularly interesting here as there is only a single job so lets take select the build job for more details.
From here you can select each of the steps and see a full log of their actions and outputs.
If you expand "Set up job", and then "GITHUB_TOKEN Permissions" you will see that the token issued for this workflow has expansive write permissions by default, lets go fix that first.

<img width="357" height="357" alt="msedge_tTZqXwMuWr" src="https://github.com/user-attachments/assets/b2292f98-66b6-4c9c-b1c8-94bf0dbb4bdf" />

Go to the settings tab of the repository and go to the "Actions" -> "General" section.
Now scroll to the bottom and lock down the default permissions for workflows, this greatly reduces the impact of a vulnerable workflow.

<img width="803" height="345" alt="msedge_E936tAjBub" src="https://github.com/user-attachments/assets/24dc0046-c6d1-40f6-8c16-25f06b22d131" />


# Step 4: Editing your workflow
Now that we know it works, and we've fixed that issue with permissions lets make each workflow run include the user who triggered it and remove all the trigger conditions other than workflow_dispatch.
To do the first we are going to add the `run-name:` key after naming the workflow and then use the `${{ github.actor }}` context.

The second should be much easier as the workflow_dispatch is already included in the code, the answers branch also demonstrates other triggers that you may want to experiment with, which can be found [here.](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
I will note now that these three examples are functionally identical.
```
on: workflow_dispatch
```
```
on: [workflow_dispatch]
```
```
on: 
  workflow_dispatch:
```
On the actions tab you can select the "CI" workflow where you will see an option to run the workflow, from here out this is how all workflows in the workshop will be triggered as it is significantly easier for testing.
Once you are finished your workflow run should look similar to this.

<img width="902" height="219" alt="msedge_yxsQi30wMf" src="https://github.com/user-attachments/assets/d43c6dcd-0c89-4b80-aabf-91b3b8994166" />
