# GoFrame CLI & Automation Patterns

This guide focuses on leveraging the `gf-cli` tool to automate repetitive tasks and maintain a clean project structure.

## Core Tool: `gf`

The `gf` command line tool is essential for GoFrame development. Always favor its generation commands over manual coding.

## Command Overview

```bash
gf COMMAND [OPTION]

COMMAND
  env       # show current Golang environment variables
  run       # running go codes with hot-compiled-like feature
  gen       # automatically generate go files for dao/do/entity/pb/pbentity
  init      # create and initialize an empty GoFrame project
  pack      # packing any file/directory to a resource file, or a go file
  build     # cross-building go project for lots of platforms
  docker    # build docker image for current GoFrame project
  install   # install gf binary to system
  version   # show version information of current binary
```

## 1. Project Initialization (`gf init`)

### ✅ Correct Pattern
```bash
# Initialize a new project (single-repo mode, default)
gf init my-project

# Initialize with mono-repo mode
gf init my-project -m
```

Since v2, the template is embedded in the binary - no remote dependency required.

## 2. Code Generation (`gf gen`)

The `gen` command is the **most important** CLI feature for automation:

| Command | Description |
|---------|-------------|
| `gf gen ctrl` | Generate controller/sdk from API definitions |
| `gf gen dao` | Generate DAO/DO/Entity from database |
| `gf gen service` | Generate service interfaces from logic |
| `gf gen enums` | Generate enums go file from code |
| `gf gen pb` | Generate protobuf go files from .proto |
| `gf gen pbentity` | Generate entity messages in protobuf3 format |

### 2.1 Generate DAO Layer (`gf gen dao`)

Configure database in `hack/config.yaml`:
```yaml
gfcli:
  gen:
    dao:
    - link:     "mysql:root:password@tcp(127.0.0.1:3306)/mydb"
      tables:   "user,order"
      descriptionTag: true
      noModelComment: false
```

```bash
gf gen dao
```

Generated files:
- `internal/dao/*.go` - Data Access Objects (singleton pattern)
- `internal/model/do/*.go` - Domain Objects (for mutations)
- `internal/model/entity/*.go` - Entity structs (DB table mapping)

### 2.2 Generate Service Interfaces (`gf gen service`)

GoFrame uses "Design by Interface". Write implementation in `internal/logic/`, then generate interfaces.

```bash
gf gen service
```

This parses logic implementations and generates `internal/service/*.go` interfaces.

### 2.3 Generate Controllers (`gf gen ctrl`)

Parse API definitions and generate controller stubs:

```bash
gf gen ctrl
```

This reads `api/*/v1/*.go` files with `g.Meta` tags and generates `internal/controller/` files.

### 2.4 Generate Protobuf (`gf gen pb`)

For gRPC microservices:

```bash
gf gen pb
```

This compiles `.proto` files and generates both protobuf Go files and controller files.

## 3. Hot-Reload Development (`gf run`)

```bash
gf run main.go
```

Monitors file changes and automatically recompiles/restarts the application.

## 4. Cross-Platform Build (`gf build`)

```bash
gf build
```

Builds executables with embedded version info (Go version, GF version, Git commit).

## 5. Docker Build (`gf docker`)

```bash
gf docker
```

Builds a Docker image for the current project.

## Configuration File: `hack/config.yaml`

Most `gf gen` commands read their configuration from `hack/config.yaml`:

```yaml
gfcli:
  gen:
    dao:
    - link:     "mysql:root:password@tcp(127.0.0.1:3306)/mydb"
      tables:   ""
      removePrefix: "gf_"
      descriptionTag: true
      noModelComment: false
    
    ctrl:
      srcFolder: "./api"
      dstFolder: "./internal/controller"
      
    service:
      srcFolder: "./internal/logic"
      dstFolder: "./internal/service"
```

## Key Principles
- **Keep `hack/config.yaml` updated**: Most `gf gen` tools rely on this configuration.
- **Don't touch generated folders**: `internal/dao`, `internal/model/entity`, and `internal/service` should not be modified manually.
- **Run `gen service` after logic changes**: Ensure service interfaces stay in sync.
- **Use CLI for all boilerplate**: Never hand-write DAO or service interface code.

## 6. Framework Upgrade (`gf up`)

Update framework and fix incompatibilities automatically:

```bash
gf up
```

This updates both the main framework and CLI tool, and fixes breaking changes.

## 7. Compatibility Fix (`gf fix`)

Fix breaking changes after framework upgrade (v2.3+):

```bash
gf fix
```

Automatically updates local code to handle minor compatibility issues.

## 8. Debug Mode

Enable debug logging for troubleshooting CLI issues:

```bash
gf build main.go --debug
gf gen dao --debug
```

## 9. Makefile Integration (v2.5+ Recommended)

For complex builds, combine commands in a Makefile:

```makefile
.PHONY: all build dao ctrl service

all: dao service ctrl build

dao:
	gf gen dao

service:
	gf gen service

ctrl:
	gf gen ctrl

build:
	gf gen enums
	gf build main.go

docker:
	gf docker
```

## 10. Additional Options for `gf init`

| Option | Description |
|--------|-------------|
| `-m, --mono` | Initialize Monorepo project |
| `-a, --monoApp` | Add new app in Monorepo |
| `-u, --update` | Use latest framework version |
| `-g, --module` | Custom module name |
