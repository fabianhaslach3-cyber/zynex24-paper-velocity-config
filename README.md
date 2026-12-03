# Zynex24 Paper Velocity configuration

Public, version-aware Paper configuration for the Zynex24 Minecraft network.

This repository contains no credentials, tokens, or forwarding secrets. The shared forwarding secret is injected at runtime through the protected `CFG_FORWARDING_SECRET` environment variable on each Paper backend. This matches the `itzg/minecraft-server` `CFG_` configuration substitution prefix.

## Supported versions

- Minecraft 1.21.10: enables Velocity modern forwarding and sets the proxy online mode to true.

The `PAPER_CONFIG_REPO` base URL is `https://raw.githubusercontent.com/fabianhaslach3-cyber/zynex24-paper-velocity-config/refs/heads/main`.
