# Security

This document is for the operator of a mypaas server: what mypaas protects,
the risk that remains, and what to do on top. The threat model and the design
behind it are in [design.md](design.md).

## Reporting a vulnerability

Please report security problems privately, through GitHub's private
vulnerability reporting (the repository's **Security** tab, then **Report a
vulnerability**), not in a public issue. Include the version, what an attacker
needs (no key, a deploy key, code in a container) and how to reproduce it.

## Reviews

mypaas has been reviewed as a server exposed to the internet, on 2026-11-07
(0.1.0) and 2026-11-29 (0.3.0). The review covered unauthenticated access,
holders of scoped keys, compromised containers and hostile servers seen from
the client. Every finding was fixed before release and has a regression test,
and the decisions that came out of it are in the
[decisions log](design.md#decisions-log).

## What mypaas protects

- **The API needs a key.** Requests are signed and bound to the server, and
  are refused before any data is read when the signature or ticket is wrong.
  Repeated failures lock an address out.
- **Keys are scoped.** A deploy key acts only on the services its scope
  names, and cannot route another service's URL or the admin domain.
- **Containers are isolated.** Each service has its own network, no
  capabilities and resource limits. Host paths and extra capabilities need an
  admin key and the server's allowlist.
- **Containers and builds stay off the host.** They cannot reach the cloud
  metadata service, and Docker's own downloads during a build cannot reach
  the server's own ports.
- **Traefik is contained.** It runs with minimal rights from a digest-pinned
  image, and sees Docker only through a read-only filter that hides secrets.
- **Trust changes on the server only.** Keys and allowlists are edited on the
  server, never through the API.

## Remaining risk

These are known and accepted, or need work beyond configuration:

- **The daemon is root-equivalent.** It controls Docker, so a flaw in it would
  hand over the server. Rootless Docker or Podman is the long-term answer.
- **A deploy key runs code on the server.** Builds and containers run
  arbitrary code with outbound network access, including to other machines on
  the server's private network. They see the secrets of the services they
  deploy. Treat a deploy key like any production CI credential.
- **Distributed attacks on the API.** Per-address limits do not stop a large
  number of addresses from making the API slow. Services keep running. Use
  `router.api_allow` where possible.
- **Secrets are environment variables.** Root on the server, and anything in
  the container, can read them.
- **Shared networks are open.** Any service can join one by naming it, so
  services on a shared network must authenticate their clients.
- **Base images are trusted.** `FROM` images come from their registries as
  they are.

## LAN mode

LAN mode (see [design.md](design.md#lan-mode)) is off by default and is meant
for a home or office network, not for a server on the internet. A LAN is not a
trusted network: anyone on the Wi-Fi can watch it. With LAN mode on:

- `.local` services are served over plain HTTP. Do not put secrets in them.
- With `plain_admin`, the admin API is also served over plain HTTP. Requests
  still cannot be forged, but devices on the network can read what is sent,
  including secret values, logs and bundles.
- Follow checklist items 11 to 13 below.

## Operator checklist

mypaas configures Docker containers and Traefik. The host itself is yours to
harden:

1. **Firewall the host.** Allow inbound 80 and 443 to everyone, SSH only from
   where you administer, and nothing else. Containers reach the host through
   their bridge gateway, so also drop traffic from Docker networks to host
   ports other than 80 and 443, for example with nftables:

   ```
   table inet filter {
     chain input {
       type filter hook input priority 0; policy drop;
       ct state established,related accept
       iif lo accept
       tcp dport { 80, 443 } ct state new add @conn_per_ip { ip saddr ct count over 256 } drop
       tcp dport { 80, 443 } accept
       ip saddr 203.0.113.0/24 tcp dport 22 accept   # your admin network
       icmp type echo-request limit rate 5/second accept
       icmpv6 type { nd-neighbor-solicit, nd-neighbor-advert, nd-router-advert, echo-request } accept
     }
     set conn_per_ip { type ipv4_addr; flags dynamic; }
   }
   ```

   The `ct count` line caps open connections per IPv4 address on 80 and 443,
   which Traefik itself cannot do. Test rules from a second session before you
   rely on them, and keep Docker's own chains: Docker manages the `FORWARD`
   path for containers, and published ports are not used by mypaas.
2. **Check that `mypaas-firewall` is active** (`systemctl is-active
   mypaas-firewall`). After an upgrade, run `mypaas server init` again (it is
   safe to rerun) so the newest rules are installed. If Docker uses its
   nftables backend, which has no `DOCKER-USER` chain, the unit cannot start:
   block `169.254.0.0/16` for containers yourself.
3. **Use dedicated keys.** Make a key per person and per pipeline with
   `mypaas key init` or `mypaas key gen`, not the `~/.ssh/id_ed25519` you also
   publish elsewhere, so key ids stay unknown. Give CI `deploy:<glob>`, never
   `admin`, and set `--expires`.
4. **Restrict the API** with `router.api_allow` if deploys come from known
   networks, then run `mypaas server restart router`.
5. **Keep the clock right** (systemd-timesyncd or chrony): signatures are
   valid for 30 seconds.
6. **Update the host**: unattended security upgrades for the kernel, Docker
   and OpenSSH, and new mypaas releases for Traefik.
7. **Harden SSH**: keys only, no root login, or no public SSH at all.
8. **Watch the logs**: `journalctl -u mypaasd` shows denied requests with
   their addresses, and `journalctl -u mypaas-socket-proxy` shows any blocked
   Docker call.
9. **Behind a CDN or another proxy**, set Traefik's
   `forwardedHeaders.trustedIPs` to that proxy, and give the rate and in-flight
   limits a `sourceCriterion` for its client header. Otherwise every request
   seems to come from the proxy, and one client's failures lock out everyone.
10. **Back up `~/_mypaas`**, encrypted: it holds the keys' scopes, the secrets
    and the volumes.
11. **LAN mode: never forward port 80 to a `plain_admin` server.** Do not
    publish port 80 through the router, and make the firewall rule in item 1
    accept 80 only from the LAN, if the server runs `plain_admin`. A server with
    public `http://` services on port 80 needs a `router.api_allow` for the
    admin name, because Traefik routes by name.
12. **LAN mode: set `router.api_allow`** to your LAN's networks, for example
    `["192.168.1.0/24", "fd12:3456:789a::/64"]` (the IPv4 range and, if the LAN
    has one, its unique local IPv6 prefix, since names get AAAA records for
    it), then run `mypaas server restart router`. Traefik then
    answers everyone else with 403. Without it, `server init` and the daemon
    warn.
13. **LAN mode: use `--plain-secrets` knowingly.** It sends a secret value over
    the LAN in clear text. Use it only on a network you trust, and change the
    secret afterwards if it went over a network you do not.
