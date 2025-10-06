# Setup Instructions

Create a directory to store this file
```bash
mkdir c-env
```
Create a projects directory:
```bash
mkdir projects
```

Build and start the environment:
```bash
docker-compose up -d
`````

# Usage Options

## Option 1: Interactive Shell
```bash
# Enter the container for interactive development
docker exec -it c-development bash

# Now you're inside the container and can:
gcc hello.c -o hello
./hello
```

## Option 2: One-off Commands
```bash
# Compile a program directly from host
docker exec c-development gcc /workspace/hello.c -o /workspace/hello

# Run the compiled program
docker exec c-development /workspace/hello

# Or combine both:
docker exec c-development sh -c "gcc /workspace/hello.c -o /workspace/hello && /workspace/hello"
```

## Option 3: Create Helper Scripts

Create a script on your host (e.g., c-compile.sh):
```bash 
#!/bin/bash
docker exec c-development gcc /workspace/"$1" -o /workspace/"${1%.*}"
docker exec c-development /workspace/"${1%.*}"
```

Then use: `./c-compile.sh hello.c`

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
c-env/
├── Dockerfile
└── projects/           # Your C source files go here
├── hello.c
├── program1.c
└── ...
```

The projects directory is mounted as a volume, so any files you create or modify will persist on your host machine even when the container is stopped.