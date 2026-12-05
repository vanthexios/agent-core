> **Upstream Attribution:** Vanthex English Edition of [openJiuwen-ai/agent-core](https://github.com/openJiuwen-ai/agent-core), originally developed by its upstream authors and distributed under the **Apache-2.0** license. All original `LICENSE`, `NOTICE`, and copyright notices are preserved intact.

<p align="center">
  <a href="https://vanthex.io">
    <img src="./assets/vanthex-logo.png" alt="Vanthex Logo" width="220" />
  </a>
</p>

<h1 align="center">Agent Core — Vanthex English Edition</h1>

<p align="center">
  Core Python runtime for deterministic workflows, LLM components, tool invocation, and multi-agent execution.<br />
  <strong>Maintained English Distribution by <a href="https://vanthex.io">Vanthex Labs, Inc.</a></strong>
</p>

<p align="center">
  <a href="https://vanthex.io"><img src="https://img.shields.io/badge/Website-vanthex.io-111111?style=flat-square" alt="Website" /></a>
  <a href="https://vanthex.io/docs/"><img src="https://img.shields.io/badge/Docs-vanthex.io%2Fdocs-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/vanthexios"><img src="https://img.shields.io/badge/GitHub-vanthexios-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://x.com/vanthex"><img src="https://img.shields.io/badge/X-@vanthex-000000?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://www.linkedin.com/company/vanthex/"><img src="https://img.shields.io/badge/LinkedIn-Vanthex-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2563EB?style=flat-square" alt="License" /></a>
</p>

---

## Overview

Agent Core provides the foundational runtime primitives for composing LLM workflows and autonomous agents in Python, including graph components (`Start`, `End`, `LLMComponent`), configuration objects, and async execution engines.

## Key Capabilities

- **Workflow Engine**: Compose deterministic and agentic graphs using typed Python components.
- **Async Execution**: Built on Python `asyncio` for high-concurrency tool calls and streaming.
- **Modular Architecture**: Clean separation between LLM configs, prompts, tools, memory, and workflow runners.
- **Enterprise Security Defaults**: TLS certificate verification enabled by default for outbound model calls.

## Quick Start

### Clone Repository

```bash
git clone https://github.com/vanthexios/agent-core.git
cd agent-core
```

### Installation & Setup

```bash
pip install -e .

# Or install the published Python package
pip install -U openjiuwen
```

### Basic Usage

```python
import asyncio
from openjiuwen.core.workflow import Start, End, LLMComponent, LLMCompConfig
```

See [`examples/`](./examples/) for runnable async workflow and agent scripts.

## License

Distributed under the **Apache-2.0** license. See [`LICENSE`](./LICENSE) and `Open_Source_Software_Notice.txt` for full legal terms and preserved original copyright notices.

---

## Vanthex Official Links & Support

| Channel | Link |
| --- | --- |
| Website | [https://vanthex.io](https://vanthex.io) |
| Documentation | [https://vanthex.io/docs/](https://vanthex.io/docs/) |
| GitHub | [https://github.com/vanthexios](https://github.com/vanthexios) |
| X (Twitter) | [https://x.com/vanthex](https://x.com/vanthex) |
| LinkedIn | [https://www.linkedin.com/company/vanthex/](https://www.linkedin.com/company/vanthex/) |
| Community | [https://vanthex.io/community/](https://vanthex.io/community/) |
| System Status | [https://status.vanthex.io/](https://status.vanthex.io/) |
| Contact | [founder@vanthex.io](mailto:founder@vanthex.io) · [support@vanthex.io](mailto:support@vanthex.io) |
