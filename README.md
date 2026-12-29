# SpectralBytes - Operation Ghost Packet

![SpectralBytes](https://img.shields.io/badge/Project-SpectralBytes-blueviolet)
![Stages](https://img.shields.io/badge/Stages-6-blue)
![Platform](https://img.shields.io/badge/Platform-CTFd-orange)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Docker-2496ED)
![License](https://img.shields.io/badge/License-MIT-green)

**SpectralBytes - Operation Ghost Packet** is a cybersecurity Capture The Flag (CTF) project designed to give participants practical experience across several areas of cybersecurity.

The project contains six challenge stages covering investigation, steganography, cryptography, network forensics, web application security and Linux privilege escalation.

This repository is the public project and organizer-documentation release. Challenge implementation, flags, credentials, solutions and sensitive deployment materials are maintained separately and are not included here.

---

## Project Overview

SpectralBytes provides a hands-on cybersecurity learning experience. Participants investigate evidence, analyze artifacts and solve security-related challenges across a progressive sequence of stages.

### Challenge Stages

| Stage | Challenge Area | Focus |
|---|---|---|
| S01 | Initial Investigation | Investigation and information discovery |
| S02 | Steganography | Hidden information and file analysis |
| S03 | Cryptography | Cryptographic concepts and problem-solving |
| S04 | Network Forensics | Network traffic investigation |
| S05 | Web Application Security | Web security and access-control analysis |
| S06 | Linux Privilege Escalation | Linux permissions and privilege boundaries |

## Technology Stack

The project uses technologies including:

- **Docker and Docker Compose:** Containerized challenge environments and orchestration.
- **CTFd:** CTF platform and participant management.
- **PostgreSQL:** Database storage.
- **Redis:** Supporting application service.
- **Linux / Ubuntu:** Challenge environments.
- **Python and Flask:** Web application components.
- **OpenSSH:** Remote shell access for applicable challenges.
- **TShark / Wireshark:** Network traffic analysis.

---

## Architecture

The following diagram reflects the inspected local Docker Compose configuration. It is a view of the local development and testing topology, **not a production or participant-access network design**.

```mermaid
flowchart TB
    subgraph HOST["Docker Host - Local Development and Testing"]
        direction TB

        subgraph CONTROL["control - bridge network"]
            direction LR
            CTFD["ctfd"]
            DB[("db - PostgreSQL")]
            CACHE[("cache - Redis")]
            CTFD --> DB
            CTFD --> CACHE
        end

        subgraph N01["challenge_s01 - bridge network"]
            S01["s01 - Initial Investigation"]
        end

        subgraph N02["challenge_s02 - bridge network"]
            S02["s02 - Steganography"]
        end

        subgraph N03["challenge_s03 - bridge network"]
            S03["s03 - Cryptography"]
        end

        subgraph N04["challenge_s04 - bridge network"]
            S04["s04 - Network Forensics"]
        end

        subgraph N05["challenge_s05 - bridge network"]
            S05["s05 - Web Application Security"]
        end

        subgraph N06["challenge_s06 - internal bridge network"]
            S06["s06 - Linux Privilege Escalation"]
        end

        subgraph INGRESS["s06_ingress - bridge network"]
            S06INGRESS["s06-proxy network attachment"]
        end

        S06PROXY["s06-proxy"]
        S06PROXY -.->|shares challenge_s06 network| S06
        S06PROXY -.->|shares s06_ingress network| S06INGRESS

        LOOPBACK["Published host ports bind to 127.0.0.1 only"]
        LOOPBACK -.-> CTFD
        LOOPBACK -.-> S01
        LOOPBACK -.-> S02
        LOOPBACK -.-> S03
        LOOPBACK -.-> S04
        LOOPBACK -.-> S05
        LOOPBACK -.-> S06PROXY

        NOTE["Local development configuration only.<br/>Not a production participant-access design."]
        LOOPBACK --- NOTE
    end
```

The editable Mermaid source is available in [`diagrams/architecture.mmd`](diagrams/architecture.mmd). See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the written topology description.

### Verified Local Topology

- CTFd, PostgreSQL and Redis share the `control` bridge network.
- S01 through S05 each use a separate bridge network.
- S06 uses the `challenge_s06` internal bridge network.
- The S06 proxy is attached to both `challenge_s06` and `s06_ingress`.
- The inspected Compose configuration publishes service ports on `127.0.0.1` only.

The local configuration does not provide direct remote participant access. A separately designed and secured access layer is required before hosting an event for remote participants. Do not treat the diagram as a production network specification.

---

## Documentation

| Document | Description |
|---|---|
| [Project Overview](docs/PROJECT_OVERVIEW.md) | Project purpose, objectives and challenge structure |
| [Architecture](docs/ARCHITECTURE.md) | Inspected local Docker topology and its limitations |
| [Deployment Guide](docs/DEPLOYMENT.md) | Organizer deployment planning and preparation |
| [Organizer Guide](docs/ORGANIZER_GUIDE.md) | Event administration and organizer responsibilities |
| [Contributing](CONTRIBUTING.md) | Contribution guidelines |
| [Security](SECURITY.md) | Security reporting and repository safety guidelines |

---

## Screenshots and Media

Supporting visual materials may be placed in these directories:

- [`screenshots/`](screenshots/) - Approved and sanitized project screenshots.
- [`diagrams/`](diagrams/) - Architecture and other project diagrams.
- [`media/`](media/) - Approved project media and promotional materials.

Only publish screenshots and media after checking that they contain no flags, credentials, participant information, private infrastructure details or other confidential material.

---

## Organizer Information

This repository contains public project information and organizer-facing documentation. It is **not a standalone deployment package**.

The complete challenge source code, deployment assets, flags, credentials and solution materials are maintained separately in a private repository. Access to those materials is restricted to authorized project organizers and collaborators.

Universities, cybersecurity clubs and organizations interested in hosting a SpectralBytes event can contact the project team through GitHub to discuss organizer access and deployment arrangements.

---

## Security Notice

SpectralBytes is an intentionally vulnerable educational environment. It must only be deployed and used in authorized, appropriately isolated infrastructure.

- Do not expose internal challenge services directly to untrusted public networks without appropriate security controls.
- Do not reuse challenge credentials in real systems.
- Keep deployment secrets, flags and challenge solutions private.
- Restrict administrative access to authorized organizers.
- Review network exposure and security configuration before hosting an event.

**Challenge solutions, flags and sensitive deployment materials are intentionally excluded from this public repository.**

---

## Team

Developed by the SpectralBytes project team:

- Choolan Jananjana
- Wenuja Vithana
- Dulaksha Kaveendra
- Keshara Senevirathna

---

## License

This public repository is licensed under the [MIT License](LICENSE).
