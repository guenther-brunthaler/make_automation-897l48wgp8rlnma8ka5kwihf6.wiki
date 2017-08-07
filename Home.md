Welcome to the make_automation-897l48wgp8rlnma8ka5kwihf6 wiki!

This project provides the infrastructure for simple POSIX-compilant Makefiles which can be used for populating likewise simple projects.

The main advantage over completely hand-written Makefiles is that they provide "make depend" for auto-detecting source files and their dependencies, so you do not need to put that stuff into the Makefiles manually.

I frequently use them for small projects for which GNU automake seems to be total overkill.

There is also no need for running a configure.sh - running "make" alone suffices.

Also, the Makefile is small - nothing like the huge beast created by autotools.

There are two branches:

"bin" creates an executable for every *.c file found in the current directory. All of them can be linked against any number of libraries (but they will all be linked against the same libraries).

"lib" creates a static .a library archive from all the .c source files found in the current directory.

Often, both branches will be merged into the same project: "bin" at the top for creating the executables of the project, and "lib" merged into one or more subdirectories (with git pull -Xsubtree=$SOME_LIBNAME) for .c files which do not contain a main() for creating an executable.

The idea is that all source files containing a main() go to the top-level directory, and any additional source files needed by any of the files in the top-level-directory go into a library subdirectory and will be managed with their own Makefiles (from branch "lib") there.

Both branches provide a template Makefile which should be customized by defining the names of the libraries or include directories, but shall *not* contain any information about the actual source files or targets.

Instead, the Makefiles define a "depend" target, which will scan the current directory for source files, and create other Makefile fragments from it:

sources.mk defines a list of source files

targets.mk defines a list of binaries to be built

dependencies.mk defines Makefile dependencies.

All of those fragments are included into the actual Makefile, so they need to be created as empty files initially which will be overwritten by "make depend".

Once created, the fragments should be placed under version control, and "make depend" does not need to be run again unless the project layout changes.

Particularly, "end users" do not need to run "make depend" - for just building the project as-is, "make" alone suffices.

Only the project maintainers need to run "make depend" when they add/remove source files or when inter-file dependencies did change.

Note that "make depend" requires gcc, but just building the project with "make" does not need gcc and is intended to work with any POSIX-compilant C compiler.