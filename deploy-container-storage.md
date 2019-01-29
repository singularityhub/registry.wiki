# Background

Before you deploy your own static registry, you should have a strong understanding of how it works, and what the static registry is responsible for.

## Responsibilities
The static registry must:

 - generate the static API, including image manifests and tag endpoints for a set of entries
 - upon submission, test the validity of an entry
 - accept containers built from any other repository or strategy, so long as the contribution opens up a pull request with a metadata file to be tested, and that will be used to generate manifests. 

## Non-Responsibilities

The registry is *not* responsible for:

 - building containers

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