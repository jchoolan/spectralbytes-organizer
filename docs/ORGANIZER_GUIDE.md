# Organizer Administration Guide

## 1. Purpose

This guide provides operational guidance for organizers running SpectralBytes: Operation Ghost Packet.

It covers preparation, participant management, challenge administration and event operations.

## 2. Before the Event

Organizers should:

- Confirm the deployment environment is healthy.
- Complete the CTFd administrator setup.
- Configure participant registration.
- Add the approved challenge descriptions.
- Configure flags, hints and scoring using private challenge documentation.
- Verify the intended six-stage progression.
- Prepare participant access instructions.
- Test the complete experience.

## 3. Participant Management

Organizers should:

- Provide participants with registration instructions.
- Verify that participant accounts work.
- Communicate event rules and permitted activities.
- Provide the approved SSH and HTTP connection details.
- Establish a process for handling access problems.

Do not distribute administrator credentials to participants.

## 4. Challenge Administration

The six stages cover:

1. Initial Investigation
2. Steganography
3. Cryptography
4. Network Forensics
5. Web Application Security
6. Linux Privilege Escalation

Organizers should configure challenge descriptions, hints, scoring and flags using the authorized private challenge materials.

Keep solution notes and flag values restricted to organizers.

## 5. During the Event

Monitor:

- CTFd availability.
- Challenge service health.
- CPU and memory usage.
- Network connectivity.
- Application logs.
- Participant access issues.

Maintain a record of significant service interruptions and configuration changes.

## 6. Troubleshooting

When a participant reports an issue:

1. Confirm the participant's account and challenge access.
2. Check the relevant service health.
3. Review service logs.
4. Verify network connectivity.
5. Check whether the issue affects one participant or the entire event.
6. Record the resolution.

Avoid changing challenge configurations while an event is active unless necessary.

## 7. After the Event

Organizers should:

- Review final scores and submissions.
- Back up relevant platform data.
- Review operational logs.
- Remove temporary access where appropriate.
- Reset challenge environments before another event.
- Rotate exposed credentials.
- Document lessons learned.

## 8. Security and Confidentiality

Challenge flags, credentials, solution scripts and private deployment assets must remain restricted to authorized organizers.

Do not publish participant information, administrative credentials or private event data.

---

*This guide is intended for authorized SpectralBytes organizers.*
