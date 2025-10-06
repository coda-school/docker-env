# Setup Instructions

Create a directory to store this file
```bash
mkdir c-env
```
Create a projects directory:
```bash
mkdir projects
```

# Usage Options

Build and start the environment:
```bash
# For Linux/MacOS
docker run -it -v $(pwd):/workspace <image>

#For Windows
docker run -it -v ${pwd}:/workspace <image>
`````

Then use it inside your shared volume :

```bash 
#Inside your container
gcc hello.c -o hello
```


# What's Included
The environment includes:

- gcc/g++: C/C++ compilers
- gdb: Debugger
- make/cmake: Build tools
- valgrind: Memory debugging
- vim/nano: Text editors
- git: Version control

# File Structure
```
bas-niveau/
├── Dockerfile
└── projects/           # Your C source files go here
├── hello.c
├── program1.c
└── ...
```

The projects directory is mounted as a volume, so any files you create or modify will persist on your host machine even when the container is stopped.