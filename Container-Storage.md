Welcome to the container-storage wiki!

container-storage is a *static* registry for serving scientific [linux containers](https://opensource.com/resources/what-are-linux-containers) like Singularity. The registry here is a central hub for:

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

 - [Deploy Your Own](deploy-container-storage): your own Container Storage.
 - [Example API Interaction](Example-API-Interaction) to show how the static content renders into the RESTful endpoints.
 - [Web Interface](Web-Interface): a quick explanation of how the GitHub repository renders into the web interface.
 - [Technical Specification](Technical-Specification): and details for how the repository is structured, including proof of concept notes and examples.


## Resources
- [singularity software](https://sylabs.io/guides/3.0/user-guide/) to learn about Singularity (the first container tested with the static registry).
- [singularity global client](https://singularityhub.github.io/sregistry-cli) can be used in the continuous integration to interact with storage endpoints.