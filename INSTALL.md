# Installation Guide

## Requirements

- Python 3.6 or higher
- `ping` command (pre-installed on most systems)
- `ping6` command for IPv6 support (optional, pre-installed on most Unix-like systems)

## Quick Install

### Option 1: Clone from GitHub (Recommended)

```bash
# Clone the repository
git clone https://github.com/robertbergman2/multiping.git

# Navigate to the directory
cd multiping

# Make the script executable
chmod +x multiping

# Run it
./multiping
```

### Option 2: Direct Download

```bash
# Download the script
curl -O https://raw.githubusercontent.com/robertbergman2/multiping/main/multiping

# Make it executable
chmod +x multiping

# Run it
./multiping
```

## System-Wide Installation

To make `multiping` available system-wide:

### Linux / macOS

```bash
# Option A: Install to /usr/local/bin (requires sudo)
sudo cp multiping /usr/local/bin/
sudo chmod +x /usr/local/bin/multiping

# Option B: Install to ~/.local/bin (no sudo required)
mkdir -p ~/.local/bin
cp multiping ~/.local/bin/
chmod +x ~/.local/bin/multiping

# Make sure ~/.local/bin is in your PATH
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc  # or ~/.zshrc
source ~/.bashrc  # or ~/.zshrc
```

After installation, you can run `multiping` from anywhere:
```bash
multiping
multiping 8.8.8.8 1.1.1.1
```

### Windows

#### Using WSL (Windows Subsystem for Linux)
Follow the Linux installation instructions above.

#### Using Git Bash or MinGW
```bash
# Download to a directory in your PATH
curl -O https://raw.githubusercontent.com/robertbergman2/multiping/main/multiping

# Run with Python
python multiping
```

## Platform-Specific Notes

### macOS
- Python 3 is pre-installed on macOS 10.15+ (as `python3`)
- If you need to install Python: `brew install python3`
- Both `ping` and `ping6` are available by default

### Linux (Ubuntu/Debian)
```bash
# Python is usually pre-installed, but if needed:
sudo apt update
sudo apt install python3

# ping is pre-installed in most distributions
# For IPv6 support, ensure iputils-ping is installed:
sudo apt install iputils-ping
```

### Linux (RHEL/CentOS/Fedora)
```bash
# Python is usually pre-installed, but if needed:
sudo dnf install python3

# Ensure ping utilities are installed:
sudo dnf install iputils
```

### Windows (Native)
- Install Python from [python.org](https://www.python.org/downloads/)
- Make sure to check "Add Python to PATH" during installation
- Run the script with: `python multiping`

## Verifying Installation

Check that all requirements are met:

```bash
# Check Python version (should be 3.6+)
python3 --version

# Check if ping is available
ping -c 1 8.8.8.8

# Check if ping6 is available (optional)
ping6 -c 1 2001:4860:4860::8888

# Test multiping
./multiping --help
```

## Troubleshooting

### "python3: command not found"
- On some systems, Python 3 might be installed as `python` instead of `python3`
- Try: `python --version` to check
- Update the shebang line in the script if needed: `#!/usr/bin/env python`

### "Permission denied"
- Make sure the script is executable: `chmod +x multiping`
- If running from system directories, you may need sudo

### "ping: command not found"
- Install the `iputils-ping` package (Linux) or ensure ping is in your PATH (Windows)

### IPv6 not working
- Some systems may not have `ping6` installed
- The script will attempt to fall back to `ping -6` if `ping6` is not found
- IPv6 support is optional; IPv4 will still work

### Script won't run on macOS due to security
- macOS may block downloaded scripts
- Run: `xattr -d com.apple.quarantine multiping`
- Or allow it in System Preferences → Security & Privacy

## Updating

To update to the latest version:

```bash
# If you cloned the repository
cd multiping
git pull

# If you downloaded directly
curl -O https://raw.githubusercontent.com/robertbergman2/multiping/main/multiping
chmod +x multiping
```

## Uninstalling

```bash
# Remove from system installation
sudo rm /usr/local/bin/multiping
# or
rm ~/.local/bin/multiping

# Remove cloned repository
rm -rf ~/path/to/multiping
```

## Getting Help

- View usage examples: `./multiping --help`
- Report issues: https://github.com/robertbergman2/multiping/issues
- Check README.md for detailed usage information
