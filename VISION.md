# Vision Document: bobsgameonlinejava (canonical) — Jules Autopilot appendix below

> Scope note (2026-12-21, file-only): the canonical project in this checkout is the bobsgame Java/LibGDX puzzle engine plus Scene2D `CustomGameEditor`. The Jules Task Queue material after this banner is preserved as a legacy appendix, not the active vision.

# Appendix — Vision Document: Jules Task Queue & Autopilot Orchestrator

## 1. Ultimate Goal
To build the most powerful, over-engineered, and scalable autonomous multi-agent operating system for the "Jules" coding assistant ecosystem. Jules Autopilot exists to solve the underlying bottleneck of AI development: strict rate limits and isolated execution loops.

## 2. Core Philosophy
The core philosophy revolves around three principles:
- **Set It and Forget It:** An engineer should be able to create an infinitely complex, 20-step epic issue on GitHub, label it "Jules", and walk away for 48 hours while the system orchestrates 5 different LLM models to autonomously research, plan, write, test, and deploy the feature.
- **Extreme Telemetry:** Every single token, API request, terminal output string, and AST modification must be deterministically logged, tracked, and attributed to a workspace budget to prevent cost overruns.
- **Agent Symphony:** Hard boundaries between the *Architecural Agent* (Claude, reasoning), the *Execution Agent* (Gemini, speed/large context), and the *Auditor Agent* (GPT-4o, AST verification).

## 3. Future Horizon (v1.0.0 and beyond)
We envision Jules evolving into a Kubernetes-native swarm capable of spinning up ephemeral Docker WebContainers per agent node. It will feature real-time visual workflow tracing (via native WebSockets) and proactive, background "Shadow Pilot" capabilities where agents silently fix regressions and zero-day vulnerabilities in the codebase before a human even files a ticket.
