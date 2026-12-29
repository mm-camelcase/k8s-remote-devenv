<h1 align="center">Remote Development Environment</h1>

<p align="center">
  <strong>A workspace pod on the cluster for each developer.</strong><br>
  A remote Kubernetes development environment backed by <a href="https://eclipse.dev/che/">Eclipse Che</a>. Each developer works in their own pod from a browser IDE or a local IDE.
</p>

<p align="center">
  <img alt="Eclipse Che" src="https://img.shields.io/badge/Eclipse_Che-525C86?logo=eclipseche&logoColor=white">
  <img alt="OpenShift" src="https://img.shields.io/badge/OpenShift-EE0000?logo=redhatopenshift&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

<p align="center">
  <a href="#run-it">Run it</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#local-ide">Local IDE</a> ·
  <a href="#limits">Limits</a> ·
  <a href="AGENTS.md">For agents</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/overview-dark.svg">
    <img src="docs/readme/overview-light.svg" width="560" alt="Diagram: A project repo holds a devfile that names the workspace image, the endpoints and the commands. A one-click link opens it in Eclipse Che on OpenShift, which starts one workspace pod for each developer, in that developer's own namespace. The pod runs a devenv container from the workspace image built from ubi9/dockerfile, and a postgresql container in the same workspace. The developer reaches the workspace from a browser IDE, with only a browser, or from a local IDE, VS Code with Dev Containers, over oc port-forward.">
  </picture>
</p>

**Status:** write-up of an example on OpenShift Dev Spaces, with the workspace image it uses. This repo holds the write-up and the image. The devfile and the demo service are in [user-service](https://github.com/mm-camelcase/user-service/tree/che), on its `che` branch. See [Limits](#limits).

**Stack:** Eclipse Che on OpenShift, devfile, Docker, a `ubi9` workspace image with Java 17, Gradle and Maven.

## What it shows

- **A workspace image with the tools built in.** [`ubi9/dockerfile`](ubi9/dockerfile) builds on a base developer image and adds Java 17, Gradle, Maven and JBang through SDKMAN.
- **Tools kept out of the home folder.** The image installs everything under `/home/tooling`, because `/home/user` may be replaced by a mounted volume. [`entrypoint.sh`](ubi9/entrypoint.sh) links the tools into `/home/user` the first time such a volume is mounted.
- **One workspace, two ways in.** A developer works in the browser IDE or attaches a local VS Code to the same pod. [`che_browser.png`](assets/images/che_browser.png) shows the first, and [`commands.png`](assets/images/commands.png) shows the workspace commands in the second.

## Run it

You need a Developer Sandbox account for Red Hat OpenShift, see [free trial](https://developers.redhat.com/developer-sandbox?source=sso). Then open the example project, `user-service`, in a new workspace:

[![Open user-service in a new OpenShift Dev Spaces workspace](https://www.eclipse.org/che/contribute.svg)](https://workspaces.openshift.com#https://github.com/mm-camelcase/user-service/tree/che)

<a href="https://camelcase.club/media-hub/videos/remote_devenv_mini.mp4">
    <img src="assets/images/che_browser.png" alt="OpenShift Dev Spaces browser IDE with the user-service project open and its endpoints listed" width="200"/>
</a>

**Click image for a [demo](https://camelcase.club/media-hub/videos/remote_devenv_mini.mp4)**

To connect a local IDE you also need the [OpenShift CLI (oc)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/openshift-cli-oc#cli-about-cli_cli-developer-commands), a command-line interface for Red Hat OpenShift. To rebuild the workspace image you need [Docker](https://docs.docker.com/desktop/setup/install/linux/).

## How it works

A new developer clicks a link and starts coding, in the same environment as everyone else, with only a browser. Builds and tests run on the cluster, not on the developer's machine.

![Architecture: two developers each use a browser IDE or a local IDE to reach their own workspace pod, in separate namespaces on an OpenShift cluster, and both workspaces call services in a shared namespace](assets/images/che.jpeg)

- Each developer gets their own environment. It runs in its own Kubernetes pod, and namespaces keep the workspaces apart.
- The diagram shows common service dependencies in a shared namespace. This example does not set one up: its devfile runs PostgreSQL as a container inside each workspace.
- Each developer can use either the browser IDE or their local IDE to interact with their workspace.
- OpenShift runs the Kubernetes cluster. This example is deployed to OpenShift, but it could equally be deployed on your public or private Kubernetes clusters using Eclipse Che.

### The devfile

Each project that you want to work on in the remote development environment must contain a devfile. The devfile defines the workspace:

- The image to run.
- The endpoints to expose for development.
- The commands to build, test, debug, and run your target project.

See the example [devfile](https://github.com/mm-camelcase/user-service/blob/che/devfile.yaml).

A [one-click setup link](https://github.com/mm-camelcase/user-service/tree/che?tab=readme-ov-file#demo-app) can be added to each project. It makes starting a workspace simpler for developers.

### The workspace image

The workspace is controlled by the image referenced in the devfile. All the necessary tooling should be installed in the workspace image.

This example builds on `quay.io/dkwon17/base-developer-image:ubi9-latest` and adds Java 17, Gradle, Maven and JBang through SDKMAN, see [`ubi9/dockerfile`](ubi9/dockerfile).

```bash
cd ubi9/
docker build -t che-devenv-image .
docker tag che-devenv-image camelcasemm/che-devenv-image:2.0.0
docker push camelcasemm/che-devenv-image:2.0.0
```

For details on how to extend the base developer workspace images, see [Extending the base image](https://github.com/devfile/developer-images?tab=readme-ov-file#extending-the-base-image).

## Local IDE

Eclipse Che provides a browser-based IDE out of the box. If you prefer your local IDE, you can connect it to your remote workspace and work just like with a local filesystem.

### Connect

To connect to the remote workspace using your local IDE (for example VS Code), follow these steps.

**1. Log in with the `oc` CLI.** The `oc` CLI is the command-line interface for Red Hat OpenShift. It is similar to the `kubectl` CLI for Kubernetes but has additional commands that are specific to OpenShift.

- From the Dev Spaces console, click the Applications icon, then **OpenShift console**.
- From the OpenShift console, click **Copy login command**.

![OpenShift Dev Spaces dashboard with the Applications menu open, showing a link to the OpenShift console](assets/images/devspace.png)

![OpenShift console with the user menu open, showing Copy login command](assets/images/console.png)

```bash
oc login --token=*********** --server=https://<cluster>:6443
```

**2. Set up port forwarding.** Use the following commands to forward the ports from your development pod ([`user-api-example`](https://github.com/mm-camelcase/user-service/blob/che/devfile.yaml#L3) in this case). The second command uses `jq`.

```bash
DEV_WORKSPACE_NAME="user-api-example"
DEV_POD_NAME=$(oc get pods -o json | jq -r --arg prefix "$DEV_WORKSPACE_NAME" '.items[] | select(.metadata.labels["controller.devfile.io/devworkspace_name"] | startswith($prefix)) | .metadata.name')
oc port-forward "$DEV_POD_NAME" 3000:3000 5005:5005
```

**3. Install the Dev Containers extension.** In VS Code, install the "Dev Containers" extension. It lets you open and work with containers as development environments.

![The Dev Containers extension by Microsoft, as listed in VS Code](assets/images/devcontainers.png)

**4. Connect to the remote workspace.**

- Open VS Code.
- Click **View**, then **Command Palette...**
- Select **Dev Containers: Attach to Running Kubernetes Container**.
- Choose the pod you want to connect to (in this case, the port-forwarded pod).
- Choose the container you want to connect to (in this case, the `devenv` container as defined in the example [devfile](https://github.com/mm-camelcase/user-service/blob/che/devfile.yaml#L7)).
- Click **Open Folder**, select the `/projects` directory, then select the target project folder (in this example `/projects/user-service/`).

### Commands

In VS Code click **Terminal**, then **Run Task...** to see the available commands.

![VS Code task list showing Package, Debug, Run and Run Tests](assets/images/commands.png)

The browser IDE configures these from the [devfile configs](https://github.com/mm-camelcase/user-service/blob/che/devfile.yaml#L49-L79). A local IDE also needs a [tasks.json](https://github.com/mm-camelcase/user-service/blob/che/.vscode/tasks.json).

## Limits

- **Not a hosted demo.** You need your own Developer Sandbox account for Red Hat OpenShift to open the workspace.
- **No run date.** This page does not say when the steps were last run.
- **Half of the example is in another repo.** The devfile and the demo service are in `user-service`, on its `che` branch. This page links to line numbers in that devfile. Those links go stale if the devfile changes.
- **No shared namespace.** The architecture picture shows shared services in a shared namespace. This example does not set one up.
- **OpenShift only.** A deployment on another Kubernetes cluster with Eclipse Che is not shown here.
- **The image build is only partly pinned.** `ubi9/dockerfile` pins the base image by digest, the SDKMAN installer by SHA-256 and the tools by version. The archives that the installer and SDKMAN download have no hash in this repo.
- **`ubi9/containers.conf` is not used.** The dockerfile does not copy it into the image today.
- **No tests.** The check reads `ubi9/entrypoint.sh` for syntax errors and starts nothing.

## Work on it

```bash
bash -n ubi9/entrypoint.sh
```

The check reads the script for syntax errors and starts nothing. There are no tests.

Coding agents: read [`AGENTS.md`](AGENTS.md) first. It has the check command and the rules for the image tag, pushes and screenshots.

## Related

- [k8s-devenv](https://github.com/mm-camelcase/k8s-devenv): the local version of the same idea.
- [user-service, branch `che`](https://github.com/mm-camelcase/user-service/tree/che): the demo service, its devfile and the one-click link.

## Licence

[MIT](LICENSE)
