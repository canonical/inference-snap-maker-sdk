# Workshop Specific Snap Instructions

## Build

Before following these instructions, ensure that you are running inside the Workshop container.
Inside a Workshop container, the command `snapcraft pack` fails. When instructed by other agents or skills, use `snapcraft pack --destructive-mode` instead.
Once the snap artifacts have been prepared keep a record of generated files and their locations for future reference.
When asked to remove any now directory or file generated during the build process.

## Install

Workshop container can access the full LXC storage pool, before installing any snaps, ensure that enough storage space is available to accommodate the snap.
Never interact with how LXC and snapd work on the host machine. Any such actions should be performed by the user outside the Workshop container.
Use `sudo snap install <snap-file> <snap-components> --dangerous` to install the snap inside the Workshop container.

## Cleanup

Once all operations have been completed, and any agentic workflow has terminated, remove any temporary files or directories generated during the destructive `build and installation processes to clean up the Workshop container environment.
Snap artifacts generated during the build process, namely the `.snap` and `.comp` files should not be removed as they may be required for future installations or debugging purposes.