This guide will review how to deploy different kinds of static registries. We currently just have a basic example, and soon will have a Google Cloud builder example.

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

#### Get a Container

It's not clear to me yet how this will (or could) be integrated with a tool like Singularity or Docker, but you can easily get the url for the container (to wget) via a curl:

```bash
$ curl https://singularityhub.github.io/registry/vanessa/greeting/manifests/latest/ | jq --raw-output '.layers [] .urls [0]'
```
```
https://storage.googleapis.com/singularityhub/singularityhub/github.com/vsoch/singularity-images/130504089d5b2b44e2788992d0de75b625da6796/a1025471b564766d08bdf2cb062c795c/a1025471b564766d08bdf2cb062c795c.simg
```
And here is a different tag:

```bash
$ curl https://singularityhub.github.io/registry/vanessa/greeting/manifests/asciiart/ | jq --raw-output '.layers [] .urls [0]'
https://45-167740989-gh.circle-artifacts.com/0/singularity-containers/vanessa/greeting/asciiart/c64213394d9a8cd90cea402d8bf6bc9fdd98a2a435b6c3796f6f63cceda9b9c3.sif
```
If you are astute, you'll notice that the storage locations are different! This will be the next addition / example to add, how to specify different kinds of builders.