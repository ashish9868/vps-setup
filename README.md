# Deploying a Node app with a dedicated user, systemd and GitHub Actions

Replace `AppName` with your app's name everywhere. Names are case-sensitive, so use the same spelling throughout.

Example values used here:

| Item | Value |
| --- | --- |
| App user | `appuser` |
| Service | `AppName-node-dev` |
| App folder | `/home/appuser/AppName_dev` |
| Env file | `/opt/envfiles/AppName_dev.env` |
| Branch | `develop` |

Run server commands as `ubuntu` (or any user with sudo).

## 1. Create the user

```bash
sudo useradd --system --create-home --shell /bin/bash appuser
sudo chmod 750 /home/appuser
```

Don't set a password. To switch to this user:

```bash
sudo -iu appuser
```

The shell must be a real one. With `nologin`, SSH and rsync deploys fail.

## 2. Create the SSH key (on your laptop)

```bash
ssh-keygen -t ed25519 -f AppName_deploy -N "" -C "github-deploy"
```

- `AppName_deploy` is the private key. It goes in the GitHub secret `SSH_KEY`.
- `AppName_deploy.pub` is the public key. It goes on the server.

Never commit the private key.

## 3. Add the public key to the server

```bash
sudo mkdir -p /home/appuser/.ssh
echo 'PASTE_PUBLIC_KEY_LINE' | sudo tee -a /home/appuser/.ssh/authorized_keys
sudo chown -R appuser:appuser /home/appuser/.ssh
sudo chmod 700 /home/appuser/.ssh
sudo chmod 600 /home/appuser/.ssh/authorized_keys
```

Test from your laptop. It should print `appuser` and an rsync path:

```bash
ssh -i AppName_deploy -o IdentitiesOnly=yes appuser@SERVER_HOST 'whoami; command -v rsync'
```

## 4. Install Node as appuser

```bash
sudo -iu appuser
```

Install nvm by following its README (https://github.com/nvm-sh/nvm), open a new shell, then:

```bash
nvm install 24
which node
```

Note the folder that `which node` prints. The service needs it in step 6.

## 5. Create the env file

```bash
sudo mkdir -p /opt/envfiles
sudo nano /opt/envfiles/AppName_dev.env
sudo chown root:root /opt/envfiles/AppName_dev.env
sudo chmod 600 /opt/envfiles/AppName_dev.env
```

- Set `NODE_ENV=production`, even on a dev server. Use something like `APP_ENV=dev` to tell environments apart.
- Don't add a `PATH=` line. It overrides the `PATH` in the service file.

systemd reads this file as root, so `appuser` doesn't need access to it.

## 6. Create the service

`/etc/systemd/system/AppName-node-dev.service`:

```ini
[Unit]
Description=AppName DEV Next.js Application
After=network.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/home/appuser/AppName_dev
EnvironmentFile=/opt/envfiles/AppName_dev.env
Environment=PATH=/home/appuser/.nvm/versions/node/v24.24.0/bin:/usr/bin:/bin
ExecStartPre=/usr/bin/env npm run build
ExecStart=/usr/bin/env npm start
TimeoutStartSec=600
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable AppName-node-dev
```

- Update the `PATH` line whenever the Node version changes.
- `npm run build` also runs the database migration in this project.
- The service starts on the first deploy, once the code is there.

## 7. Allow restarts without a password

One service:

```bash
echo 'appuser ALL=(root) NOPASSWD: /usr/bin/systemctl restart AppName-node-dev' | sudo tee /etc/sudoers.d/appuser
sudo chmod 440 /etc/sudoers.d/appuser
sudo visudo -c
```

Two services (repeat the full command for each one):

```bash
echo 'appuser ALL=(root) NOPASSWD: /usr/bin/systemctl restart AppName-node-dev, /usr/bin/systemctl restart OTHER_SERVICE' | sudo tee /etc/sudoers.d/appuser
sudo chmod 440 /etc/sudoers.d/appuser
sudo visudo -c
```

- If `visudo -c` reports an error, run `sudo rm /etc/sudoers.d/appuser` straight away.
- Don't use wildcards such as `restart AppName-*`. They can match other services too.
- List what the user may run with `sudo -l -U appuser`.

## 8. Add the GitHub secrets

| Secret | Value |
| --- | --- |
| `SSH_HOST` | Server IP or domain |
| `SSH_USER` | `appuser` |
| `SSH_KEY` | The whole private key, including the BEGIN and END lines |
| `DEPLOY_PATH_DEV` | `/home/appuser/AppName_dev` |

## 9. Add the workflow

`.github/workflows/dev-deploy.yml`:

```yaml
name: Dev Deploy

on:
  push:
    branches:
      - develop

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 24

      - name: Install dependencies
        run: npm ci

      - name: Copy files to server
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USER: ${{ secrets.SSH_USER }}
          SSH_KEY: ${{ secrets.SSH_KEY }}
          DEPLOY_PATH: ${{ secrets.DEPLOY_PATH_DEV }}
        run: |
          : "${DEPLOY_PATH:?DEPLOY_PATH is not set}"

          mkdir -p ~/.ssh
          printf '%s\n' "$SSH_KEY" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan -H "$SSH_HOST" >> ~/.ssh/known_hosts

          rsync -avz --delete \
            --exclude='.git' \
            --exclude='.env' \
            -e "ssh -i ~/.ssh/id_ed25519" \
            ./ "$SSH_USER@$SSH_HOST:$DEPLOY_PATH/"

      - name: Restart application
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USER: ${{ secrets.SSH_USER }}
        run: |
          ssh -i ~/.ssh/id_ed25519 \
            "$SSH_USER@$SSH_HOST" \
            "sudo systemctl restart AppName-node-dev"
```

- `--delete` removes anything on the server that isn't in the repo. Add an `--exclude` for uploads, SQLite files or logs kept in the app folder.
- `npm ci` needs `package-lock.json` to be committed.

## 10. Deploy and check

Push to `develop`, then on the server:

```bash
systemctl is-active AppName-node-dev
systemctl show AppName-node-dev -p NRestarts
sudo journalctl -u AppName-node-dev -n 50 --no-pager
```

You want `active`, and an `NRestarts` number that stays the same a minute later.

## Troubleshooting

| Error | Likely cause |
| --- | --- |
| `Permission denied (publickey)` | Public key missing from `authorized_keys`, or `.ssh` has the wrong owner |
| `protocol version mismatch -- is your shell clean?` | Shell is `nologin`, or a startup file prints text |
| `a password is required` | The sudoers rule doesn't match the command exactly |
| `env: 'node': Permission denied` | `PATH` points to another user's nvm folder; check the env file for `PATH=` |
| `control process exited with error code` | The build or migration failed; read the journal |
| Build fails after "Collecting page data" | Non-standard `NODE_ENV`, or a missing env variable |

See which `PATH` and user the service has:

```bash
systemctl show AppName-node-dev -p User -p Environment -p NeedDaemonReload
sudo grep -n '^PATH=' /opt/envfiles/AppName_dev.env
```

## For production

- Use a separate `deploy` user for SSH and run the app as a user with no SSH access. Otherwise a compromised app could add its own SSH key.
- Use a different SSH key from dev.
- Build and migrate during the deploy, and leave only `npm start` in the service, so a crash doesn't trigger a rebuild.
- Store the server's known host key as a secret instead of running `ssh-keyscan` on every deploy.
