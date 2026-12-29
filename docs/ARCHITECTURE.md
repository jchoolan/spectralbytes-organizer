# SpectralBytes - System Architecture

## 1. Purpose and Scope

SpectralBytes: Operation Ghost Packet uses Docker containers and separate Docker networks for its challenge environments.

This document describes the Docker Compose topology inspected in the current local development and testing configuration. It does not describe a completed public-facing production deployment. The published service ports in the inspected configuration bind to the Docker host's loopback address (`127.0.0.1`), so they are not direct remote participant endpoints.

## 2. Main Components

### CTF Platform and Supporting Services

CTFd provides the CTF platform functionality, including participant registration, challenge descriptions, flag submissions, scoring and administration.

The supporting services are:

- **PostgreSQL** (`db`) for database storage.
- **Redis** (`cache`) for supporting application services.
- **Docker Compose** for container orchestration.

The `ctfd`, `db` and `cache` services share the Docker bridge network named `control`.

## 3. Challenge Environments

| Stage | Challenge Domain | Access Service | Docker Network |
|---|---|---|---|
| S01 | Initial Investigation | SSH | `challenge_s01` |
| S02 | Steganography | SSH | `challenge_s02` |
| S03 | Cryptography | SSH | `challenge_s03` |
| S04 | Network Forensics | SSH | `challenge_s04` |
| S05 | Web Application Security | HTTP | `challenge_s05` |
| S06 | Linux Privilege Escalation | SSH via proxy | `challenge_s06` and `s06_ingress` for the proxy |

S01 through S05 each use a separate Docker bridge network. S06 uses the `challenge_s06` network. The `s06-proxy` service is attached to both `challenge_s06` and `s06_ingress`.

## 4. Docker Network Configuration

The inspected Compose configuration defines the following networks:

| Network | Driver | Internal Network Setting | Connected Services |
|---|---|---|---|
| `control` | bridge | Not enabled | `ctfd`, `db`, `cache` |
| `challenge_s01` | bridge | Not enabled | `s01` |
| `challenge_s02` | bridge | Not enabled | `s02` |
| `challenge_s03` | bridge | Not enabled | `s03` |
| `challenge_s04` | bridge | Not enabled | `s04` |
| `challenge_s05` | bridge | Not enabled | `s05` |
| `challenge_s06` | bridge | Enabled | `s06`, `s06-proxy` |
| `s06_ingress` | bridge | Not enabled | `s06-proxy` |

The separate networks provide network-level separation based on service membership. They should not be treated as a substitute for host firewall rules, service-level controls or a complete security assessment. In particular, the `internal` setting is enabled for `challenge_s06`; it is not enabled for the other listed networks.

## 5. Local Development Port Bindings

In the inspected Compose configuration, the published ports bind to `127.0.0.1`:

| Service | Host Binding | Container Port |
|---|---|---|
| CTFd | `127.0.0.1:8090` | `8000` |
| S01 | `127.0.0.1:2231` | `22` |
| S02 | `127.0.0.1:2232` | `22` |
| S03 | `127.0.0.1:2233` | `22` |
| S04 | `127.0.0.1:2234` | `22` |
| S05 | `127.0.0.1:8055` | `5000` |
| S06 proxy | `127.0.0.1:2236` | `2236` |

These are local development bindings, not participant connection addresses for a remote event. The current inspected configuration does not establish a public-facing access layer.

## 6. Production and Event Deployment Considerations

Before hosting an event for remote participants, organizers must separately design, configure and test a suitable participant-access layer. That work should account for:

- Which services participants are intended to reach.
- SSH and HTTP access requirements.
- Host firewall and network controls.
- Administrative access restrictions.
- Protection of database and internal management services.
- Monitoring, logging and incident response.

Do not change published host bindings to expose services publicly without first completing a security and deployment review. Production topology and participant connection details should be documented only after the hosting design has been finalized and verified.

## 7. Security Considerations

SpectralBytes intentionally includes vulnerable applications and systems for educational purposes. Organizers should:

- Deploy the environment only on authorized infrastructure.
- Review published ports, host bindings and network membership.
- Keep database and administrative services restricted.
- Protect deployment credentials and secrets.
- Avoid unnecessary connectivity between challenge environments.
- Monitor services during events.
- Maintain appropriate backups and recovery procedures.
- Reset challenge environments before reuse when necessary.

## 8. Documentation Limitations

This document describes the inspected local Docker Compose topology. It is not a complete production network specification or a standalone deployment guide. The public repository intentionally excludes challenge flags, solutions, credentials and private deployment materials.
