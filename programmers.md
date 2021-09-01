
---

# Programmers documentation

Welcome to a programmer documentation of the mesio tool. The documentation follows the code structure of the library. 

* [compilation](#compilation) - basic settings of compilation scripts for [waf](https://waf.io/book/) build system
* [env](#compilation) - settings of environment parameters and third party libraries
* [src](#source-code) - description of the library source code



## Compilation

For compilation python-based framework [waf](https://waf.io/book/) is used. The compilation process has two phases: **configuration** and **compilation**.  The former configures persistent data and checks available headers and libraries. The latter builds the library into the `build` directory. It is mandatory to re-run the configuration process after any change of environment. The following commands build all modules if require libraries are available:
```sh
$ ./waf configure
$ ./waf
```

A detailed description of the waf tool is provided at the link above. Hence, we provide only brief description here. 
* the tool is fully distributed with the MESIO library at the compressed form (file `waf` at the root directory)
* only a python interpreter is required to run the waf tool
* the tool is configured by `wscript` files (mainly) by the following three functions:
  * *options* - settings of configuration options (use `./waf -h` to list all available options)
  * *configure* - settings of the configuration process (compilers, third party libraries, etc.)
  * *build* - building of the source files into libraries and executables

The main configuration file is located at the root directory. It provides the following additional functions:
* *show* - print the current configuration
* *env* - print the current waf environment settings
* *link_cxx* - try to compile a simple `cpp` file with a given list of headers and libraries. If all tests pass, the function adds a given library specification into the `waf` environment (you can check it by `./waf env`). The function has the following parameters (examples of usage can be seen in `src/wrappers` directories)
  * *root* - root directory searched for includes and libraries
  * *use* - list of dependencies
  * *name* - name of checked library
  * *header_name* - list of headers
  * *fragment* - cpp code that check validity of the library (size of int etc.)
  * *libs* - list of libraries

Some MESIO functionality is dependent on third party libraries. Wrappers of there libraries are located in `src/wrappers` directories. Each wrapper with a corresponding compilation script should assure that
* it is possible to build MESIO without a particular third party library
* third party library headers are included only within a particular wrapper
* third party library is build with a required data types (e.g., integers have required size)
* third party library provides a required functionality (e.g., support parallel environment)
* calling not-linked third party library ends with an error
* wrappers resolve a potential conflict of more third party libraries

## Environment settings

Built libraries and executables are located in the `build` directory. This directory should be added into the system paths or library can be installed via `./waf install`. Before running the library, one should also set the following variables according to the number of CPU cores per compute node (CPUs) and number of MPI processes processed per node (PPN):

* OMP_NUM_THREADS - should be set to CPUs/PPN

## Source Code

The source code of the library is written in C++. Parallelization of the library is based on the [MPI](https://www.mpi-forum.org/) interface, [OpenMP](https://www.openmp.org/) for threading, and asynchronous output is performed by POSIX threads.

The source code is divided into several directories.

* basic utilities accessible through the library
  * *basis* - basic containers and utilities
  * *config* - configuration of the library
  * *esinfo* - globally accessible information (MPI, environment, logger, configuration)
* mesh pre/post-processing routines
  * *input* - the core of the mesio tool
    * *parsers* - description of parsers for available mesh database formats
    * *builders* - description of massive parallel mesh builder
  * *mesh* - stored mesh information and manipulations
  * *output* - storing the results into output database and monitoring reports
* Other
  * *app* - the source code of the executable
  * *api* - MESIO API
  * *wrappers* - third party libraries wrappers
