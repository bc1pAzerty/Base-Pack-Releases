# OpenCraft Base Pack Releases

Public binary distribution for the OpenCraft Base Pack.

This repository intentionally contains no editable game assets. Each GitHub
Release provides the files consumed by the OpenCraft desktop client:

- `stable.json`: current channel metadata, archive size, and SHA-256
- `opencraft-base-<version>.ocpack`: versioned resource-pack archive

The client reads the latest `stable.json`, verifies the downloaded archive, and
installs it atomically. Base Pack source and authoring history are maintained in
a separate repository.

## Stable Channel

- Channel: `releases/latest/download/stable.json`
- Release tags: `base-pack-v<version>`
- Pack ID: `opencraft.base`

Release assets are generated and uploaded by the Base Pack publishing tool.

