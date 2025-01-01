### Downloading CSERIO
You can either clone the `main` branch of the github repository with the command:

`git clone https://github.com/RyanVNgo/CSERIO.git`

Or you can download the latest release at [https://github.com/RyanVNgo/CSERIO/releases](https://github.com/RyanVNgo/CSERIO/releases).

***

### Building CSERIO on Unix Systems
The CSERIO library is built by the commands:

```
> make
> make install prefix={target/directory}
```

Running `make` will build the project and create a `bin` directory. The necessary `libcserio.a` library file and `cserio.h` header file are placed into the subdirectories `/lib` and `/include` within the `bin` directory.

Running `make install` with a completed `prefix=` argument to a target directory will place the necessary files for using CSERIO into the target directory. This install mimics the file organization of the `bin` directory when running `make`. If `prefix` is not defined, `make install` will not do anything.

Example install:
```
> make install prefix=/myProject
```
Target directory final structure:
```
myProject
├── include/
│   └── cserio.h
├── lib/
│   └── libcserio.a
│
├── src/
│   ├── myProject.c
│   └── myProject_other_file.c
├── Makefile
└── README.md
```