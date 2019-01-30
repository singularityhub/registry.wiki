Before you deploy your own static registry, you should have a strong understanding of how the different kinds work, and what a static registry is responsible for. 

## Static Registry Examples

There are several example static registries, depending on your use case:

### Basic

The [basic registry](https://www.github.com/singularityhub/registry) is the registry deployed at the repository [singularityhub/registry](https://www.github.com/singularityhub/registry) that makes the assumption that you want to store all of your build recipes within one repository, use CircleCI to build and deploy (saving images as artifacts). 

#### 1. Setup
To deploy this registry you can:

 - Fork or download [singularityhub/registry](https://www.github.com/singularityhub/registry) to your own GitHub account. The name that you choose will be the deployment URL for your registry (e.g., https://<org>.github.io/<repo> 
 - Customize metadata such as the registry name and maintainer in the _config.yml
 - [Connect your repository](https://circleci.com/docs/2.0/getting-started/#setting-up-your-build-on-circleci) to CircleCI

#### 2. GitHub Machine User

Since we are committing to the repository from the Continuous Integration, the easiest option (and
one that doesn't put your entire GitHub account under risk) is to create a machine
user. This comes down to creating a second GitHub user account (with a different email)
and then giving the account permission to the repository, and generate an ssh key for it.
Here are instructions for setting up credentials, derived
from [this great resource](https://github.com/DevProgress/onboarding/wiki/Using-Circle-CI-with-Github-Pages-for-Continuous-Delivery).

**Instructions**
Open a second browser so you can stay logged into your main Github account in one browser, and [create a new Github account](https://github.com/join) there. You will basically need another email address, and a creative username.

 - your machine user must first be added as a collaborator to the project (make sure to accept via the email in the browser the machine user is logged into)
 - you must then log in to CircleCI with your **machine user** and click on Jobs to see the project
 - when you see it, click on any of the steps and click on "Follow Project" in the upper right
 - Under the project settings (gear icon in the upper right) under "Permissions" click on "Checkout SSH keys" and then click the button to "Add user key." If you don't do this, it will give you an error that the key is read only.

#### 3. Add a New Container

How does building work? Each folder represents a namespace. For example, the folder `vanessa/greeting` maps to a container collection that will be served at `https://singularityhub.github.io/vanessa/greeting`, with manifests for tags under `https://singularityhub.github.io/vanessa/greeting/manifests/<tag>`. This means that to add a new container collection namespace, just create a folder for it. Since we will store recipes organized by manifest, just make that folder path:

```bash
          # <container>/manifests/<tag>
$ mkdir -p vanessa/salad/manifests/latest
```

And since we store the recipe for each tag in the manifests folder, you can add the Singularity file there:

```bash
$ touch vanessa/salad/manifests/latest/Singularity
```

That's it! Write your recipe there, and then open a pull request to build the container. Once the container is built, you need to approve the Hold in the continuous integration, and then the rest of the container's metadata files will be generated and pushed back to the master branch.

#### Update a Container
I found it unreliable to rely on changes to Singularity files based on commits, so instead we take a simple approach. After you deploy a container, the continuous integration generates a README.md in the container's manifest tag folder. For example:

```bash
$ ls vanessa/salad/manifests/latest
   Singularity     # we generated this one
   README.md       # this was generated for us
```

To rebuild the container, simply delete the README.md in a pull request. It will be built and generated again to update the container.

## Registry Responsibilities

## Responsibilities
The static registry must:

 - generate the static API, including image manifests and tag endpoints for a set of entries
 - upon submission, test the validity of an entry
 - accept containers built from any other repository or strategy, so long as the contribution opens up a pull request with a metadata file to be tested, and that will be used to generate manifests. 

The registry is *not* responsible for building containers. In fact, the registry is agnostic to how the user does this! All the registry cares about is that a pull request is made to add a new metadata file (with some folder organization) with a record of a container that has been built.

**under development**

# A Registry Builder

A registry builder should be another GitHub repository that has some continuous integration setup to build (test if you can) and deploy a container to some static storage. Importantly, the GitHub repository should have a GitHub action that will be triggered on deployments to then retrieve deployment metadata and update the record.

We will have example templates for different builders. Each builder is a modular repository (with one or more container recipes) that will also have a continuous integration configuration file, and a `.github/main.workflow` file.

**under development**

# Dinosaur Thinking Space

## External Helpers

It would be ideal if there could be regular checks to ensure the validity of containers in the registry, meaning if a container url is no longer valid, is it detected and the manifest removed promptly. I'm not sure how to best do this.

This means that the follow workflows are supported:

 1. You create a static registry on GitHub
 2. Other users (or organization accounts) use their own continuous integration and storage to build a container.
 3. When the container is built and tests pass, a pull request with metadata is submit to the registry
 4. The registry tests the validity of the metadata, and on merge, updates the interface.

## Assumptions and Challenges

 1. The registry assumes that the builders (other GitHub repositories that manage a container namespace) are responsible for updating the registry as to the status of their containers. If a container is updated or changed, a pull request must follow to make the change.
 2. The registry assumes that management of its entries are done via pull requests, or otherwise in an open source model where bugs are reported and fixed in this manner. 

Still thinking about the above - I don't like the possibility of a decoupling between storage and the registry (this is not reliable).

## Test 1.

This first test is based on the idea that a registry is the namespace under an entire GitHub organization. We do this so that it's possible to easily submit pull requests (programatically) from a GitHub repository owned by the organization to the base of the registry. For example, let's start with the GitHub organization [singularityhub](https://www.github.com/singularityhub).

 - It must be possible to have other repositories here that aren't intended to build
 - Each build repository should be able to have its own strategy to build, as long as the pull request to update the registry is done via GitHub Actions (or however the agent chooses).
 - The registry repository must not have the requirement of being hosted at the organization (main) GitHub pages. For example, [https://singularityhub.github.io/](https://singularityhub.github.io/) is a central site and the registry is at [https://singularityhub.github.io/container-storage/](https://singularityhub.github.io/). I might rename this to something else, because it isn't actually a container-storage persay.