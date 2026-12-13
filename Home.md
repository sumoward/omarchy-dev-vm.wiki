# Omarchy Dev VM — Wiki

Welcome to the documentation Wiki for **Omarchy Dev VM** (`sumoward/omarchy-dev-vm`), a reproducible, code-defined setup for a full **Omarchy 4.6 (Quattro)** developer VM (VirtualBox + Dockerized SSH provisioner + optional QEMU/KVM runner) alongside a standalone Docker Compose Arch + Ollama dev stack.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — declarative, idempotent local-first developer environments.

## Quick Navigation

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Idempotent provisioning, VirtualBox software-GL traps, and separating VM vs. Docker verification

## What Was Explored Here

- Automating VirtualBox VM creation (UEFI, TPM 2.0, VMSVGA, NAT SSH `127.0.0.1:2222 -> 22`) and headless SSH provisioning via a Dockerized provisioner (`provision/Dockerfile`)
- Solving VirtualBox + Hyprland display traps declaratively (`LIBGL_ALWAYS_SOFTWARE=1`, `vulkan-swrast`, disabling `omarchy.idle`, `1x` monitor scale in `~/.config/hypr/monitors.lua`)
- Managing packages (`config/packages.txt`), Omarchy plugins (`config/plugins.txt`), Ollama models (`config/ollama-models.txt`), and a local Python RAG starter (`projects/local-llm-poc`) in one version-controlled repo
