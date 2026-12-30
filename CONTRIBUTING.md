# Contributing

Contributions that make this playbook more practical and reproducible are welcome!

## High-Value Contributions
- **Reproducible Benchmarks:** Scripts comparing TTFT, TPOT, goodput, or perf/\$ across GPUs, Arm Neoverse CPUs, x86 CPUs, or NPUs.
- **Harness & Eval Patterns:** Minimal, self-contained examples of MCP servers, context compaction, or deterministic verification loops.
- **Paper & Postmortem Additions:** Primary research papers or engineering postmortems with concrete takeaways.

## Submitting Changes
1. Fork the repository and create a feature branch (`git checkout -b feat/your-topic`).
2. Keep examples self-contained and avoid committing large model weights or `.env` secrets.
3. Open a Pull Request describing what you tested and on which hardware/runtime.
