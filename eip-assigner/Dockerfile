# Literal `tag@digest` references: Dependabot can't update an ARG in a FROM line.
FROM registry.k8s.io/kubectl:v1.37.1@sha256:b7cab618e281b1ee7484e7b706a96e2135fbb6e072c2a573a7dab4e87d7f2385 AS kubectl
FROM alpine:3.23.8@sha256:469c9ea410b9215eaee7976ba6c0639039b444be8e5d638f7abbada189971eb2

RUN apk add --update --no-cache aws-cli bash
RUN aws --version

COPY --from=kubectl /bin/kubectl /usr/local/bin/kubectl
RUN kubectl version --client
