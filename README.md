# btw-ollama
Series of scripts that sets up an ollama server for
when you need to set it up for yourself.

## Requirements
`apptainer` is vaialable on $PATH, or user has `curl`, `rpm2cpio`, and `cpio`
installed (RHELative Distros, or packages installed on Debian-based Distros).

## Config file format
Edit the config file named `config.ini` to change where the `apptainer` binary
will be found an/or built (`$APPTAINER`), and the `ollama.sif` file will be deposited (`$OUTDIR`)

By default, we work out of `/tmp`, so you'll need to edit the `config.ini` if you have a
tiny `tmpfs` system for `/tmp`. I won't show you the $HOME version because it has consequences...

### `config.ini`

```
APPTAINER=/tmp/$USER/ollama
OUTDIR=/tmp/$USER/ollama
```

## Serving suggestion

To build and start the ollama server, just `cd` into this cloned repo and run `run_server.sh`
The script will determine if `apptainer` is installed, build it if needed, build the Ollama .sif
if needed, and start up Ollama.

```
$ cd btw-ollama
$ ./run_server.sh
```

Your server should be up and running!

## GPU support...

Ollama does autodetection when it starts up. If the proper kernel modules are loaded,
you can expect GPU acceleration. If you have a specific GPU to run on, adding an extra
variable to the code may be necessary. Here we just let it find the GPU if it can.

Hint for Bill: Try `modprobe nvidia-current-uvm` on the crusty debian 550 drivers...

## What next?

I am going to play with agentic pdf processesing, and set it loose on a collection of
thousands of .pdf files.

`docker run -p 7860:7860 langflowai/langflow:latest`

