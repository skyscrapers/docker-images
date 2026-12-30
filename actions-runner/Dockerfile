# The publish workflow reads the image's version tag from this line.
FROM ghcr.io/actions/actions-runner:2.339.1@sha256:c42d2486c3e48af611257202bf1616cceaa916d5b56d5a1c84a5a138d206e84f

# TARGETOS/TARGETARCH are populated automatically by buildx for each target
# platform; declaring them here lets the arch-specific downloads below resolve.
ARG TARGETOS=linux
ARG TARGETARCH
ARG DEBIAN_FRONTEND=noninteractive
USER root

RUN apt-get update -y \
  && apt-get install -y --no-install-recommends \
  jq \
  git \
  curl \
  unzip \
  zip \
  openssh-client \
  # Node.js >= 24 binaries dynamically link libatomic.so.1, see
  # https://github.com/nodejs/node/issues/60790
  libatomic1 \
  && rm -rf /var/lib/apt/lists/*

RUN export RUNNER_ARCH="${TARGETARCH}" && \
  if [ "${RUNNER_ARCH}" = "amd64" ]; then export AWS_ARCH="x86_64" ; fi && \
  if [ "${RUNNER_ARCH}" = "arm64" ]; then export AWS_ARCH="aarch64" ; fi && \
  curl \
  --fail \
  --silent \
  --location \
  --output "awscliv2.zip" \
  "https://awscli.amazonaws.com/awscli-exe-${TARGETOS}-${AWS_ARCH}.zip" && \
  unzip -qq awscliv2.zip && \
  ./aws/install && \
  rm -rf \
  awscliv2.zip \
  aws/ \
  /usr/local/aws-cli/v2/current/dist/aws_completer \
  /usr/local/bin/aws_completer \
  /usr/local/aws-cli/v2/current/dist/awscli/data/ac.index \
  /usr/local/aws-cli/v2/current/dist/awscli/examples && \
  find /usr/local/aws-cli/v2/current/dist/awscli/botocore/data -name examples-1.json -delete

RUN curl \
  --fail \
  --silent \
  --location \
  --output kubectl \
  "https://dl.k8s.io/release/$(curl -fsSL https://dl.k8s.io/release/stable.txt)/bin/linux/${TARGETARCH}/kubectl" \
  && chmod +x kubectl \
  && mv kubectl /usr/bin/kubectl

# Drop back to the unprivileged user the base image runs as.
USER runner
