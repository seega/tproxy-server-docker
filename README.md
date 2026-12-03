# tproxy-server-docker

Unofficial Docker Compose setup for Telegram WEB proxy. Caddy handles HTTPS,
tproxy-server routes website requests to Nginx, and MTProxy connects proxy
sessions to Telegram. Use a WEB-proxy-compatible Telegram client. The setup was
tested with the App Store version of Telegram for iOS on 2 November 2026.

## Quick start

- Use an x86_64 Linux VPS with Bash, Docker Engine, Compose v2, Git, and
  coreutils. Run setup as the user who will manage the deployment and has Docker
  access.
- Point a lowercase ASCII hostname's `A` record directly at the VPS's public
  IPv4 address. Leave `AAAA` unset unless you have verified public IPv6.
- Open TCP ports 80 and 443 and keep the internal ports private. The VPS needs
  outbound access to Telegram and to the HTTPS endpoints used during setup.

Run setup once with your hostname and public IPv4.

```bash
git clone https://github.com/seega/tproxy-server-docker.git
cd tproxy-server-docker
bash setup.sh proxy.example.com 203.0.113.10
```

Caddy obtains and renews the TLS certificate automatically. Keep the generated
secret and proxy link private. You can also enter the hostname and secret
manually in your Telegram client.

If Docker permissions block the final step after setup creates `.env` and
`private/`, resume with `sudo docker compose up -d --build`.

## Verify

```bash
docker compose ps
curl -fsSI https://proxy.example.com/
docker compose exec -T tproxy wget -qO- http://127.0.0.1:8081/readyz
```

The relay should be healthy and return `ready`. Send a Telegram message through
the proxy to verify the connection end to end.

For errors, run `docker compose logs --tail=100`. If MTProxy repeatedly logs
`Disconnected from RPC Middle-End`, check `PUBLIC_IPV4` in `.env` and Docker NAT.
If MTProxy reports `cannot raise open file limit to 65552`, check that Docker
applied the Compose `nofile` limit of `1048576`.

## Update

From your existing clone, review local changes before pulling. Use `sudo` for
the Docker commands if needed.

```bash
git status --short
git pull --ff-only
docker compose build --pull
# Optional Caddy and Nginx image refresh
# docker compose pull caddy nginx
docker compose up -d --no-build
```

Resolve any pull error before rebuilding. To confirm the update, repeat the
[verification checks](#verify). Rebuilds use the `upstream/` checkout from setup.

Back up `.env`, `private/` (including `token.key`), and the `caddy-data` and
`mtproxy-data` volumes securely and keep them in place during updates. Avoid
rerunning setup, `git clean -fdx`, and `docker compose down -v`. Never commit
`.env`, `private/`, `upstream/`, or live volume exports.

## Operations

- Edit `site/` to change the public website. Keep untrusted JavaScript and
  service workers off the shared proxy origin.
- Run `docker compose down` to stop the stack and keep its volumes.
- MTProxy checks for routing updates daily and restarts its worker when the
  configuration changes.

## Sources and license

- [telegramdesktop/tproxy-server at `c8adb8b`](https://github.com/telegramdesktop/tproxy-server/commit/c8adb8b7c6b7fc46c12ae3acb68be9070c26a8e8)
- [TelegramMessenger/MTProxy at `96cfd2f`](https://github.com/TelegramMessenger/MTProxy/commit/96cfd2faeeb6f0c98a79b5d2c5f1dc94fdff3806)
- [Upstream deployment guide](https://github.com/telegramdesktop/tproxy-server/blob/master/README.md) and [public website requirements](https://github.com/telegramdesktop/tproxy-server/blob/master/PUBLIC_SITE.md)

The packaging uses the [MIT License](LICENSE). Upstream sources retain their
own licenses.
