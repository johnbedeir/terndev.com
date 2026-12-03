# TernDev

Single-page marketing site for [TernDev](https://terndev.com). The site is served as static files by Nginx and deployed to the TernDev cPanel account with GitHub Actions.

## Local development

Open `index.html` directly, or run the Docker Compose preview:

```bash
docker compose up --build -d
```

Then visit [http://localhost:8051](http://localhost:8051). Port `8050` is reserved by the local JohnyDev preview.

Stop the preview with:

```bash
docker compose down
```

## cPanel connection

The production site uses the Spaceship cPanel account for `terndev.com`:

| Setting | Value |
| --- | --- |
| SSH host | `server60.shared.spaceship.host` |
| SSH port | `21098` |
| SSH user | The cPanel account username (`apjzdjabzl`) |
| Public document root | `/home/<cpanel-user>/public_html` |

The public document root was set in cPanel under **Domains** for `terndev.com`. The repository is checked out in the directory stored in `REPO_ROOT`; that directory must be the same directory served by the domain (normally `public_html`).

To test the connection from a local machine, use the private key created for this account:

```bash
chmod 600 ~/.ssh/terndev_cpanel
ssh -i ~/.ssh/terndev_cpanel -p 21098 \
  apjzdjabzl@server60.shared.spaceship.host
```

If the key is passphrase-protected, SSH asks for the passphrase that was entered when the key was created. The cPanel account password is not the private-key passphrase.

## GitHub Actions deployment

The workflow in `.github/workflows/deploy.yml` runs on pushes to `main` (or manually from the Actions tab). It:

1. Loads the encrypted SSH private key into an agent.
2. Adds the cPanel host to the runner's known-hosts file.
3. Connects over SSH and runs `git pull --ff-only origin main` in `REPO_ROOT`.
4. Creates the next GitHub release tag unless the release is marked `none`.

Add these **repository secrets** in GitHub under **Settings → Secrets and variables → Actions**:

| Secret | Description |
| --- | --- |
| `CPANEL_SSH_KEY` | Complete contents of the private SSH key, including `BEGIN`/`END` lines |
| `CPANEL_SSH_PASSPHRASE` | Passphrase used when the private key was created; leave empty only for an unencrypted key |
| `CPANEL_SSH_HOST` | `server60.shared.spaceship.host` |
| `CPANEL_SSH_PORT` | `21098` |
| `CPANEL_SSH_USER` | cPanel username (`apjzdjabzl`) |
| `REPO_ROOT` | Absolute path to the checked-out site, for example `/home/apjzdjabzl/public_html` |

The cPanel server must already have the repository cloned at `REPO_ROOT`, with the deployment key registered in cPanel and GitHub configured as the repository remote. The deploy key needs read access to pull the repository; it does not need write access.

For safety, never commit private keys, passphrases, cPanel passwords, or tokens to this repository. Changes should be reviewed through a pull request and merged into `main` before deployment.
