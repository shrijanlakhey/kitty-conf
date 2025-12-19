# kitty-conf
A high-performance Kitty terminal configuration featuring the Catppuccin Macchiato theme, JetBrains Mono Nerd Font, and smooth cursor trail animations. Optimized for high refresh rate monitors.


# 🐈 Kitty Terminal Config: Macchiato Performance

A high-performance, aesthetic terminal configuration for [Kitty](https://sw.kovidgoyal.net/kitty/). This setup balances the cozy **Catppuccin Macchiato** color palette with ultra-low latency settings and smooth "liquid" animations.

---

## ✨ Key Features

* **🎨 Theme:** [Catppuccin Macchiato](https://github.com/catppuccin/kitty) with `0.85` opacity and hardware-accelerated background blur.
* **⚡ Performance:** * Low `repaint_delay` (8ms) and `input_delay` (1ms) for a snappy, zero-lag feel.
    * `sync_to_monitor` enabled to eliminate screen tearing on high refresh rate displays.
* **🖱️ Smooth Cursor:** A custom "Liquid" cursor trail using a 30-frame decay for a smooth gliding animation.
* **🔡 Typography:** Uses **JetBrains Mono Nerd Font** at size 16 for maximum readability and full icon support.
* **🪟 Layout:** Optimized window padding (10) and disabled close-window confirmation for a faster workflow.

---

## 🚀 Installation

### 1. Prerequisites
Ensure you have the following installed:
* **Kitty Terminal** (v0.30.0+ required for the `cursor_trail` feature).
* **JetBrains Mono Nerd Font**:
    ```bash
    # Example for macOS (Homebrew)
    brew install --cask font-jetbrains-mono-nerd-font

    # Example for Arch Linux
    sudo pacman -S ttf-jetbrains-mono-nerd
    ```

### 2. Setup
Clone this repository and link the configuration to your `.config` folder:

```bash
# Backup your old config if it exists
mv ~/.config/kitty/kitty.conf ~/.config/kitty/kitty.conf.bak

# Clone the repository
git clone [https://github.com/shrijanlakhey/kitty-conf.git](https://github.com/shrijanlakhey/kitty-conf.git) ~/.config/kitty_repo

# Symlink the config so updates are tracked by git
ln -s ~/.config/kitty_repo/kitty.conf ~/.config/kitty/kitty.conf
