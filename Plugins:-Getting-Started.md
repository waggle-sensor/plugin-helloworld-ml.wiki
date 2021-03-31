# Dockerization: Getting Started

## Example
This wiki works through to build a docker container for a plugin that works now (03/31/2021).
If this does not work for you, please contact Waggle team.

#### Step 1: Get a user credential for SAGE
- Get a user credential for SAGE from [Globus](https://sage.nautilus.optiputer.net).
- When you login through Globus, you will get a UUID.
- After that, when you click get token, you will get a token and expiration date of the token.

#### Step 2: Upload your plugin to SAGE object store
- Upload the plugin to SAGE object store using [SAGE-cli](https://github.com/sagecontinuum/sage-cli).
- After installing the git repository, the plugin can be uploaded through:
```
export SAGE_STORE_URL=http://132.249.238.42
export SAGE_USER_TOKEN="your.token.number"
sage-cli.py storage bucket list
```
- Then the plugin is registered in the SAGE object store.

#### Step 3: Make a Dockerfile
- Refer the Dockerfile in this example plugin:
```
FROM waggle/plugin-opencv:4.1.1

RUN pip3 install --no-cache-dir \
    "https://dl.google.com/coral/python/tflite_runtime-2.1.0.post1-cp36-cp36m-linux_$(uname -m).whl"

COPY app/ /app/
WORKDIR /app

ENTRYPOINT ["/usr/bin/python3", "/app/app.py"]
```
- The example Dockerfile above means: 1) base docker image is waggle/plugin-opencv:4.1.1, 2) when creating docker container, it will install tflite from the written repository, 3) will copy the folder `app` to `/app` and the directory is work directory, and 4) when the docker image starts, it starts `/app/app.py`.