Welcome to the container-storage wiki!

# Why do we need a static registry?

It's not always affordable to host an entire registry server, meaning somewhere
to run a Docker Registry that hosts an API plus blobs. It's much more realistic
today (or desired) to want to have some API to serve metadata (and there is no reason
this couldn't be statically hosted) and then a storage of choice such as S3, 
Google Storage, etc. This would make all kinds of build and deploy pipelines possible,
sort of like a "Choose your own adventure" for registries. For example:

 1. Maintain registry API statically on Github pages
 2. Build, check, update containers with Github Actions, TravisCI, CircleCI, or other continuous integration service
 3. On successful CI (tests pass hooray!) update record in registry (static content) and push to storage.

Thus, container-storage is a static registry for serving scientific [linux containers](https://opensource.com/resources/what-are-linux-containers) like Singularity. The registry here is a central hub for:

 - describing containers in object storage
 - providing a web interface to explore, along with a programmatic API
 - ensuring version control of build recipes
 - collaboration to discuss (issues and pull requests), build and deploy (continuous integration)
 - control of permissions and secrets via GitHub

## What is a Linux Container?

A container image is an encapsulated, portable environment that is created to distribute a scientific analysis or a general function. Containers help with reproducibility of such content as they nicely package software and data dependencies, along with libraries that are needed.

## Who is this for?

If you are an individual or part of a group that can easily invest in an object store, collaborates on build recipes with Github, and like to use (free for open source!) Continuous Integration services (and you don't want or simply can't pay to run a registry server all the time) this solution is for you! You can build, test, and deploy your containers all from a container-storage repository.

___

## Getting Started

 - [Deploy](deploy-container-storage): your own Container Storage.
 - [Technical Specification](technical-specification): and details for how the repository is structured, including proof of concept notes and examples.


## Resources
- [singularity software](https://sylabs.io/guides/3.0/user-guide/) to learn about Singularity (the first container tested with the static registry).
- [singularity global client](https://singularityhub.github.io/sregistry-cli) can be used in the continuous integration to interact with storage endpoints.