# caltrain-login

A simple macOS script to help log into Caltrain WiFi when you use custom DNS servers.

## The Problem

If you use custom DNS servers (like 8.8.8.8), captive portals on trains often fail to redirect you to the login page.

## The Solution

This script temporarily clears your DNS settings, opens a captive portal page, waits for you to log in, then restores your DNS.

## Installation

```bash
# Clone the repo
git clone https://github.com/rjwalters/caltrain-login.git

# Make executable and move to your PATH
chmod +x caltrain-login/caltrain-login
sudo mv caltrain-login/caltrain-login /usr/local/bin/
```

## Usage

```bash
caltrain-login
```

The script will:
1. Clear your DNS settings (requires sudo)
2. Open http://neverssl.com in your browser
3. Wait for you to press Enter after logging in
4. Restore DNS to 8.8.8.8 and 4.4.4.4

## Customization

Edit the script to use your preferred DNS servers on the restore step.

## License

MIT
