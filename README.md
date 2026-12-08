# ServerPulse agent releases

Release artifacts for the ServerPulse monitoring agent. The Go source lives in a
private repository; everything a server needs to install the agent is published
here, so the bytes can still be downloaded and checked without an account.

## Install

    curl -fsSL https://github.com/rifkirifatul/serverpulse-agent-dist/releases/latest/download/install.sh \
      | sudo bash -s -- --download https://github.com/rifkirifatul/serverpulse-agent-dist/releases/latest/download

The installer keeps `AGENT_API_KEY`, port, bind address and mode from
`/etc/serverpulse/agent.env` on upgrade. Uninstall with
`sudo ./install.sh --uninstall`; the environment file is kept so the API key can
be recovered.

## Assets

| File | Contents |
| --- | --- |
| `install.sh` | Installer / uninstaller for Ubuntu and Debian with systemd |
| `serverpulse-agent-linux-amd64` | Static binary for x86_64 |
| `serverpulse-agent-linux-arm64` | Static binary for arm64 |
| `*.sha256` | SHA-256 of each binary, verified by the installer |

Tags mirror the `agent-v*` tags of the source repository, so
`releases/latest/download` always points at the newest build the iOS app knows
how to install.