# Hello

A command-line utility for working through an interactive menu.

## Installation

### Option 1: Building from source

```bash
# Clone or copy the source code
cd /path/to/project

# Build the binary
go build -o hello main.go

# Verify
./hello --help
```

### Option 2: Manual copying

1. **Compile or obtain the ready-made binary** `hello`

2. **Copy it to one of the following locations:**

```bash
# Option A: To your home folder (recommended)
cp hello ~/hello

# Option B: To your current working directory
cp hello /your/working/directory/

# Option C: To system PATH (if you need global access)
sudo cp hello /usr/local/bin/
```

3. **Create the config structure** (if needed):

```bash
mkdir -p menu
# Place your menu.yml and env.ini files here
```

## Usage

### Interactive mode

```bash
# Run with default config (looks for menu/menu.yml)
./hello

# Run with custom config path using the -c flag
./hello -c /path/to/my_menu.yml
./hello -c ./another_menu.yml
```

### Direct command execution

```bash
# Execute item 1 (using default config)
./hello --exec "1"

# Execute chain 1 → 2 → 3 with a specific config
./hello -c ./deploy_menu.yml --exec "1-2-3"
```

## Command-line flags

| Flag | Default | Description |
| :--- | :--- | :--- |
| `-c` | `menu/menu.yml` | **Path to the menu configuration file.** Allows you to specify a custom path to the `.yml` file. If not specified, looks for the file in the `menu` folder. |
| `--exec` | `""` | **Direct execution mode.** Allows you to execute menu items without entering interactive mode. The argument is a string with item numbers separated by hyphens (e.g., `"1-2-3"`). |

## Project structure

```
.
├── hello                 # binary (after building)
├── main.go              # source code
├── menu/                # menu folder (default path)
│   └── menu.yml         # main menu
├── env.ini              # variables (optional)
└── README.md
```

## Quick start

1. **Build the binary**
2. **Create a basic `menu/menu.yml`**:

```yaml
items:
  1:
    title: "1. List files"
    commands:
      - "ls -la"
  2:
    title: "2. Check disk space"
    commands:
      - "df -h"
```

3. **Run it**:
```bash
./hello
```

## Debugging

```bash
# Run with Delve
dlv debug --headless --listen=:40000 --api-version=2

# Compile with debug information
go build -gcflags="all=-N -l" -o hello main.go
```

## Notes

- The program looks for `menu.yml` in the `menu/` folder relative to the execution location
- If `menu.yml` is not found, you need to create it manually
- The `env.ini` file is only needed if the menu uses variables like `%(variable_name)s`
- To run the utility from any folder, copy the binary to a location in your PATH, or use an absolute path

---

**For suggestions, feedback, or contributions, please visit:** [https://dev.to/hrustbb](https://dev.to/hrustbb)