<h1 align="center">Hi, I'm Anto</h1>

<p align="center">
  <strong>I build AI systems and infrastructure for AI agents.</strong><br>
  AI Engineer at <a href="https://inferhouse.com">Inferhouse</a> · Founding Engineer at <a href="https://svayattaforge.com">Svayatta Forge</a> · Chennai, India
</p>

<p align="center">
  <a href="https://0xanto.xyz"><img src="https://img.shields.io/badge/web-0xanto.xyz-111111?style=flat-square" alt="Website"></a>
  <a href="https://www.linkedin.com/in/0xanto"><img src="https://img.shields.io/badge/linkedin-0xanto-0A66C2?style=flat-square" alt="LinkedIn"></a>
  <a href="https://x.com/0xAnto"><img src="https://img.shields.io/badge/x-@0xAnto-111111?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <a href="https://0xanto.xyz/resume.pdf"><img src="https://img.shields.io/badge/resume-pdf-555555?style=flat-square" alt="Resume"></a>
</p>

I'm an AI engineer at [Inferhouse](https://inferhouse.com), where I work forward-deployed with banks, fintechs and insurers: I scope the work with clients, then build and deploy AI into their systems. Part-time, I build tools that verify AI agents at [Svayatta Forge](https://svayattaforge.com). Before this, I spent four years at Kana Labs, now Xyra Labs, most recently as Head of Engineering: an on-chain perps exchange with over $2B in volume, a paymaster with over 370M sponsored transactions, and a cross-chain swap aggregator with over $1B in volume.

### Right now

- **Inferhouse:** RAG over documents with source citations, AI agents with approval steps and audit trails, on-prem LLMs and fine-tuned open models
- **Agent Custody:** a policy check before each tool call of an AI agent, and a signed receipt after it
- **Tells:** detecting AI agents on live calls from voice and turn-taking evidence (early MVP)
- Working agent-native: Claude Code and Codex in parallel tracks, with AI code review on pull requests

---

### AI work

| Project | What it is | Stack |
| --- | --- | --- |
| [**Agent Custody**](https://github.com/svayatta/agent-custody) | Proof of what an AI agent did. A gateway checks each tool call against a Cedar policy, and each checked action gets a signed receipt that anyone can verify offline. On npm and PyPI. [Site →](https://agent-custody.dev) | TypeScript · Python · MCP |
| [**Tells**](https://tells.svayattaforge.com) | Estimates, during a live call, whether a party is an AI agent. Early MVP. | Python · PyTorch · WavLM |
| [**eg2-tamil**](https://github.com/0xAnto/eg2-tamil) | Research experiment: Tamil speech recognition on the EmbeddingGemma 2 audio encoder, trained on one GPU. 31.6% WER on FLEURS Tamil (lower is better; Whisper large-v3: 48.6%, approximate). | Python · PyTorch |
| [**CRUX**](https://github.com/0xAnto/crux) | Research: can a 17M-parameter model follow rules it has never seen? A published negative result. | Python · PyTorch |
| [**OpenVox**](https://github.com/0xAnto/openvox) | Private, on-device voice dictation for macOS. [Download →](https://github.com/0xAnto/openvox/releases/latest) | Swift · MLX · ONNX |

### On-chain systems

| Project | What it is | Stack |
| --- | --- | --- |
| [**xyra.trade**](https://xyra.trade) | Fully on-chain order-book perps exchange on Aptos, with over $2B in lifetime volume. Led the build, from the Move protocol to the [`@xyra-trade/perps`](https://www.npmjs.com/package/@xyra-trade/perps) SDK. | Move · TypeScript |
| **Vistapex** | Perps exchange with a Rust off-chain order book and matching engine, and zero-knowledge validity proofs of settlement batches, verified on Avalanche. Architect and lead until Nov 2026. | Rust |
| [**move-integers**](https://github.com/0xAnto/move-integers) | Signed integer types (i8 to i256) for Move. The base of [AIP-130](https://github.com/aptos-foundation/AIPs/blob/main/aips/aip-130-signed-integers-in-move.md), which Aptos accepted. | Move |
| [**Kana Paymaster**](https://medium.com/xyra-labs/kana-paymaster-on-aptos-e414a37111d6) | Gas sponsorship for Aptos dApps via fee-payer transactions. Over 370M sponsored transactions. | TypeScript |
| **Cross-chain swap aggregator** | Any-to-any token swaps across EVM and non-EVM chains. Over $1B in swap volume. | Move · Node.js |
| **ERC-4337 smart-wallet SDK** | Account abstraction SDK for 14+ EVM networks. | TypeScript |

### Agent tooling

- [**srch**](https://github.com/0xAnto/srch): search across Claude Code, Codex and Cursor chat histories
- [**Mem0**](https://github.com/0xAnto/Mem0): local-first terminal memory for developers and agents (not related to mem0.ai)
- [**loom**](https://github.com/0xAnto/loom): skill framework for coding agents
- [**anto-claude-skills**](https://github.com/0xAnto/anto-claude-skills): my Claude Code skills and agents

### Side projects

- [**Serein**](https://github.com/0xAnto/serein): offline ambient sound mixer for Android. No ads, accounts or analytics. [Download →](https://github.com/0xAnto/serein/releases/latest/download/Serein.apk)

---

### Tech

<p>
  <img src="https://skillicons.dev/icons?i=py,rust,ts,solidity,swift,go,pytorch&perline=8" alt="Python, Rust, TypeScript, Solidity, Swift, Go, PyTorch"><br>
  <img src="https://skillicons.dev/icons?i=nodejs,postgres,redis,prisma,docker,kubernetes,githubactions&perline=8" alt="Node.js, PostgreSQL, Redis, Prisma, Docker, Kubernetes, GitHub Actions">
</p>

**Also:** Move (Aptos, Sui) · MLX · ONNX · Hugging Face · MCP · Foundry · Hardhat · Pyth · ERC-4337 · Claude Code · Codex
