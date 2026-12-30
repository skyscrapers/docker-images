# docker-images

This repository contains the Docker setup to build a number of derived/customised
Docker images. Each folder contains the setup for a single image.

The Concourse pipeline to build all images can be found in the
[skyscrapers/ci](https://github.com/skyscrapers/ci) repository.

## Deploying an image

Pin the version tag plus the digest (`<image>:<tag>@sha256:...`), never `latest`: the tags are mutable, the digest is not. The summary of each `actions-runner`, `eip-assigner` and `terragrunt` publish run shows both. Dependabot keeps the base images of `actions-runner` and `eip-assigner` current; the consumers are bumped in their own repository.

## actions-runner

This is a Docker image based on the official GitHub Actions runner image. It is used to run GitHub Actions on a self-hosted runner in a Kubernetes cluster.
Our layer adds our most used tools onto the official image.

The image is build with GitHub actions and pushed to the `ghcr.io/skyscrapers/actions-runner` repository, tagged `v<runner release>` and `latest`. The runner release comes from the `FROM` line of its Dockerfile, which Dependabot bumps.

## Atlantis

This is a Docker image for [Atlantis](https://www.runatlantis.io/). We put our layer on top of the official Atlantis image that inludes our tools from our Terragrunt image.

## EIP-assigner

This is a Docker image that contains the `aws-cli` and `kubectl` tools to assign Elastic IPs to EC2 instances.

It is published as `ghcr.io/skyscrapers/eip-assigner:v1.0.<workflow run number>` and `latest`, on every merge that changes it.

## Terragrunt

This is a Docker image that contains all the tools needed to run Terragrunt in Skyscrapers:

* [AWS CLI](https://aws.amazon.com/cli/)
* [Helm](https://helm.sh/)
* [Kubectl](https://kubernetes.io/docs/reference/kubectl/overview/)
* [OpenTofu](https://github.com/opentofu/opentofu)
* [Sops](https://github.com/mozilla/sops)
* [Terragrunt](https://terragrunt.gruntwork.io/)
* `git`, `jq`, `yq` (mikefarah), `curl`, `openssl`, `coreutils`, `bash`, `openssh`

It is published multi-arch (`linux/amd64`, `linux/arm64`) as `ghcr.io/skyscrapers/terragrunt:opentofu_<version>` and `:latest`, rebuilt daily when OpenTofu releases (the tags are mutable; pin by digest where it matters).

The image carries a non-root user `terragrunt` (UID and GID 1000, home `/home/terragrunt`); the default user is root.

## yq

Alpine based docker image with [`yq`](https://github.com/kislyuk/yq) and [`jq`](https://stedolan.github.io/jq/) tools pre-installed.
