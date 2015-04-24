![V2 python architecture.](https://raw.githubusercontent.com/scottdarch/Arturo/feature/ide_1_6_2/docs/architecturev2.png)

## Commands

The following is a list of commands Arturo2 will support:

### version

Simple Command that prints a (localized) version string and exits.

### init

Generates a top-level makefile to allow gnu make to be invoked directly. This command will have an interactive prompt warning the user if there is already a Makefile which would be overwritten.

### make-gen

(Re)Generate all the gnu makefiles for the project under the ano build directory.

### build, preproc, and clean

Simple shell invocations of gnu make targets for the current project.

### upload

Upload a hex program to a connected device.

### list

I haven't settled on just what this command will do. It may be a simple dump of all the boards found for the current environment or it could be a query language allowing for interactive searches and filters of the build data. One thing this command could be really useful for is bash shell completion.
