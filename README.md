# Icecast radio on Debian

Ansible deploys Icecast2, a Liquidsoap source, Nginx, a Let's Encrypt certificate, and UFW on Debian 12 or newer with systemd. Liquidsoap plays files from a music folder, switches to a live DJ when connected, and supplies silence when there is no playable audio. The default listener URL is `https://YOUR-DOMAIN/radio.mp3`.

Upload music files to `/root/music` over SFTP; see "Upload music over SFTP" below.

## Before you start

- Install Ansible on your control machine. The target needs Python 3, SSH access, and a user allowed to become root with sudo. Use a dedicated server: this playbook manages the Icecast configuration and a matching Nginx site, and runs `apt update` and the equivalent of `apt upgrade -y` on the whole system on every run. Package upgrades can restart services; a reboot, if required, is not automatic.
- Point the domain's public A record, and AAAA record if you publish one, to the server. Allow inbound TCP 80 and 443 in any cloud/provider firewall. Let's Encrypt uses HTTP-01 over port 80. Make sure both ports are available to Nginx.
- Know the **actual server SSH port**, not just a local tunnel or proxy port. UFW is enabled with default incoming deny and explicit TCP allows for SSH, 80, and 443. Set `radio_ssh_port` if Ansible's `ansible_port` is different from the port the server listens on. Allow that SSH port in your provider firewall as well. Keep console access available when changing a remote firewall.
- The playbook stops if `ufw show added` includes rules other than exact `ufw allow PORT/tcp` entries for those three ports. Review existing rules before removing or migrating them; other services may depend on them. Existing custom UFW before/after rules, other firewall systems, and provider or container networking rules are not managed by this playbook.
- Icecast and the live DJ input listen on loopback only. The public proxy accepts listener GET/HEAD requests; Icecast admin is accessible through an SSH tunnel. Icecast 2.4 sees proxy connections as local, so its per-listener IP statistics will not reflect real clients.

## Configure and deploy

1. Copy the examples and edit them:

   ```sh
   cp inventory.ini.example inventory.ini
   cp group_vars/radio/vars.yml.example group_vars/radio/vars.yml
   chmod 600 group_vars/radio/vars.yml
   ```

   Set `ansible_user` to your SSH login in `inventory.ini`. In `group_vars/radio/vars.yml`, set the domain, email, station name, and `radio_upload_user` to an **existing account on the server**. If SSH listens on a non-default port, set `ansible_port` in inventory and ensure `radio_ssh_port` matches the actual server port.

2. Create four distinct passwords. Each must contain at least 16 characters, using only letters, digits, `_`, and `-`. For example, run `openssl rand -hex 24` four times. Enter them directly in `group_vars/radio/vars.yml`:

   ```yaml
   radio_source_password: "<source-password>"
   radio_admin_password: "<admin-password>"
   radio_relay_password: "<relay-password>"
   radio_dj_password: "<dj-password>"
   ```

   This file contains plaintext passwords and is excluded by `.gitignore`; keep it private. If you previously created an encrypted `group_vars/radio/vault.yml`, move it outside the `group_vars` directory so Ansible no longer tries to load it.

3. Check inputs, then deploy:

   ```sh
   ansible-playbook site.yml --tags validate --ask-become-pass
   ansible-playbook site.yml --ask-become-pass
   ```

   Omit `--ask-become-pass` if sudo doesn't require a password. A first deployment needs working public DNS and HTTP access for certificate issuance. Re-run the playbook to apply changes. The Certbot timer renews certificates; a deploy hook checks and reloads Nginx after successful renewal.

## SSH authentication

The playbook leaves SSH authentication settings alone by default. To manage them, set a YAML boolean in `group_vars/radio/vars.yml`:

```yaml
radio_ssh_password_auth: false
```

`false` disables both `PasswordAuthentication` and `KbdInteractiveAuthentication`; `true` enables both. Disabling keyboard-interactive authentication also disables any two-factor authentication that uses it. Before setting `false`, verify that your SSH key works in a **new connection** for the account you use for administration and SFTP, and ensure you have console access for recovery. Other OpenSSH restrictions, including `AuthenticationMethods`, still apply.

The playbook validates the complete OpenSSH configuration and checks the effective global settings before reloading `ssh`. If an earlier configuration takes precedence, it restores its previous managed file and stops. Account- or address-specific `Match` blocks can still override the global settings; review any such rules separately. Setting the variable back to `null` or removing it leaves the currently installed configuration in place—it does not undo a previous choice.

## Upload music over SFTP

Use FileZilla, Cyberduck, another SFTP client, or `sftp`. Connect to the server with your **existing SSH account**, its SSH port and credentials, and upload to `/root/music` (or your configured `radio_music_dir`). This is SFTP over SSH, not FTP.

The directory belongs to `radio_upload_user` and is shared with Liquidsoap via the `icecast-radio` group. New files inherit that group. Configure your SFTP client to leave files group-readable (for example, mode `0640` or `0644`) and subdirectories group-readable and searchable (for example, `0750` or `0755`). If a client explicitly sets uploaded files to `0600`, Liquidsoap cannot read them. Existing files and subdirectories are not recursively re-owned or repaired by the playbook.

When the music directory is under `/root`, the playbook sets `/root` itself to `root:icecast-radio 2751` so both the upload account and the Liquidsoap service user can reach it: group members get full traversal, while others get execute-only access with no directory listings, and the music files stay readable only by `radio_upload_user` and the `icecast-radio` group.

Liquidsoap rescans the directory about every 60 seconds and shuffles playable tracks. Upload completed files before moving them into the music directory to avoid playing partially transferred files. An empty or unreadable playlist produces silence; check the service logs if tracks do not start.

If the server was already deployed with the music directory at another path, the playbook only creates the new folder; move existing files over SFTP yourself. Liquidsoap picks them up on its next rescan.

## Broadcast live

From the DJ's computer, open an SSH tunnel and keep it running (adjust the SSH port, username, server and the two `8005` values as needed):

```sh
ssh -N -L 8005:127.0.0.1:8005 your-ssh-user@radio.example.com
```

If SSH uses a different port, add `-p YOUR_SSH_PORT`. In an Icecast-compatible broadcasting app such as Mixxx or BUTT, configure:

| Setting | Value |
| --- | --- |
| Server | `127.0.0.1` |
| Port | `8005` (the local tunnel port) |
| Mount | `/live` |
| Username | `source` |
| Password | `radio_dj_password` value |
| Connection | Icecast, plain HTTP through the SSH tunnel |

Use an audio format supported by your installed Liquidsoap, such as MP3. Live audio takes priority without waiting for the current track to finish. When the DJ disconnects, playback returns to the music folder or silence.

## Administration and checks

For the Icecast admin interface, open a separate tunnel and browse `http://127.0.0.1:18000/admin/`; log in as `admin` with `radio_admin_password`:

```sh
ssh -N -L 18000:127.0.0.1:8000 your-ssh-user@radio.example.com
```

Useful commands on the server:

```sh
sudo systemctl status icecast2 icecast-radio nginx certbot.timer ufw
sudo journalctl -u icecast-radio -f
sudo ufw status verbose
sudo ss -ltnp
sudo certbot renew --dry-run
```

Test the listener URL in a browser or media player. The stream is continuous, so tools downloading it must be stopped manually. Check that Icecast and the DJ input bind to `127.0.0.1`, and that HTTPS is reachable externally. The renewal dry run tests Let's Encrypt connectivity but does not run deploy hooks by default.

Additional defaults, including the music directory, ports, bitrate and mount points, are in `group_vars/all.yml`; override them in `group_vars/radio/vars.yml`. Changing the domain creates a new certificate; update DNS before re-running. Password changes restart the corresponding service and may briefly interrupt listeners.
