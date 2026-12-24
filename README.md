# Remote Development Environment

A remote kubernetes development environment backed by [Eclipse Che](https://eclipse.dev/che/).

![Architecture: two developers each use a browser IDE or a local IDE to reach their own workspace pod, in separate namespaces on an OpenShift cluster, and both workspaces call services in a shared namespace](assets/images/che.jpeg)

<a href="https://camelcase.club/media-hub/videos/remote_devenv_mini.mp4">
    <img src="assets/images/che_browser.png" alt="OpenShift Dev Spaces browser IDE with the user-service project open and its endpoints listed" width="200"/>
</a>

**Click image for a [demo](https://camelcase.club/media-hub/videos/remote_devenv_mini.mp4)**


## Overview

A cloud-based development environment that provides a remote setup for developing, testing, and debugging Kubernetes-based applications. This example is deployed to OpenShift, but it could equally be deployed on your public or private Kubernetes clusters using Eclipse Che. 

### Why remote?

A new developer clicks a link and starts coding, in the same environment as everyone else, with only a browser. Builds and tests run on the cluster, not on the developer's machine.

For the local version of the same idea, see [k8s-devenv](https://github.com/mm-camelcase/k8s-devenv).

### Prefer a local IDE?
Eclipse Che provides a browser-based IDE out of the box. If you prefer your local IDE, no problem! You can easily connect it to your remote workspace and work just like with a local filesystem (see [Local IDE](https://github.com/mm-camelcase/k8s-remote-devenv?tab=readme-ov-file#local-ide) below).

### Architecture

- Each developer gets their own environment, running within individual Kubernetes pods and segregated via namespaces, ensuring isolated workspaces for development activities

- The diagram shows common service dependencies in a shared namespace. This example does not set one up: its devfile runs PostgreSQL as a container inside each workspace.

- Each developer can use either the browser IDE or their local IDE to interact with their workspace, depending on their preference.

- This architecture leverages the capabilities of OpenShift to orchestrate and manage the Kubernetes cluster, ensuring scalability and reliability.



## Prerequisites

This environment depends on the following tools & services:

- A Developer Sandbox account for Red Hat OpenShift, see  [free trial](https://developers.redhat.com/developer-sandbox?source=sso).

- [Docker](https://docs.docker.com/desktop/setup/install/linux/)
- [OpenShift CLI (oc)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/openshift-cli-oc#cli-about-cli_cli-developer-commands) - a command-line interface for Red Hat OpenShift

## Project setup

Each project that you want to work on in the remote development environment must contain a devfile.

The devfile allows you to define your workspace:

- The image to run.
- The endpoints to expose for development.
- The commands to build, test, debug, and run your target project.

See example [devfile](https://github.com/mm-camelcase/user-service/blob/che/devfile.yaml).

A [one-click setup link](https://github.com/mm-camelcase/user-service/tree/che?tab=readme-ov-file#demo-app) can be added to each project that you want to develop in the dev environment, simplifying the initialization process for developers.

[![Open user-service in a new OpenShift Dev Spaces workspace](https://www.eclipse.org/che/contribute.svg)](https://workspaces.openshift.com#https://github.com/mm-camelcase/user-service/tree/che)

## Workspace setup

The workspace is controlled by the image referenced in the devfile.
All the necessary tooling should be installed to the workspace image.

This example builds on `quay.io/dkwon17/base-developer-image:ubi9-latest` and adds Java 17, Gradle, Maven and JBang through SDKMAN, see `ubi9/dockerfile`.

```bash
cd ubi9/
docker build -t che-devenv-image .
docker tag che-devenv-image camelcasemm/che-devenv-image:2.0.0
docker push camelcasemm/che-devenv-image:2.0.0
```

For details on how to extend the base developer workspace images see https://github.com/devfile/developer-images?tab=readme-ov-file#extending-the-base-image


## Local IDE

### Connect

To connect to the remote workspace using your local IDE (e.g., VS Code), follow these steps:

1. **Login to OC CLI**

The `oc` CLI is the command-line interface for Red Hat OpenShift, which allows developers and administrators to interact with an OpenShift cluster from their local terminal. It is similar to the `kubectl` CLI for Kubernetes but has additional features and commands that are specific to OpenShift.

| ![Dev Spaces Workspace](assets/images/devspace.png) | ![Openshift Console](assets/images/console.png) |
|--------------------------------------|------------------------------------------|
| **Dev Spaces Console**                          | **Openshift Console**                            |


- From the **_Dev Spaces Console_**, click **_Applications icon_**, then **_Openshift console_**
- From the **_Openshift console_**, click **Copy login command** 

```bash
oc login --token=*********** --server=https://<cluster>:6443
```


2. **Set Up Port Forwarding:**   
Use the following commands to forward the ports from your development pod ([`user-api-example`](https://github.com/mm-camelcase/user-service/blob/che/devfile.yaml#L3) in this case):

```bash
DEV_WORKSPACE_NAME="user-api-example"
DEV_POD_NAME=$(oc get pods -o json | jq -r --arg prefix "$DEV_WORKSPACE_NAME" '.items[] | select(.metadata.labels["controller.devfile.io/devworkspace_name"] | startswith($prefix)) | .metadata.name')
oc port-forward "$DEV_POD_NAME" 3000:3000 5005:5005
```

3. **Install Dev Containers Extension:**    
In VS Code, install the "Dev Containers" extension. This extension allows you to open and work with containers as development environments.

![Dev Containers Extension](assets/images/devcontainers.png)

4. **Connect to the Remote Workspace:**
    - Open VS Code
    - click **_View_**, then **_Command Palette..._**
    - Select **_Dev Containers: Attach to Running Kubernetes Container_**
    - Choose the pod you want to connect to (in this case, the port-forwarded pod).
    - Choose the container you want to connect to (in this case, the `devenv` container as defined in the example [devfile](https://github.com/mm-camelcase/user-service/blob/che/devfile.yaml#L7)).
    - click **_Open Folder_**, and select the `/projects` directory, then select the target project folder (in this example `/projects/user-service/`)


### Commands

In VS Code click **_Terminal_**, then **_Run Task..._** to see the available commands...

![VS Code task list showing Package, Debug, Run and Run Tests](assets/images/commands.png)

**Note**: the browser IDE auto configures these from the [devfile configs](https://github.com/mm-camelcase/user-service/blob/che/devfile.yaml#L49-L79), but an additional [tasks.json](https://github.com/mm-camelcase/user-service/blob/che/.vscode/tasks.json) is required for a local IDE setup.






