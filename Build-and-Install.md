### Downloading CSERIO
You can either clone the `main` branch of the github repository with the command:

`git clone https://github.com/RyanVNgo/CSERIO.git`

Or you can download the latest release at [https://github.com/RyanVNgo/CSERIO/releases](https://github.com/RyanVNgo/CSERIO/releases).

***

### Building CSERIO on Unix Systems
The CSERIO library is build by typing the commands:

```
> ./configure [--prefix=/target/install/path]
> make
> make install (optional)
```

The `make` command will create the `libcserio.a` library file and dump it into the `src` directory. The required header files are also in the `src` directory.

The `--prefix` argument specifies the path to the directory that CSERIO will install the include and library files when the optional `make install` command is run. When installed, two new directories (if no already present) will be created in the target directory: `/include` and `/lib`.

