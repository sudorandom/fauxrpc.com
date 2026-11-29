---
slug: "_index"
title: "Client"
weight: 35
description: "Use FauxRPC client tools like fauxrpc curl to send schema-generated requests to gRPC, gRPC-Web, and ConnectRPC services for smoke testing."
icon: "terminal"
---

FauxRPC ships with client tooling built for probing live RPC endpoints. The main entry point is [`fauxrpc curl`](/docs/client/fauxrpc-curl/), a command-line client that constructs valid request payloads from Protobuf schemas or server reflection and sends them over gRPC, gRPC-Web, or Connect.

Hand-crafting JSON payloads for large nested messages slows down manual checks. `fauxrpc curl` fills every required field automatically and honors `protovalidate` rules where present. Point it at a single method to verify one handler, or omit the method name to smoke test an entire service in one run.

Need deterministic inputs for a specific branch or error case? Pass YAML or JSON [stubs](/docs/stubs/) via `--stubs` so the client sends exact payloads on every call. Pair it with [Inputs](/docs/inputs/) from local descriptors, Buf Schema Registry modules, or a running reflection endpoint.
