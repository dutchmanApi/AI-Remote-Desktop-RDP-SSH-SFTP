# AI Remote Desktop: RDP, SSH & SFTP

Connect to cloud servers without leaving VS Code. Manage saved hosts in the **Cloud RDP Manager** activity bar view.

## Features

- **Embedded RDP desktop** with screen fitting, keyboard, and mouse input.
- **SSH terminal** for interactive server administration.
- **SFTP file browsing** from the server tree, with remote files opened in VS Code.
- **SSH password or private-key authentication** for the terminal and SFTP.
- **Credential protection** using VS Code SecretStorage for saved passwords.
- **Cross-platform client** for macOS, Windows, and Linux (x64 and ARM64). At startup, the extension detects the local VS Code extension host's OS and architecture; `agent-rdp` loads the matching native runtime.

The embedded desktop uses [`agent-rdp`](https://github.com/thisnick/agent-rdp), an RDP engine designed for AI agents. This extension provides a human-operated VS Code desktop and does not add an AI chat or model integration. Docker and Apache Guacamole are not required.

## Screenshots

The **Cloud RDP Manager** view lists saved servers and provides actions to edit a profile, open its desktop or SSH terminal, and browse remote files.

![Cloud RDP Manager with a saved server](media/screenshots/server-list.png)

Add a server by entering a friendly name, host or IP address, and login username:

![Enter a friendly name for the server](media/screenshots/add-server-name.png)

![Enter the server host or IP address](media/screenshots/add-server-host.png)

![Enter the SSH and RDP username](media/screenshots/add-server-username.png)

When editing a profile, leave the password prompt blank to keep the current RDP password:

![Update the saved RDP password](media/screenshots/edit-rdp-password.png)

## Get started

1. Install **AI Remote Desktop: RDP, SSH & SFTP** from the VS Code Marketplace.
2. Select **Cloud RDP Manager** in the Activity Bar and choose **Add Cloud Server**.
3. Enter a display name, host/IP, and username. The Linux/RDP password is optional when adding a server if you plan to use an SSH key.
4. Open **Embedded RDP Desktop** to connect over port 3389. For SSH or SFTP over port 22, use the server context menu or expand the server in the view.

The remote server must allow connections from your device. Linux desktops need a configured RDP service such as xRDP. Only expose SSH and RDP to trusted source IPs.

## SSH and SFTP login

The first time you open the SSH terminal or use SFTP for a server, the extension selects an SSH authentication method:

- **Saved password:** If you entered a Linux/RDP password when creating the profile, choose **Use saved password** when prompted. The password is stored in VS Code SecretStorage.
- **SSH private key:** Choose **Choose SSH private key file** and select the private key on your computer, not its `.pub` public-key file. If no password was saved, the key-file picker opens directly. The extension remembers the key file's path for that server; it does not copy the key into the profile. Keep the key available at that path. If you move to another computer or move the key, remove and re-add the server profile to select the key again.

The extension does not currently prompt for a passphrase, so encrypted private keys that require one cannot be used. SSH key authentication is for SSH and SFTP only: **Embedded RDP Desktop requires the server's Linux/RDP password**. If no password was saved, the extension asks for it when you open the desktop.

## Develop and test

See the [setup and testing guide](./SETUP.md) for running the extension on macOS, Windows, and Linux.

See the [Marketplace publishing guide](./PUBLISHING.md) for packaging and submission.

If SFTP reports `EADDRINUSE`, refresh the server tree, close duplicate SSH terminals or tunnels, and retry. This is a local socket allocation error raised before SSH authentication; it does not mean an AWS VPN is required.

## Privacy and licensing

Saved passwords are stored in VS Code SecretStorage. Server details and the selected SSH key path are stored in the VS Code profile; the key itself stays in its original local file. RDP and SSH traffic goes directly between the extension host and the configured server; the project does not provide a hosted relay. This project is MIT-licensed. Bundled third-party components retain their own licenses and notices in `media/`.
