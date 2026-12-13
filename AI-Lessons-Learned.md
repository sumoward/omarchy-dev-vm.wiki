# AI & Agent Lessons Learned (Omarchy Dev VM)

This page records what we learned about working with AI and autonomous coding agents while building **Omarchy Dev VM** (`sumoward/omarchy-dev-vm`).

## How AI & Agents Interacted with VM Provisioning

- **Declarative config lists beat imperative one-liners:** Splitting packages (`config/packages.txt`), Omarchy plugins (`config/plugins.txt`), Ollama models (`config/ollama-models.txt`), and desktop defaults (`config/omarchy.env`) into plain text files lets agents add or audit tools without risking regressions in provisioning scripts.
- **VM graphics quirks must be documented explicitly:** Coding agents assume hardware OpenGL/Vulkan works out of the box. Under VirtualBox VMSVGA, Hyprland and Zed require `LIBGL_ALWAYS_SOFTWARE=1`, `vulkan-swrast`, and disabled `omarchy.idle` DPMS blanking — encoding those fixes as idempotent modules prevented repeated debugging loops.
- **Modular provisioning (`ONLY_MODULES`) accelerates iteration:** Allowing targeted runs like `ONLY_MODULES="06-plugins"` keeps the feedback loop fast when an agent modifies a single stage instead of re-running a full OS provision.

## Verification Boundaries

- **Host hypervisor vs. container parity:** Cloud and Linux agent VMs rarely have nested VirtualBox GUIs available, so pairing the VirtualBox path with a standalone Docker Compose Arch + Ollama dev stack (`docker-compose.yml`) lets agents verify the Python/Ollama workflow (`projects/local-llm-poc`) directly while keeping VM scripts linted and reviewable.
- **Network tuning matters for local LLMs in VMs:** VirtualBox NAT drops parallel model pulls unless `OLLAMA_MAX_TRANSFER_STREAMS=1` is set — a classic environment detail that only surfaces on real guest runs and belongs in checked-in config.

## Practical Takeaways

- **Make every provisioning step idempotent from day one:** Agents frequently re-run scripts after partial fixes; safe re-entry avoids corrupted configs and duplicate lines.
- **Keep a container mirror for the inner dev loop:** Separating OS/display provisioning from the application stack lets agents test code changes in seconds without booting a full desktop VM.
- **Version-control every workaround:** Display flags, NAT workarounds, and default-agent selections (`omarchy-default-agent --select agy`) should live in repo files, never in ad-hoc shell history.
