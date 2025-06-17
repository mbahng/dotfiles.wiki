This is where I keep notes on setting up my workspace on new computers, both personal desktops or remote servers. 

# Linux Setup and Configuration Guide

A comprehensive guide for setting up and configuring a Linux system with essential tools and development environment.

## Table of Contents

1. [[Arch Linux Installation](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#arch-linux-installation)](#arch-linux-installation)
2. [[Disk and Filesystem Management](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#disk-and-filesystem-management)](#disk-and-filesystem-management)
3. [[Package Management](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#package-management)](#package-management)
4. [[Networking](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#networking)](#networking)
   - [[Public and Private IP Addresses](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#public-and-private-ip-addresses)](#public-and-private-ip-addresses)
   - [[Protocols and OSI Layer](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#protocols-and-osi-layer)](#protocols-and-osi-layer)
   - [[HTTP and HTTPS](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#http-and-https)](#http-and-https)
   - [[Network Tools](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#network-tools)](#network-tools)
5. [[Vim and Neovim Setup](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#vim-and-neovim-setup)](#vim-and-neovim-setup)
   - [[Vim vs Neovim](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#vim-vs-neovim)](#vim-vs-neovim)
   - [[Configuration](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#configuration)](#configuration)
   - [[Troubleshooting](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#troubleshooting)](#troubleshooting)
6. [[LaTeX Setup](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#latex-setup)](#latex-setup)
   - [[VimTex Configuration](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#vimtex-configuration)](#vimtex-configuration)
   - [[Package Management](https://claude.ai/chat/f3ab2867-fd3d-497d-a26a-d6edbea253b8#latex-package-management)](#latex-package-management)

---

## Arch Linux Installation

For Arch installation, use the September 1 ISO version and follow the comprehensive installation guide available at https://www.youtube.com/watch?v=8oCHxzJky4U.

The installation process requires careful attention to partitioning, bootloader configuration, and initial system setup.

---

## Disk and Filesystem Management

### Partitioning Requirements

You should allocate at minimum **25GB** of space for your new system. The partitioning process varies by current operating system:

**On Windows:**
- Use Disk Management to shrink existing partitions
- For complex operations, use DISKPART to handle EFI partitions
- Create sufficient unallocated space for Linux installation

**On Linux:**
- Use GParted for partition management
- May require booting from a Ubuntu live USB for partition modifications
- Download Ubuntu ISO and create bootable USB with Rufus

### Partition Structure

Create the following essential partitions:
- `/boot` - Boot partition
- `/swap` - Swap partition  
- `/` - Root partition

### Filesystem Options

Four main filesystem types are available:
- **Ext4** - Traditional and reliable
- **Btrfs** - Modern with snapshots and compression
- **XFS** - High-performance for large files
- **OpenZFS** - Advanced features with data integrity

---

## Package Management

Arch Linux uses `pacman` as its package manager. Here are the essential commands:

### Basic Operations

**Install packages:**
```bash
sudo pacman -S pkg1 pkg2
```

**Remove packages:**
```bash
sudo pacman -R pkg          # Basic removal
sudo pacman -Rs pkg         # Remove with dependencies
sudo pacman -Rns pkg        # Remove with dependencies and config files
sudo pacman -Rc pkg         # Remove with dependent packages
```

**Update system:**
```bash
sudo pacman -Syu            # Full system update
sudo pacman -Syy            # Force refresh package databases
```

### Query Operations

**List packages:**
```bash
pacman -Q                   # All installed packages
pacman -Qi pkg              # Detailed package info
pacman -Ql pkg              # Files provided by package
pacman -Qdt                 # Orphaned packages
pacman -Qu                  # Available updates
pacman -Qet                 # Explicitly installed packages
```

### Advanced Management

**Dependency trees:**
```bash
pactree pkg                 # View dependency tree (requires pacman-contrib)
```

**Cache management:**
```bash
paccache -r                 # Keep 3 most recent versions
pacman -Sc                  # Remove uninstalled packages from cache
pacman -Scc                 # Remove all cached packages
```

**Package information:**
```bash
expac -H M '%m\t%n' | sort -h                           # Package sizes
expac --timefmt='%Y-%m-%d %T' '%l\t%n' | sort | tail -n 20  # Last 20 installed
```

**Configuration:**
- Main config: `/etc/pacman.conf`
- Package cache: `/var/cache/pacman/pkg/`

---

## Networking

Understanding networking is crucial for API troubleshooting, cybersecurity, and system administration.

### Key Networking Concepts

When designing network systems, consider:
1. How to uniquely identify computers (IP addresses)
2. How to establish connections (hardware/signals)
3. What protocols to use for communication
4. How to implement security measures

### Public and Private IP Addresses

**Find your public IPv4 address:**
```bash
curl ifconfig.me
```

**Find your private IP address:**
```bash
ip -c a
```

**Understanding the output:**
- `lo` - Loopback interface (127.0.0.1)
- `wlan*` - WiFi connections
- `eth*` - Ethernet connections

Each device has both public and private IPs when connected to the internet. Connections are established using IP addresses combined with ports (65,536 ports available per device).

### Protocols and OSI Layer

The **Open Systems Interconnection (OSI) model** provides a 7-layer communication standard:

1. **Physical Layer** - Raw bit transmission over physical medium
2. **Data Link Layer** - Data frame transmission between connected nodes
3. **Network Layer** - Multi-node network management, addressing, routing
4. **Transport Layer** - Reliable data segment transmission
5. **Session Layer** - Communication session management
6. **Presentation Layer** - Data translation, encoding, encryption
7. **Application Layer** - High-level protocols (HTTP, FTP, etc.)

### HTTP and HTTPS

**HTTP (Hypertext Transfer Protocol):**
- Layer 7 implementation
- Transfers data in clear text
- Default port: 80
- Suitable for non-sensitive data

**HTTPS (Secure HTTP):**
- Layer 4 implementation with encryption
- Uses SSL/TLS for security
- Default port: 443
- Required for sensitive data transfer
- Indicated by `https://` prefix and padlock symbol

### Network Tools

**curl - Data transfer utility:**
```bash
curl mbahng.com                    # Display webpage content
curl -o myFile.txt mbahng.com      # Save to specific file
curl -O ubuntu_iso.iso             # Save with original filename
```

**Additional tools:**
- `wget` - File downloading
- `nmap` - Network scanning
- `nslookup` - DNS lookup
- `whois` - Domain information  
- `tcpdump` - Packet capture
- `dig` - DNS lookup utility

---

## Vim and Neovim Setup

Vim is available on every Linux system, while Neovim may require installation. Learning Vim significantly improves coding efficiency and system administration capabilities.

### Benefits of Learning Vim

1. **Deep editor knowledge** - Master your development environment
2. **Rich plugin ecosystem** - Extensive customization options
3. **Increased productivity** - Faster navigation and editing
4. **Server compatibility** - Essential for remote system administration
5. **Lightweight** - Quick file editing without heavy IDEs

### Vim vs Neovim

**Key differences:**
1. **Configuration** - Neovim supports Lua (cleaner than Vimscript)
2. **Mouse support** - Neovim includes mouse control by default
3. **Plugin compatibility** - Some plugins are Neovim-exclusive

### Configuration

**Vim configuration:**
- Config file: `~/.vimrc`
- Plugins directory: `~/.vim/`

**Neovim configuration:**
- Config directory: `~/.config/nvim/`
- Main file: `~/.config/nvim/init.lua`
- Plugins location: `~/.local/share/nvim/site/pack/packer/`
  - `start/` - Auto-loaded plugins
  - `opt/` - Lazy-loaded plugins

**Neovim structure:**
- `init.lua` - Main configuration entry point
- `lua/user/options.lua` - Basic options
- `lua/user/keymaps.lua` - Key mappings
- Plugin-specific configuration files

### Troubleshooting

**Health check:**
```vim
:checkhealth
```

**Plugin issues:**
1. Delete problematic plugin directory in `pack/packer`
2. Run `:PackerInstall` to re-download
3. Ensure all dependencies are installed and in `$PATH`

---

## LaTeX Setup

LaTeX provides excellent document preparation, especially for academic and technical writing. This guide covers local desktop setup as an alternative to Overleaf.

### Prerequisites

Install a PDF viewer like `zathura` (lightweight with vim navigation):
```bash
sudo pacman -S zathura
```

### VimTex Configuration

**Install VimTex plugin:**
```lua
use 'lervag/vimtex'
```

**Install TeX Live:**
Download from https://tug.org/texlive/quickinstall.html

```bash
sudo perl ./install-tl --scheme=small
```

**Installation options:**
- `--scheme=small` - Installs ~350 packages (vs. 5000 in default)
- `--location` - Set server location if needed
- Avoid `--no-interaction` to customize `--texuserdir`

**Add binaries to PATH** for `tlmgr` access and VimTex integration.

**Install latexmk compiler:**
```bash
sudo tlmgr install latexmk
```

**Verify installation:**
```vim
:checkhealth
```

### LaTeX Package Management

**Location:** `/usr/local/texlive/202*/`

**Essential tlmgr commands:**

```bash
# List all available packages
tlmgr list

# List installed packages  
tlmgr list --only-installed

# Install packages with dependencies
sudo tlmgr install amsmath tikz

# Reinstall package
sudo tlmgr install amsmath --reinstall

# Remove package
sudo tlmgr remove amsmath
```

**Reference:** Complete tlmgr documentation available at http://tug.ctan.org/info/tlmgrbasics/doc/tlmgr.pdf

---

## Additional Notes

This guide provides a foundation for a productive Linux development environment. Each section can be expanded based on specific needs and use cases. Regular system maintenance, security updates, and backup strategies should be implemented as part of ongoing system administration.
