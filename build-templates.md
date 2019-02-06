The following repositories provide examples for different kinds of container builds to integrate with the [Singularity Organizational Registry](https://www.github.com/singularityhub/registry-org).

**under construction!**

These examples are being put together.

## Static Organizational Registry

In the table below, the link to the first repository is the build template, and the provided PR link is to show the automated pull request created from it.

| registry | repository |  PR| storage | CI | builder |
|----------|-------------|----|------|------------------------|---------|
| [GitHub](https://pages.github.com/) | [centos](https://www.github.com/singularityhub/centos)| [PR](https://github.com/singularityhub/registry-org/pull/3) |  CircleCI artifacts | CircleCI | CircleCI |
| [GitHub](https://pages.github.com/) | [busybox](https://www.github.com/singularityhub/busybox) |  [PR](https://github.com/singularityhub/registry-org/pull/5) |  Google Storage | CircleCI | CircleCI |
| [GitHub](https://pages.github.com/) | nginx | | Google Storage | CircleCI | Google Cloud Build |
| [GitHub](https://pages.github.com/) | | | Google Storage | Github | Google Cloud Build |
| [GitHub](https://pages.github.com/) | | |  TravisCI artifacts | TravisCI | TravisCI |
| [GitHub](https://pages.github.com/) | | |  Google Storage | TravisCI | TravisCI |
| [GitHub](https://pages.github.com/) | | | Google Storage | TravisCI | Google Cloud Build |
| [GitHub](https://pages.github.com/) | | | Google Storage | Github | Google Cloud Build |
| [Google](https://cloud.google.com/source-repositories/) | | | Google Storage | | Google Cloud Build |

*CI: continuous integration