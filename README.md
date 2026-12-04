# prebuilt-libs

Prebuilt native libraries and development headers for reuse across personal C/C++ projects.

## Supported Platforms

| Platform | Architecture | Status |
|---|---|---|
| Linux | x86_64 | Available |

## Libraries

| Library | Version | Linkage |
|---|---|---|
| GLFW | 3.6.0 | Static |
| GLEW | 2.3.4 | Static |

## Directory Structure

```text
native-deps/
└── linux/
    └── x86_64/
        ├── glfw/
        │   ├── include/
        │   └── lib/
        └── glew/
            ├── include/
            └── lib/
```

## Usage

Add the appropriate include and library directories to your build system.

### Makefile Example

```makefile
DEPS = path/to/native-deps/linux/x86_64

INCLUDES = -I$(DEPS)/glfw/include \
           -I$(DEPS)/glew/include

LIBS = -L$(DEPS)/glfw/lib \
       -L$(DEPS)/glew/lib \
       -lglfw3 -lGLEW -lGL
```

Additional system libraries may be required depending on the platform and build configuration.

## Notes

- Libraries are organized by operating system and architecture.
- Each library retains its original license.
- System dependencies are not included in this archive.