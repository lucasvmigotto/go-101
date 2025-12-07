# syntax=docker/dockerfile:1.7-labs

ARG TAG="1.25-trixie"

FROM mcr.microsoft.com/devcontainers/go:${TAG}

ARG USERNAME="vscode"

RUN mkdir -p /go/pkg/mod/ \
    && chown -R "${USERNAME}:${USERNAME}" /go/pkg/mod/
