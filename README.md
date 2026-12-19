# Inception

A small web infrastructure with **Docker Compose**: each service runs in its own container, built from my own Dockerfiles (no ready-made images).

## Services

| Container | Role |
|---|---|
| **nginx** | the only entry point, on port 443, TLS 1.2 / 1.3 only |
| **wordpress** | WordPress with PHP-FPM, installed and configured automatically with WP-CLI |
| **mariadb** | the database |

- All three are built from `debian:bullseye`.
- WordPress files and the database are stored in volumes on the host (`/home/<login>/data`), so they survive restarts.
- Containers talk over a private Docker network; only nginx is exposed.
- Credentials come from an `.env` file, never from the images.

## Run

```bash
cp srcs/.example.env srcs/.env    # then fill in the values
make                              # builds the images and starts everything
```

Then open `https://ael-malt.42.fr` (add it to `/etc/hosts`, pointing to `127.0.0.1`).

`make clean` stops everything. Note: `make fclean` also runs `docker system prune -af`, which removes **all** Docker images and volumes on the machine.

---

Part of my [42 Paris](https://42.fr) projects. More about me and my work: **[ael-malt.ovh](https://ael-malt.ovh)**
