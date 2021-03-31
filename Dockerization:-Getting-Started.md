# Dockerization: Getting Started

## Example
This wiki works through to build a docker container for a plugin that works now (03/31/2021).
If this does not work for you, please contact Waggle team.

### Step 1: Get a user credential for SAGE
- Get a user credential for SAGE from [Globus](https://sage.nautilus.optiputer.net).
- When you login through Globus, you will get a UUID.
- After that, when you click `get token` button, you will get a token and expiration date of the token.

### Step 2: Upload [only] your machine learning models to SAGE object store
- Refer test script to upload, download, and check if the model is uploaded [SAGE-cli](https://github.com/sagecontinuum/sage-cli/tests.sh).

#### Step 2-1: Create a bucket for your ML models:
- Create a bucket in the SAGE object store using [SAGE-cli](https://github.com/sagecontinuum/sage-cli).
- After installing the git repository (through `pip3 install git+https://github.com/sagecontinuum/sage-cli.git`), you can create a bucker through:
```
export SAGE_STORE_URL=http://132.249.238.42
export SAGE_USER_TOKEN="your.token.number"
sage-cli.py storage bucket create --datatype model
```
- Then now you have a bucket with a specific id, owner and type.

**NOTE**: If you are not using waggle base plugin, such as `waggle/plugin-opencv:4.1.1`, you have to check if your pip3 version is higher than pip-20.0.2. To update your pip3 version, use: `pip3 install -U pip`.

#### Step 2-2: Upload your ML models (+check and download)
- Then upload each models using `./sage-cli.py storage files upload "your.bucket.id" "filename"`.
- To check if the model is uploaded in the bucket, use `./sage-cli.py storage files list "your.bucket.id"`.
- To download the model, use `./sage-cli.py storage files list "your.bucket.id" "filename" --target "target.path"`.

### Step 3: Make a Dockerfile
- Create your own Dockerfile.
- Name the file as `Dockerfile`.
- Refer a `Dockerfile` in an example plugin ([plugin-cloudcover](https://github.com/waggle-sensor/plugin-cloudcover/blob/master/Dockerfile)):

```
FROM waggle/plugin-base:1.0.0-ml-cuda11.0-amd64

COPY requirements.txt /app/
RUN pip3 install --no-cache-dir -r /app/requirements.txt

COPY network /app/network
COPY unet /app/unet
COPY app.py unet_module.py deeplab_module.py /app/

ARG SAGE_STORE_URL="http://132.249.238.42"
ARG SAGE_USER_TOKEN="your.token.number"
ARG BUCKET_ID_MODEL="your.bucker.id"

ENV SAGE_STORE_URL=${SAGE_STORE_URL} \
    SAGE_USER_TOKEN=${SAGE_USER_TOKEN} \
    BUCKET_ID_MODEL=${BUCKET_ID_MODEL}

RUN sage-cli.py storage files download ${BUCKET_ID_MODEL} wagglecloud_unet_300.pth --target /app/wagglecloud_unet_300.pth \
 && sage-cli.py storage files download ${BUCKET_ID_MODEL} wagglecloud_deeplab_300.pth --target /app/wagglecloud_deeplab_300.pth

WORKDIR /app
ENTRYPOINT ["python3", "/app/app.py"]
```
- The example Dockerfile above means: <br/>
1) base docker image is `waggle/plugin-base:1.0.0-ml-cuda11.0-amd64`, <br/>
2) when creating docker container, it will install libraries in `/app/requirements.txt`, <br/>
3) it will copy the folder `network`, `unet`, and other python scripts to `/app`, <br/>
4) configure docker container environment with parameters of `ENV`, <br/>
5) download machine learning models from SAGE object store (from the bucket that you created), <br/>
6) set the `/app` as work directory, <br/>
7) when the docker container runs, starts `/app/app.py`.

### Step 4: Registering The Plugin to Edge Code Repository
- We will provide web interface to support registering plugins to Edge Code Repository (planned 03/31/2021) in addition to `.yaml` file.
- Currently, you need to provide your own `sage.yaml` file that describes instructions and meta information of the plugin to register them; such as
```
name: "cloudcover"
description: "Cloud Coverage Estimator"
version : "0.1.0"
namespace: "sage"
source:
  architectures :
    - "linux/amd64"
  url: "https://github.com/waggle-sensor/plugin-cloudcover.git"
  build_args:
    SAGE_STORE_URL: "http://132.249.238.42"
    SAGE_USER_TOKEN: "your.user.token"
    BUCKET_ID_MODEL: "your.bucket.id"
resources:
  - type: "RGB_image_producer"
    view: "sky"
    min_resolution: "600x800"
inputs:
  - id: "interval"
    type: "int"
  - id: "sampling-interval"
    type: "int"
```
- For more information what need to be determined and how to determine them, please contact Waggle team.