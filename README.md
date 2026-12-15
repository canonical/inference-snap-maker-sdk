# Inference Snap Maker SDK for Workshop

This SDK packages the skills and agents from the
[`inference-snaps` repository's `.agents` directory](https://github.com/canonical/inference-snaps/tree/ad6c60cfb128d83d0c2ea966a4679bfe8f36fa7b/.agents).
The source revision is pinned in [`sdkcraft.yaml`](./sdkcraft.yaml).

The SDK configures OpenCode to use them from the workshop project directory:
skills and agents are copied to `/project/.opencode/`, and an
`/project/opencode.json` is created if no project configuration exists.
Existing files are not overwritten on refresh.

OpenCode itself must be installed separately through `workshop.yaml`.

## How to use the SDK in a Workshop to pack a new snap

### 1. Prepare the workshop environment

- Use the `inference-snaps-template` [repository](https://github.com/canonical/inference-snap-template) to create the new inference snap Github repository.
- Modify the Makefile to download the desired models.
- Modify the README.md by compiling the required inputs listed in the YAML frontmatter at the top of the file (between the `---` markers).

### 2. Configure the workshop environment

Workshop container can access the full LXC storage pool, so ensure that enough storage space is available before proceeding with snap packaging.
By default it comes with 50Gb of storage. More storage may be needed, you can adjust the pool in the following way:

```bash
lxc storage set workshop size=<N>GiB
```

You can check the current storage size with:

```bash
lxc storage show workshop
```

For reference and more information, see the [LXD documentation](https://canonical.com/lxd/docs/latest/howto/storage_pools/#resize-a-storage-pool) and [Workshop storage pool and drivers](https://ubuntu.com/workshop/docs/reference/workshops/)

### 3. Start a workshop with this SDK

```bash
workshop launch
```

Open a shell in the workshop environment:

```bash
workshop shell
```

### 4. Run the inference-snap flow
Open the OpenCode TUI inside the workshop environment with:

```bash
opencode --auto
```

In the OpenCode TUI, run:

```
start snap packaging pipeline
```
