In this task we are going to see how you can run multiple similar jobs efficiently before implementing environments into our workflow.

# Step 1: Matrices
Matrices allow you to define multiple arrays that the workflow will iterate through every variation of when executed.
One of the most common uses is to test a program on multiple operating systems on multiple versions, [python-app.yml on the answers branch](https://github.com/LungaFermata/Actions/blob/answers/.github/workflows/python-app.yml) shows an implementation of this (though you run into issues with env variables and the like).

For our `C-compile.yml` we are going to keep it simple and also compile it with clang.
clan is a drop in replacement for gcc to the extent that all you need to do is create the matrix with gcc and clang in it and replace all other instances of gcc with the context for the matrix.
To do this you can create a matrix under the build job.
```
strategy:
  matrix:
    compiler: [gcc, clang] 
```
and then replace other instances of gcc in the workflow with `${{ matrix.compiler }}`.
The one caveat to this is that they will both try to upload an artifact of the same name, to fix this you can add the context variable to the name of the artifact differentiating the two.
When done correctly your job summary should look something like this.

<img width="910" height="545" alt="msedge_VAyPf5eS5h" src="https://github.com/user-attachments/assets/76d76c06-28ac-4464-8c34-c510f01ced64" />

# Step 2: Environments
Environments are how GitHub allows for the traditional development -> staging -> production environments, each environment can have secrets and variables unique to it, and if they share a name with a higher level secret or variable will overwrite them when jobs are run inside the environment.
This allows for things like API keys to be swapped out automatically without risk of misuse.

To set up an environment navigate to the repo settings page and select the "Environments" tab.
For this exercise you will only need to create a staging and production environment, though the answers will include code for the development environment as well.
Leave the staging environment's settings as default, but on the production environment enable required reviewer's and set your own username.

## Step 2.1: Staging
Now we are going to add jobs that make use of these environments, to do this we are going to make a new job nested under `jobs:` after `build:`.
We name it and tell it what to run on as normal but then we specify the environment in which it is running, and state that the `build:` job is a prerequisite.

```
deploy_staging:
  runs-on: ubuntu-latest
  needs: [build]
  environment: staging
```

Now all we are going to do in the staging environment is run the executable again, unfortunately we just specified what operating system the job will run on for a reason.
Each job in a workflow uses its own runner and is independent unless specified, allowing them to be performed simultaneously.
This means we need to transfer our executable to the `deploy_staging:` job manually.
Thankfully because we already uploaded it earlier we can now use actions/download-artifact@v4 with the name of one of the artifacts (for the example I went with gcc_hello_world) to download and extract it.
Then we can simply run the executable (after we change the execute permissions).
```
- name: Run executable
  run: |
    chmod +x hello_world.exe
    ./hello_world.exe
```

## Step 2.2: Production
For our production step we are going to have our workflow automatically create a release, to do this you can start by copping the `deploy_staging:` job and renaming it `deploy_production:`, while setting deploy_staging as our new prerequisite rather than build.
Now because we locked down the default permissions of our workflows' GITHUB_TOKEN we need to manually set write permissions for this job so it is allowed to change our repository.
To do this we add this line at the same time as setting the needs and environment.
```
permissions:
  contents: write
```
Then we once again need to download one of our artifacts so it can be included as part of the release.
Finally we will use `softprops/action-gh-release:` to create our release, because this action is being provided a token with write access we are going to pin the action to a specific commit SHA.
This means that no matter the change to the action upstream it will continue to call the action exactly as it was when this commit was made.
This avoids having to monitor upstream repositories for introduced vulnerabilities or backdoors, but also prevent it from automatically updating when upstream resolves a functional or security issue.
Here is an example of how you can write this step, you can consult https://github.com/softprops/action-gh-release for other keys you can use.
```
- name: Create release
  uses: softprops/action-gh-release@a06a81a03ee405af7f2048a818ed3f03bbf83c7b
  with:
    tag_name: "1.0"
    name: 1.0.${{ github.run_id }}
    body: version 1.0.${{ github.run_id }} of hello_world.exe
    files: hello_world.exe
```

Once it it set up, your job should pause when it reaches the step that deploys to the production environment, requiring your approval before it can run.