The majority of the workshop is going to focus on the C-compile.yml file and due to time constraints the answers branch doesn't have any intermediaries currently so it is far more complex than this task needs.

# Step 1: Compile
But on to the task, first things first this workflow isn't functional when you branch it, it needs the compiled executable of `hello.c`.
In order to compile it you first need to "checkout" the repository for the VM to download so it has access to the `hello.c` source code, you've seen plenty examples of this in the previous workflows.

Now to compile since it is using an ubuntu runner we are going to use gcc for now, gcc isn't installed on the image so we can first install it by running the command

```
sudo apt-get install -y gcc
```
Then execute it on our C source code with the command
```
gcc -o hello_world.exe hello.c
```
Try running each of these lines as their own step in the build job. If you get everything laid out right this will not only compile your code but also run a very rudimentary test on it just in case it had a non-compiler error (somehow).

# Step 2: Upload
Step 1 is all you need to automatically test if a C program will compile and run (with some tweaking to the workflow triggers) but why waste the time spent compiling the executable just to throw it away at the end?
Instead we can use the actions/upload-artifact@v4 action to upload files from the VM alongside the logs.
Providing values to another action uses a slightly different syntax, they need to be nested under `with:` rather than the action directly.
```
uses: actions/upload-artifact@v4
with:
    name: NAME_OF_ARTIFACT
    path: PATH_TO_FILE
```
While `name:` is optional we will be needing it later so we will set it up now.

If you have it working you should now see an artifact at the bottom of your build summary which contains your compiled executable.
<img width="903" height="446" alt="msedge_zVeUV3Iz5t" src="https://github.com/user-attachments/assets/6ee4a1e6-8007-4f37-9a65-84b78dece446" />
