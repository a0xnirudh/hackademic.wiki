## Container Manager

### Installation:

Run the `ContainerManager/install.py`script. It will automatically install (if not installed already) and configure Ubuntu base image with the challenges inside the Web_Challenges directory.

#### Note:

1) You might want to have some patience since if you are running it for the first time, it will be downloading around 350 MB. From the 2nd time, downloading will not be required.

2) If there is any error, please start a new [issue](https://github.com/hackademic/hackademic/issues) with the error that you got from log files located inside the directory `hackademic-logs`.

3) Check for a new build called `hackademic` after the installation. Use the command `docker images` in a terminal and verify there is a new build.

## Container Daemon:

An always running python script which manages the whole container project. Immediately once the daemon starts, it will spawn a new child which checks for the container details every 5 minutes and the moment a container up time becomes greater than 1 hour, the child will kill the container. The daemon has the following abilities:

1. Create New containers
2. List currently running containers
3. Kill any containers if needed.

## Connecting to a Container Daemon:

1. Run the `container_daemon.py` script. This will create an listening socket connection on port 5506.
2. Connect to socket connection running on port 5506 using `nc localhost 5506`.
3. Run the challenge by sending `create_container:<challengename>` to the socket connection. This will return the web address of running challenge.
4. List all running containers: `list_containers`
5. Kill any particular container: `kill_container:containerid`

**TODO**: A UI has to be added to provide this as an interface to the admin.



## Challenges Section

This is the place where challenge authors can create and place their challenges. In order to use the power of `docker containers` for effective sandbox, there is a systematic method to create and add challenges which is as follows:

### Creating Challenges:

The vulnerable piece of code is given to the user in an editor called [Ace Editor](/editor/). So here is how you can add challenges (Based on PHP, same example can be adapted for any language):

* Make a copy of the entire directory `samplechallenge` and rename it to your challenge name `without spaces`!

*  Open `index.html`.

* Introduction.

```html
<div class="introdution-text">
    <p id="introdution-title">
        Place the text here
    </p>
</div>
```

* Instructions.

```html
<div class="instructions-text">
    <p class="font2">
        Place your instructions here.
    </p>
</div>
```
* Vulnerable code that needs to be fixed.

```html
<div id="editor">
    Place your vulnerable code here
</div>
```

* Hint text and code.

```html
<div class="hint-text">
    <p class="font" style="font-size:1em;">
        Hint intro here.
    </p>
    <p class="font blue">
        Important info here and links.
    </p>
    <p class="font black">
        Your code here
    </p>
</div>
```


* Change the language mode of editor, default is PHP(Change if your challenge deals with other languages).

```javascript
editor.getSession().setMode({path:"ace/mode/php", inline:true});
```
change ```ace/mode/<Your language here> ```

* After saving the index.html, modify the `unittest.php` which is were we actually execute the submitted code back from the user. A sample is given.

### Verifying challenges:

* In order to make sure challenge is working, go the `challengename/index.html` and try submitting both correct and wrong codes. See if right responses are coming back.


## Custom challenges:

Till now, ContainerManager supports only challenges based on the standard Dockerfile but from now on, you can upload your own Dockerfiles to have more control over the challenges you create. Here are the steps to create a custom challenge:

1. Create a new folder with the `challenge_name` (without spaces please!). For example take a look at `samplechallenge`.

2. Put all the necessary challenge files inside the newly created folder along with the Dockerfile that is used to build the image. You can take a look at the `Dockerfile` inside samplechallenge for example.

3. When students click on challenge, pass the string in the following format to `container_daemon.py`: `create_container:challenge_name:custom`. The custom flag indicates that the challenge has its own Dockerfile and an image should be built from the existing `hackademic` base image.

4. It is strongly recommended to use `hackademic` docker image (created during the installation) as the base image in Dockerfile.

If you come across any bugs, please report it [here](https://github.com/hackademic/hackademic/issues). Thanks !