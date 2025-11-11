# Multiping

A visual network monitoring tool that pings multiple targets simultaneously and displays real-time results with color-coded indicators.

## Quick Start

```bash
# Clone and run
git clone https://github.com/robertbergman2/multiping.git
cd multiping
chmod +x multiping
./multiping
```

For detailed installation instructions, see [INSTALL.md](INSTALL.md).

## Features

- **Multi-target monitoring**: Ping multiple hosts simultaneously
- **Visual scrolling display**: Color-coded blocks showing ping status over time
- **IPv4 and IPv6 support**: Works with both IP versions
- **Hostname resolution**: Accepts hostnames and resolves them to IPs
- **Multiple input methods**: Direct arguments, file-based, or piped from stdin
- **Helpful tips**: Shows usage examples when running with default targets
- **Graceful shutdown**: Clean exit with statistics on Ctrl+C
- **Cross-platform**: Works on Linux, macOS, and Windows

## Color Legend

- 🟩 **Green**: Good ping (<100ms)
- 🟨 **Yellow**: Slow ping (>100ms)
- 🟥 **Red**: Lost packet

## Usage

### Default targets
```bash
./multiping
```
Monitors default targets: 8.8.8.8, 1.1.1.1, 9.9.9.9

When run without arguments, the tool displays helpful tips on how to add more IP addresses.

### Direct IP addresses or hostnames
```bash
./multiping 8.8.8.8 1.1.1.1
./multiping google.com cloudflare.com
./multiping 8.8.8.8 google.com 1.1.1.1
```

### Load targets from file
```bash
./multiping -f targets.txt
./multiping --file hosts.txt
```

### Pipe IP addresses from stdin
```bash
echo -e "8.8.8.8\n1.1.1.1\ngoogle.com" | ./multiping
cat targets.txt | ./multiping
```

### File format
Create a text file with one target per line:
```
8.8.8.8
1.1.1.1
2001:4860:4860::8888
google.com
# Comments start with #
```

### Priority order
When multiple input methods are available, multiping uses this priority:
1. File argument (`-f targets.txt`)
2. Command-line arguments (`8.8.8.8 1.1.1.1`)
3. Piped stdin
4. Default targets

## Requirements

- Python 3.6+
- Standard library only (no external dependencies)
- ping/ping6 command available on the system

## Configuration

Edit the script to customize:
- `default_targets`: Default IPs to monitor
- `interval`: Seconds between pings (default: 2)
- `duration`: Total run time in seconds (0 = run forever)
- `ping_timeout`: Seconds to wait for ping reply (default: 2)
- `max_samples`: Number of samples visible on screen (default: 60)

## Exit

Press `Ctrl+C` to stop monitoring and view statistics.

## License

Open source - feel free to use and modify.
