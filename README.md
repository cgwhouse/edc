# Everyday Carry

## VSCode

### Extension List

- VSCode Neovim
- C# Dev Kit, CSharpier
- XML, YAML
- Azure Pipelines, CloudFormation
- Markdown All in One + markdownlint + Markdown PDF
- Docker
- GitLens
- Prettier
- TODO Highlight
- Code Spell Checker
- Escape String
- Python
- Path Intellisense
- Material Icon Theme

### Config Backup

```json
{
  "todohighlight.keywords": [
    { "text": "NOTE:", "backgroundColor": "green", "color": "white" },
    { "text": "XXX:", "backgroundColor": "blue", "color": "white" }
  ],
  "vscode-neovim.compositeKeys": {
    "jk": {
      "command": "vscode-neovim.escape"
    }
  },
  "vscode-neovim.ctrlKeysForInsertMode": [
    "a",
    "d",
    "h",
    "j",
    "m",
    "o",
    "r",
    "t",
    "u",
    "w"
  ],
  "vscode-neovim.ctrlKeysForNormalMode": [
    "a",
    "b",
    "d",
    "h",
    "i",
    "j",
    "l",
    "m",
    "o",
    "r",
    "t",
    "u",
    "v",
    "x",
    "y",
    "z",
    "/",
    "]",
    "right",
    "left",
    "up",
    "down",
    "backspace",
    "delete"
  ]
}
```

## GNOME Extensions

- [Alphabetical App Grid](https://extensions.gnome.org/extension/4269/alphabetical-app-grid/)
- [AppIndicator and KStatusNotifierItem Support](https://extensions.gnome.org/extension/615/appindicator-support/)
- [Blur My Shell](https://extensions.gnome.org/extension/3193/blur-my-shell/)
- [Clipboard Indicator](https://extensions.gnome.org/extension/779/clipboard-indicator/)
- [Dash to Dock](https://extensions.gnome.org/extension/307/dash-to-dock/)
- [User Themes](https://extensions.gnome.org/extension/19/user-themes/)
- [Vitals](https://extensions.gnome.org/extension/1460/vitals/)

## Browser Extensions

- UBlock Origin
- Privacy Badger
- Bitwarden
- floccus
- SponsorBlock
- DeArrow
- Better TTV
- CanvasBlocker (FF only)

## fstab Backup

```shell
# "second drive"
UUID=???                                      /???/???                    ext4  defaults,noatime           0 2

# HDDs
UUID=7E88-53D4                                /mnt/Tank                   exfat umask=0000,defaults,nofail 0 2
UUID=676D-F75A                                /mnt/Oldman                 exfat umask=0000,defaults,nofail 0 2

# SELinux / openSUSE version of the above
UUID=7E88-53D4                                /mnt/Tank                   exfat uid=1000,gid=1000,umask=022,context="system_u:object_r:container_file_t:s0",defaults,nofail 0 2
```

## 3D Acceleration with KVM + NVIDIA

The [Arch Wiki](https://wiki.archlinux.org/title/Libvirt#EGL_NOT_INITIALIZED_error) now documents how to deal with this. When dealing with cgroup_device_acl in the config file, make sure that in addition to whatever the commented out default contains, and whatever the Arch wiki says, these are present too. On openSUSE, the defaults in the config file were missing /dev/kvm and others, which made me unable to boot a VM until added:

```text
# /etc/libvirt/qemu.conf

cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/kvm", "/dev/kqemu",
    "/dev/rtc","/dev/hpet", "/dev/sev",
    "/dev/dri/renderD128" 
]
```

## Vim Escape with 'jk'

```vimscript
" $HOME/.vimrc

source $VIMRUNTIME/defaults.vim

" Map key chord `jk` to <Esc>.
let g:esc_j_lasttime = 0
let g:esc_k_lasttime = 0
function! JKescape(key)
  if a:key=='j' | let g:esc_j_lasttime = reltimefloat(reltime()) | endif
  if a:key=='k' | let g:esc_k_lasttime = reltimefloat(reltime()) | endif
  let l:timediff = abs(g:esc_j_lasttime - g:esc_k_lasttime)
  return (l:timediff <= 0.05 && l:timediff >=0.001) ? "\b\e" : a:key
endfunction
inoremap <expr> j JKescape('j')
inoremap <expr> k JKescape('k')
```

## Backports for Desktop Debian

- Kernel + headers
- Firmware
- Mesa

## APT Pinning Example

"Any package that the NVIDIA repos provide, I want to be considered at a higher priority than any equivalent Debian package."

```text
# /etc/apt/preferences.d/99-nvidia

Package: *
Pin: origin "developer.download.nvidia.com"
Pin-Priority: 1001
```

## Suspend w/ Void Linux + NVIDIA + KDE Plasma

First, do this (and repeat each time the `nvidia` pkg is updated):

```shell
sudo mv /usr/libexec/elogind/system-sleep/nvidia.sh /usr/libexec/elogind/backup/
```

Then, edit `/etc/elogind/sleep.conf` to include the following:

```text
AllowSuspend=yes
SuspendByUsing=/usr/bin/zzz
HibernateByUsing=/usr/bin/ZZZ
```

## BTRFS / Snapshots

Guide which can be followed for all distributions, as long as root subvolume is created as `@rootfs`: [snapper-in-debian-guide](https://github.com/david-cortes/snapper-in-debian-guide)

After doing `mkfs`, mount the partition the standard way, then create root subvolume:

```shell
btrfs su cr /mnt/@rootfs
```

Unmount, then re-mount the new subvolume:

```shell
mount -o defaults,subvol=/@rootfs /dev/??? /mnt
```

### Creating a subvolume for VM images

```shell
sudo btrfs subvolume create /btrfsroot/@libvirt_images
sudo chattr +C /btrfsroot/@libvirt_images
sudo rm -rf /var/lib/libvirt/images
sudo mkdir -p /var/lib/libvirt/images

### Add to fstab, following same patterns that should already be in there ###

### If a nested subvolume structure is already in place (and /var is one of the subvolumes): ###
sudo mkdir -p /var/lib/libvirt
sudo rm -rf /var/lib/libvirt/images
sudo btrfs subvolume create /var/lib/libvirt/images
sudo chattr +C /var/lib/libvirt/images
```

## ZFS

Some useful commands:

```shell
# Creating a snapshot, using default Void Linux pool setup as an example
sudo zfs snapshot zroot/ROOT/void@pre-upgrade-$(date +%F)

# Deleting a snapshot
sudo zfs destroy zroot/ROOT/void@name-of-snapshot

# Deleting a boot environment
sudo zfs destroy -R zroot/ROOT/void

# Renaming a boot environment
sudo zfs rename zroot/ROOT/void-clone zroot/ROOT/void

# Listing boot environments and snapshots
zfs list -r zroot/ROOT
zfs list -t snapshot -r zroot/ROOT
```

## Firewall Config

```shell
# Deny all incoming traffic to the host by default
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH so you don't lock yourself out
sudo ufw allow ssh

# Enable the firewall
sudo ufw enable
```

## SSH Config Example

```plaintext
# Reminder: .ssh directory needs 700 permissions, key files need 600
Host some-alias-for-host
    HostName ip-or-dns-goes-here
    User username-to-ssh-with
    IdentityFile path/to/id
```

## Unbound with Cloudflare Upstream

```text
server:
    # If no logfile is specified, syslog is used
    # logfile: "/var/log/unbound/unbound.log"
    verbosity: 0

    interface: 127.0.0.1
    port: 5335
    do-ip4: yes
    do-udp: yes
    do-tcp: yes

    # May be set to no if you don't have IPv6 connectivity
    do-ip6: yes

    # You want to leave this to no unless you have *native* IPv6.
    prefer-ip6: no

    # Trust glue only if it is within the server's authority
    harden-glue: yes

    # Require DNSSEC data for trust-anchored zones, if such data is absent, the zone becomes BOGUS
    harden-dnssec-stripped: yes

    # Don't use Capitalization randomization as it known to cause DNSSEC issues sometimes
    use-caps-for-id: no

    # Reduce EDNS reassembly buffer size.
    edns-buffer-size: 1232

    # Perform prefetching of close to expired message cache entries
    prefetch: yes

    # One thread should be sufficient, can be increased on beefy machines.
    num-threads: 1

    # Ensure kernel buffer is large enough to not lose messages in traffic spikes
    so-rcvbuf: 1m

    # Ensure privacy of local IP ranges
    private-address: 192.168.0.0/16
    private-address: 169.254.0.0/16
    private-address: 172.16.0.0/12
    private-address: 10.0.0.0/8
    private-address: fd00::/8
    private-address: fe80::/10

    # Ensure no reverse queries to non-public IP ranges (RFC6303 4.2)
    private-address: 192.0.2.0/24
    private-address: 198.51.100.0/24
    private-address: 203.0.113.0/24
    private-address: 255.255.255.255/32
    private-address: 2001:db8::/32

    # --- HYBRID CONFIGURATION ADDITION ---
    # Point Unbound to the system's root certificates to verify the TLS connection
    tls-cert-bundle: "/etc/ssl/certs/ca-certificates.crt"

# --- UPSTREAM FORWARDING RULES ---
forward-zone:
    # The "." means "all queries"
    name: "."
    # Enable DNS-over-TLS
    forward-tls-upstream: yes

    # Cloudflare Primary and Secondary IPv4
    forward-addr: 1.1.1.1@853#cloudflare-dns.com
    forward-addr: 1.0.0.1@853#cloudflare-dns.com

    # Cloudflare Primary and Secondary IPv6 (Included since do-ip6 is 'yes')
    forward-addr: 2606:4700:4700::1111@853#cloudflare-dns.com
    forward-addr: 2606:4700:4700::1001@853#cloudflare-dns.com
```

## Improve NTP Resiliency for Power Outages

```text
# Comment out the pool lines
# pool pool.ntp.org iburst

# Add static IPs (e.g., Google Time)
server 216.239.35.0 iburst
server 216.239.35.4 iburst
```

## Ensure Media Drive is Mounted Before Starting Docker Daemon

After executing `sudo systemctl edit docker.service`, apply the following:

```ini
[Unit]
Requires=mnt-<name of drive>.mount
After=mnt-<name of drive>.mount

# On openSUSE, I also needed these lines for networking to work within a VM.
# I think I also had to install iptables-backend-nft
[Service]
ExecStartPost=/usr/sbin/iptables -P FORWARD ACCEPT
```

Where `<name of drive>` is based on what's in fstab.

## Custom Plymouth Theme on openSUSE

1. Download theme from github and put the theme folder alongside the other Plymouth themes
2. Install `plymouth-plugin-script`, `plymouth-plugin-label`, and `plymouth-plugin-label-ft`
3. Execute the following, using catppuccin-mocha as an example:

   ```shell
   sudo plymouth-set-default-theme -R catppuccin-mocha

   # Probably same thing as update-alternatives, just manual:
   sudo ln -sf /usr/share/plymouth/themes/catppuccin-mocha/catppuccin-mocha.plymouth /usr/share/plymouth/themes/default.plymouth
   ```

4. Create `/etc/dracut.conf.d/plymouth.conf` (I think a couple of these paths are wrong, double check them):

   ```text
   add_dracutmodules+=" plymouth "
   install_items+=" /usr/lib64/plymouth/script.so /usr/lib64/plymouth/label.so /usr/lib64/plymouth/label-ft.so "
   ```

5. Create `/etc/dracut.conf.d/nvidia.conf` (Early KMS loading):

   ```text
   add_drivers+=" nvidia nvidia_modeset nvidia_uvm nvidia_drm "
   ```

6. Add `plymouth.theme=catppuccin-mocha` to `/etc/kernel/cmdline`
7. Execute the following:

   ```shell
   sudo dracut -f
   sudo sdbootutil remove-kernel $(uname -r)
   sudo sdbootutil add-kernel $(uname -r)
   ```

## Fix cursor size in Bolt

Discovered on openSUSE with Niri, may apply to other distros or window manager setups, and may fix other applications built on CEF.

Add these flags to the .desktop entry, making local copy in `.local/share`: `--enable-features=UseOzonePlatform --ozone-platform=wayland`

## Setting refresh rate of a monitor during early boot

See what displays are available:

```shell
grep -H "^connected$" /sys/class/drm/*/status
```

Append a kernel argument as follows:

```text
video=<connector>:<width>x<height>@<refresh_rate>
```

## Distrobox stuff

```shell
# Create container with its own home directory (Debian 13 as example)
# Prefer toolbox images where possible
distrobox create --name dev --image quay.io/toolbx-images/debian-toolbox:13 --home ~/example/directory

# Create .desktop entry for something installed in container, add --delete to clean it up
distrobox-export --app code

# General pattern for symlinking stuff from host home into container home
ln -s "$DISTROBOX_HOST_HOME/<path>" ~/<path>

# OMZ
ZSH="$HOME/.oh-my-zsh" <usual oh-my-zsh install command goes here>"
```

## Nerd Fonts

```ini
# ~/.config/systemd/user/nerd-fonts-update.service
[Unit]
Description=Update Nerd Fonts
After=network-online.target

[Service]
Type=oneshot

# Needed because the getnf installer writes a temp file to the current dir
WorkingDirectory=%T

ExecStartPre=/usr/bin/bash -c 'curl -fsSL https://raw.githubusercontent.com/getnf/getnf/main/install.sh | bash -s -- --silent'
ExecStart=%h/.local/bin/getnf -U
ExecStartPost=/usr/bin/fc-cache -f %h/.local/share/fonts
```

```ini
# ~/.config/systemd/user/nerd-fonts-update.timer
[Unit]
Description=Weekly Nerd Fonts update

[Timer]
OnCalendar=weekly
Persistent=true
RandomizedDelaySec=1h

[Install]
WantedBy=timers.target
```

## LazyVim Config Backup

```lua
-- options.lua
vim.g.loaded_perl_provider = 0 -- Disable perl
vim.g.loaded_ruby_provider = 0 -- Disable ruby
vim.g.autoformat = false -- Disable format on save
vim.opt.relativenumber = false -- Disable relative line numbers

--keymaps.lua
vim.keymap.set("i", "jk", "<ESC>", { silent = true })
```

## Setup Guide for ISO-based (Old) Games

To drop a file from host into VM when virtiofs not available, create ISO and then mount:

```shell
mkisofs -o <output file name>.iso <target file>
```

Dealing with `.bin` and `.cue` files, using Bioscopia as an example:

1. Convert CD1 .bin and .cue to .iso using:

   ```shell
   bchunk <bin file>.bin <cue file>.cue <name of thing to output>
   ```

2. Re-extract CD1 .iso so you have the real contents in a folder, create .zip
3. `mkisofs` this .zip and create folder on Desktop with CD1 contents
4. Unmount CD1 from VM, `bchunk` CD2 and mount to VM
5. Install QuickTime and game from CD1 Desktop folder in VM

## Tmux Config

```shell
# ~/.tmux.conf

# Options to make tmux more pleasant
set -g mouse on
set -g default-terminal "tmux-256color"

# Configure the catppuccin plugin
set -g @catppuccin_flavor "mocha"
set -g @catppuccin_window_status_style "rounded"

# Load catppuccin
run ~/.config/tmux/plugins/catppuccin/tmux/catppuccin.tmux
# For TPM, instead use `run ~/.config/tmux/plugins/tmux/catppuccin.tmux`

# Make the status line pretty and add some modules
set -g status-left ""
set -g status-right "#{E:@catppuccin_status_user}"
set -ag status-right "#{E:@catppuccin_status_directory}"

# replace C-b by C-a
set -gu prefix2
unbind C-a
unbind C-b
set -g prefix C-a
bind C-a send-prefix

# Start windows and panes index at 1, not 0
set -g base-index 1
setw -g pane-base-index 1

# Ensure window index numbers get reordered on delete
set-option -g renumber-windows on

# Neovim :checkhealth
set-option -sg escape-time 10
set-option -g focus-events on
set-option -a terminal-features 'xterm-256color:RGB'
```

## Random Commands

`ln -sf /path/to/real/file /desired/location/of/symlink`

`sudo chown -R username:username absolute-path-to-folder`

`sudo grub-mkconfig -o /boot/grub/grub.cfg`

`sdbootutil update-all-entries`

`fsck.ext4 -y /dev/???`
