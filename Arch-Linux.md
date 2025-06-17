For Arch installation, use the September 1 ISO version and follow the comprehensive installation guide available at https://www.youtube.com/watch?v=8oCHxzJky4U.

The installation process requires careful attention to partitioning, bootloader configuration, and initial system setup.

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

## Vim and Neovim Setup

Vim is available on every Linux system, while Neovim may require installation. Learning Vim significantly improves coding efficiency and system administration capabilities.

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

### Desktop Environment / Windows Manager 

In this context, the DE and WM are the same thing. If the installation package does not come with a desktop environment, you won't even have a GUI to work with. I used GNOME + Ubuntu and Qtile + Arch, and I tend to prefer tiling windows managers, but other choice include KDE Plasma, Cinamon, Hyprland, i3. All these packages have their benefits and drawbacks.


### Audio 

There are mainly 2 sound software drivers: pulseAudio and pipewire. I've had a few problems with pulseAudio on Ubuntu so I currently use pipewire for Arch.   

### Bluetooth 

Install blueman for audio. Watch this video: https://www.youtube.com/~D_RdJjCU&t=298s for bluetooth on Arch. Should be straightforward to connect. 

### Monitor Control 

You should install xrandr and arandr, which provide both graphical and command line interfaces to switch monitor configurations. 

### Touchpad 

If you have a touchpad and are running on X11, then you should install xinput, which is the `xorg-xinput` package. Then follow the steps in the Arch Wiki to set up custom settings like right clicking, scroll direction, touch to click, etc. 

### File Manager

Note that this is not the same thing as a file system. This includes nemo, nautilus. 

### Additional Package Managers 
All the packages that you need should be available within the default package manager (apt, pacman, etc.). For Arch, yay is very important to download from the AUR and flatpak/snapd are good for Ubuntu. Also follow the video above to get the top 10 fastest routes for downloading, and allow parallel downloading. 


### SSH, Bash, and Git 
You can first download git but to git clone with ssh, you need to set up some default configuration files.  

You first make a key using ssh-keygen and just accept defaults. Now you want to activate the ssh-agent, so you do the eval "$(ssh-agent -s)" and then you do ssh-add ~/.ssh/id_ed2551 and then you do ssh-add ~/.ssh/id_ed25519. You paste the public key on github and whatever other organization sites you may need to ssh into. Then you can edit the ~/.ssh/config file to make things a bit easier. 

Now you also probably want to configure your bash terminal. This can be done through the .bashrc file, where you can change the color and prompt for your terminal. It is also needed for permanently adding stuff to the $PATH. 

## Additional Packages & Setup 

While you on this just download `htop`, `tree`, `nvtop`, `cmatrix`, `pactl` (to control audio),  

### Media

To me, the most important traits of these programs is that it is lightweight, fast, good keyboard shortcuts, and is aesthetic.  
  1) PDF Viewer: zathura (nice CLI like Vim, good with vimtex) 
  2) Image Viewer: nomacs (feh is too lightweight and has too little functionality, but I still need it since it's needed to set a background wallpaper for picom) 
  3) Video Player: mpv 
  4) Screenshot Tool: flameshot 

You then want to set up default applications for when you're opening files by double clicking on them. To set them, install `perl-file-mimeinfo` and look at the Arch Wiki guide here (https://wiki.archlinux.org/title/default_applications) to set them. 

### Browser 
You can download whatever, but my preferences in order are: Nightly, Firefox, Brave, Chrome, Edge. 

### Vim/Neovim & Vimtex 
You should have vim installed already. Now you install vim-plug by going on the github page and running their commands. Then you take the config file and run everything. You may have problems installing coc and vimtex. coc you need to install nodejs. For vimtex you need to make sure zathura (plus the other plugins that helps it render pdfs, epub, etc) are installed, and finally make sure that when you run. 

### VScode

First you want to install VScode (for Arch make sure to install the proprietary version by Microsoft since for the Arch one the ssh doesn't work). Then if you sign in you should have all your configurations and extensions loaded, which is good. 


### Python & Conda 

The next thing to do is to install Python, which you can do using yay or apt. It's not hard. Now I like to use the conda package manager since I do a lot of machine learning. I install miniconda3 from the website (prefer to do it over the apt or yay repository, and check where it is saved (could be in /opt/miniconda3 or /mbahng/miniconda3 or ~/.conda). You want your base environment to be minimial and almost never used. I personally don't install anything on there. I create one environment called `torch-base` which contains just a working installation of PyTorch. You must be very careful to check these dependencies (as of Nov 2023, PyTorch completely supports up to Python 3.10, though Python 3.12 is out). You want this env to be the rock solid deep learning package you can always fall back to or copy in case other ones break (which has happened to me quite often). The environment yaml and txt files are in this repo.  


### Julia 
This can be easily done in with the default package manager (e.g. yay for Arch). 


### C++ 


### JavaScript 


### Flutter & Dart 


### Connect to Nvidia GPU  Driver

Then run nvidia-smi to see if it's working. Then install pytorch and see if it detects cuda.
https://github.com/~rnel-parameter.

### Work & Social Applications 
I'll list some that I use: Zulip, Slack, Caprine (Facebook Messenger), Bluebubbles (iMessage), Whatsapp, Simplenote, Zoom, Skype, Discord. 

### Music Players 

Spotify does the job for me. 

### Gaming 
Lutris with Overwatch, and make sure you can connect it to the GPU driver. Additional gaming software packages would be good.
https://www.reddit.com/r/wine_gaming/comments/bkvhdx/play_overwatch_on_archlinux_with_3_steps/

### Virtual Machines

Install VirtualBox 

### Custom Scripts 

'mkdir /bin/custom_scripts' and put it into PATH in ~/.bashrc. 
Get the wiki, vimtex, and vstex commands all ready.

### Organizing Dotfiles  

Set up configuration folders with symbolic links and update it with the stuff in this repository.


### Startup Programs
The ~./xprofile file runs everything when X loads up. 


## Ricing 

### Qtile & Picom 

WARNING: Do not change under section `Corners`, the variable `corner-radius` to anything other than 0 (or whatever the default is). Doing this led to extremely large memory leaks in the shared RAM in my comptuer, which led to a huge headache solving it.  

### Conky 

---