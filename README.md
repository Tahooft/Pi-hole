# Pi-hole with Docker Compose

This project runs Pi-hole in Docker Compose as a DNS resolver for a home or
small private network. Pi-hole's configuration and database are stored in the
local `etc-pihole/` directory and are intentionally excluded from Git.

## Requirements

- Docker Engine and the Docker Compose plugin (`docker compose`)
- A stable IPv4 address for the Docker host on your LAN
- Access to your router's DHCP/DNS settings if you want all network devices to
  use Pi-hole automatically

## Setup

1. Choose a stable address for the host. Create a DHCP reservation in your
   router or configure a static address outside the router's DHCP pool.
2. Copy the example environment file and edit it:

   ```sh
   cp .env.example .env
   chmod 600 .env
   ```

3. Set `PIHOLE_BIND_IP` to the host's LAN IPv4 address, choose a strong unique
   `PIHOLE_ADMIN_PASSWORD`, and set `TZ` to your timezone.
4. Validate and start Pi-hole:

   ```sh
docker compose config --quiet
   docker compose up -d
   docker compose ps
   docker compose logs -f pihole
   ```

5. Open `http://<PIHOLE_BIND_IP>/admin/` or
   `https://<PIHOLE_BIND_IP>/admin/` and sign in with the configured password.
   HTTPS uses a self-signed certificate by default, so browsers may show a
   certificate warning.

The password is supplied through `.env`; do not commit that file. Compose will
refuse to start when `PIHOLE_ADMIN_PASSWORD` is missing.

## Use Pi-hole for your devices

The container being healthy does not automatically make other devices use it.
Configure your router's **DHCP DNS server** to the host's `PIHOLE_BIND_IP`, then
renew device network leases or reconnect them. Alternatively, set the DNS
server manually on individual devices.

Do not set a public DNS server as a secondary/fallback if you require all DNS
queries to pass through Pi-hole; clients may use either configured server.
Some routers proxy DNS requests, in which case Pi-hole may show the router
instead of each individual device.

This Compose setup binds DNS and web ports to the configured LAN IP, rather
than every host interface. Do not expose ports 53, 80, or 443 to the public
internet.

## Ports

| Host port | Protocol | Purpose |
| --- | --- | --- |
| 53 | TCP and UDP | DNS |
| 80 | TCP | Web interface over HTTP |
| 443 | TCP | Web interface over HTTPS |

## Troubleshooting

- **No active clients:** the Pi-hole dashboard only counts devices that send
  DNS requests to Pi-hole. Set the router's DHCP DNS server to
  `PIHOLE_BIND_IP`, then renew clients' DHCP leases. A router that proxies DNS
  may appear as the client instead of each device.
- **Port 53 is already in use:** ensure `PIHOLE_BIND_IP` is the host's actual
  LAN address and check for another DNS service bound to that address.
- **Check service and DNS:** run `docker compose ps`,
  `docker compose logs -f pihole`, and `dig @<PIHOLE_BIND_IP> example.com`.

## DHCP

Pi-hole DHCP is not enabled in this bridge-network configuration. Simply
publishing `67/udp` is generally insufficient because DHCP uses local network
broadcasts. If you need Pi-hole to provide DHCP, first configure a supported
networking mode (commonly host networking or macvlan), reserve the host's
address, and disable the router's DHCP server to avoid competing DHCP servers.
Do not enable both DHCP servers on the same LAN.

## Maintenance

```sh
docker compose logs -f pihole
docker compose pull
docker compose up -d
docker compose down
```

`docker compose down` stops and removes the container and Compose network; it
does not remove the persisted `etc-pihole/` data. Back up that directory before
major upgrades or migrations. Avoid `docker compose down -v` if you intend to
keep data.

The Compose file uses the `latest` image tag. Pulling and recreating the
container may install a newer Pi-hole release; back up the data directory
before upgrading.

## Publishing checklist

- Keep `.env` and `etc-pihole/` private; they contain credentials and live
  configuration data.
- Review `.gitignore` and `git status` before committing.
- Choose and add a `LICENSE` before publishing if you want to grant reuse
  rights. No license is included in this project.
