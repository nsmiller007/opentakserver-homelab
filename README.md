# OpenTAKServer Home Lab

A private [Tactical Assault Kit](https://tak.gov/) server I stood up in December 2026 for **NicTek**, a small IT practice. It runs [OpenTAKServer](https://docs.opentakserver.io/) 1.8.4 in its own KVM virtual machine, is reachable only over Tailscale, and supports ATAK-CIV clients through certificate enrollment.

This is a lab write-up, not an official guide and not a fork of OpenTAKServer. It is not a public service.

**Author:** Nick S. Miller

**Status:** Public lab write-up. Private operational details stay off this page.

---

## Overview

What is in place today:

- OpenTAKServer 1.8.4 in a KVM VM (Ubuntu Server 24.04, 2 vCPU, 4 GB RAM, 40 GB disk) on a Linux Mint host
- Access over Tailscale only — no public port forwards and no cloud relay
- Trusted peers invited by sharing *only* the TAK node, not the rest of the lab
- ATAK-CIV clients enrolled with certificates, using a reusable enrollment data package
- Nightly automated backups (database + files) to a Synology NAS, with checksums and 14-day retention
- A libvirt snapshot kept for quick rollback
- A small server-side tool that injects map markers by publishing Cursor on Target (CoT) events into OpenTAKServer's RabbitMQ
- A 5-page end-user setup guide for the first new operator

This write-up uses placeholder names only (`tak-vm`, `your-tailnet`, `tak-vm.your-tailnet.ts.net`). Real addresses, hostnames, usernames, passwords, coordinates, and enrollment packages stay off the public page.

---

## Architecture

```mermaid
flowchart TB
  subgraph clients [ATAK-CIV clients]
    PhoneA[Operator phone]
    PhoneB[Trusted peer phone]
  end

  subgraph overlay [Tailscale]
    Share["Shared node: tak-vm only"]
  end

  subgraph host [Linux Mint KVM host]
    VM["tak-vm<br/>Ubuntu 24.04<br/>OpenTAKServer 1.8.4"]
    Timer[systemd user timer]
  end

  Admin[Admin workstation]
  NAS["Synology NAS<br/>14-day DB + file backups"]

  PhoneA -->|"TLS 8089, enrollment 8446"| Share
  PhoneB -->|invited to this node only| Share
  Share --> VM
  Admin -->|"SSH on the virtualization network,<br/>not exposed to Tailscale"| VM
  Timer -->|"pg_dump + files tarball, checksums"| NAS
  VM --- Timer
```

The VM has its own Tailscale identity. The host and other lab machines are not advertised as subnet routes or exit nodes, and they are not shared with peers.

### Ports

Opened on the Tailscale interface only:

| Port | Role |
| --- | --- |
| 8089 | TAK SSL streaming (ATAK / iTAK / WinTAK) |
| 8446 | Certificate enrollment (HTTPS) |
| 443 / 80 | Web UI (80 redirects to 443) |
| 8443 | Marti API over mTLS |
| 8080 | Marti API over HTTP |

Intentionally **not** opened to Tailscale: SSH, RabbitMQ, MQTT, MediaMTX, and plain TCP CoT (8088). Administration uses SSH from the KVM host over the virtualization network. A host firewall on the VM denies everything else inbound.

---

## What was hard: the CA trust / enrollment fix

The first ATAK client could reach the server over Tailscale, the enrollment port answered, and the user account existed — and registration still failed. ATAK did not trust the server's self-signed CA, so certificate enrollment never got off the ground.

The usual QR-code enrollment path was also a non-starter. It expects a publicly trusted certificate and a real domain name. This lab is self-signed and Tailscale-only, so that flow does not apply.

The fix was a standard ATAK data package that the operator imports before (or as) they enroll:

```
MANIFEST/manifest.xml
certs/config.pref
certs/truststore-root.p12
```

`config.pref` points the client at the TLS stream, turns on certificate enrollment with a preconfigured trust store, and enables username/password authentication. A sanitized sketch of the important keys:

```xml
<preference version="1" name="cot_streams">
  <entry key="connectString0" class="class java.lang.String">tak-vm.your-tailnet.ts.net:8089:ssl</entry>
  <entry key="caLocation0" class="class java.lang.String">cert/truststore-root.p12</entry>
  <entry key="enrollForCertificateWithTrust0" class="class java.lang.Boolean">true</entry>
  <entry key="useAuth0" class="class java.lang.Boolean">true</entry>
</preference>
```

The truststore password is not included here. OpenTAKServer ships a well-known default for the CA truststore; treat that default as public knowledge and plan to rotate it.

In ATAK, the reliable path was: import the data package, add the server on port 8089 with SSL, enable authentication, enable "Enroll for Client Certificate," leave "Enroll with Preconfigured Trust" on, and do **not** use the default SSL/TLS certificates. Android only allows one VPN at a time, so Tailscale has to be the active VPN during enrollment and while streaming.

After that, registration succeeded and the client streamed on 8089 with a client certificate. The same package is what new operators get, along with the short setup guide, instead of a long settings walkthrough over the phone.

---

## Backups and restore

Nightly backups run on the KVM host, not inside the VM, from a systemd user timer (`Persistent=true`, scheduled for 03:00 local). Each successful run produces two artifacts:

- `ots-db.dump` — `pg_dump -Fc` of the application database
- `ots-files.tar.gz` — application data (CA material, config, uploads, and related files), with logs and media recordings excluded

The host script SSHs into the VM, builds those two files, then:

1. Confirms the tarball actually contains `config.yml` and the CA key material
2. Copies both files to the host
3. Compares SHA-256 checksums with the VM originals
4. Runs `pg_restore -l` against the dump so a truncated or corrupt file cannot pass as a backup
5. Copies the verified files to a Synology NAS share and checks that the sizes match
6. Prunes older copies (a few days on the host, 14 days on the NAS)

The tarball includes the CA private key and client/server keys, so local copies are mode `600`. Do not pass these archives around casually. The scheduled job does **not** copy the web-admin credential file off the VM.

The timer runs in a user session. Linger / auto-login was left off on purpose, so if the host is off or sitting at the login screen at 03:00, `Persistent=true` means the job runs at the next login instead. That is a trade-off, not an accident.

There is also a libvirt internal snapshot (disk plus RAM, taken while the VM was running) from a known-good point after the first client enrolled. It is there for a fast rollback, not as a substitute for the nightly dumps.

### Restore from a dated dump (keep the current VM)

High-level steps on the VM:

1. Stop the OpenTAKServer services (and related handlers / media).
2. Move the live data directory aside and unpack the files tarball in its place. Fix ownership and tighten permissions on the config file.
3. Drop and recreate the application database, then `pg_restore` the custom-format dump.
4. Start the services and confirm the streaming and enrollment ports are listening.

Clients that were already enrolled should keep working if that backup includes their certificates and the matching database rows. A dump from *before* a phone enrolled will require that phone to enroll again.

### Restore by reverting the snapshot

A `virsh snapshot-revert` of the named post-enrollment snapshot brings the VM back to that earlier running state. Use this for a short-term "undo," then treat the nightly dumps as the real recovery path.

---

## Marker script concept

Markers are just CoT events the server stores and fans out to connected clients. Rather than click them in on a phone, a small injector on the VM publishes them from localhost.

A wrapper on the KVM host SSHs into `tak-vm` and runs the injector. The Python side reads RabbitMQ settings from the server's config file and never prints them. It builds a CoT `<event>` for a map pin (default type `b-m-p-s-m`, 30-day stale time) and publishes a JSON body `{"cot": "<event .../>", "uid": "<server node id>"}` to the same exchanges the official marker API uses:

```python
# Sanitized sketch — credentials come from the server config, never from the script.
body = json.dumps({"cot": xml, "uid": node_id})
channel.basic_publish(exchange="cot_parser", routing_key="cot_parser", body=body, properties=props)
channel.basic_publish(exchange="firehose", routing_key="", body=body, properties=props)
channel.basic_publish(exchange="groups", routing_key="__ANON__.OUT", body=body, properties=props)
```

`cot_parser` persists the event and updates the web map. The `groups` exchange is what connected clients are bound to. Re-sending the same marker uid updates the existing pin instead of creating a duplicate. A delete path publishes a stale/delete event and can also remove the stored row.

Two approaches were tried and then skipped:

- **`POST /api/markers`** — works, but it wants a UUID4 uid and only a one-day stale time, which is too tight for reusable named pins.
- **Plain TCP CoT on 8088** — the port is listening and firewalled off Tailscale. A short-lived TCP client that includes a `<contact>` tag is treated as an end-user device, and its disconnect can clobber the marker uid. The script does not use 8088.

Nothing new was opened to Tailscale or the internet, and OpenTAKServer was not restarted for this. Operator-facing usage looks like:

```bash
tak-mark.sh --name "Example Pin" --lat LAT --lon LON --remarks "optional note"
tak-mark.sh --delete <marker-uid>
```

---

## Lessons learned

- The official Ubuntu installer can report a finish even when the Python venv is broken. On Ubuntu 24.04, creating the venv with `--system-site-packages` let the system `zope.interface` package shadow `zope.event`, so every Flask command failed. The first run left no config, no CA, and no database tables. The fix was to drop that flag and install into a clean venv, after a careful cleanup. Always confirm the CA, config, and database actually exist before calling the install done.
- For a self-signed TAK server, the client has to trust the CA *before* enrollment. A data package is more reliable than walking someone through the settings UI, and QR enrollment is not a fit for MagicDNS plus a self-signed cert.
- Share one node, not the host. Firewall the Tailscale interface down to the TAK ports so a shared node cannot expose SSH or the message bus.
- Backups that include a CA private key need tight permissions and a second copy off the VM. Validate dumps with checksums and `pg_restore -l`; a copy that "finished" can still be unusable.
- Do not use a transient TCP CoT connection to inject markers. Publish on the same path the server itself uses.
- Change documented default passwords after install (web admin, and plan to rotate the well-known CA/truststore default).
- A short written operator guide matters as much as the server. The system is only as usable as a new person's first hour with it.
- Android's single-VPN limit will surprise people who already run a commercial VPN. Tailscale has to win that slot while they are on the server.

---

## Future

- Meshtastic / LoRa relay nodes and the ATAK Meshtastic plugin, for off-grid messaging and position when a phone has no backhaul
- Richer map overlays (property or lease lines, tighter offline imagery)
- A separately hosted instance for municipal public works or fire / EMS, on agency hardware, not on this lab VM
- NicTek Outdoors ideas built on the same map: field-requested waypoints, hunting and fishing pins, and consistent branding

None of that is deployed yet. The lab stays a private, trusted-group system until those pieces exist on their own infrastructure.

---

## Disclaimer

Personal lab project. Not affiliated with the official TAK product or with OpenTAKServer beyond using the open-source server. Do not publish enrollment packages, CA material, credentials, real coordinates, or tailnet details.
