---
title: 'Install'
weight: 20
slug: install
description: "Install FauxRPC on macOS, Linux, or Windows using pre-built GitHub release binaries, the official Docker image, go install, or go run."
icon: "download"
---

## Pre-built binaries
Binaries are built for several platforms for each release. See the latest ones on [the releases page](https://github.com/sudorandom/fauxrpc/releases/latest).

## Docker Image
You can also run FauxRPC using the docker image, available at [hub.docker.com/r/sudorandom/fauxrpc](https://hub.docker.com/r/sudorandom/fauxrpc).

```shell
docker run -it --rm -p 6660:6660 docker.io/sudorandom/fauxrpc:latest run --empty --addr=:6660
```

## Install via source
This is not recommended long-term, but it is sufficient for playing around with FauxRPC.
```shell
go install github.com/sudorandom/fauxrpc/cmd/fauxrpc@latest
```

## Run with `go run`
This is also not recommended long-term, but it is sufficient for playing around with FauxRPC.
```shell
go run github.com/sudorandom/fauxrpc/cmd/fauxrpc@latest
```

## Verify the installation
Check that the CLI is on your `PATH` and inspect the installed release version:
```shell
fauxrpc --version
```

From there, follow the [Introduction](/docs/intro/) to start a mock server from a schema, or browse the [Client](/docs/client/) tools to send test requests to an existing service.
