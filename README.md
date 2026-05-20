## Hi, I'm Brandon

I build tools for securing AI agents and catching AI-generated code mistakes before they cause damage.

---

### Projects

**[NAAb](https://github.com/b-macker/NAAb)** — A programming language with a governance engine built into the runtime. Define behavioral patterns in `govern.json`; the engine blocks dangerous agent sequences (credential exfiltration, config harvesting) before the network call fires. Behavioral Sequence Detection, Context Drift Detection, VM taint tracking, Ed25519-signed governance.

**[NAAb BOLO](https://github.com/b-macker/naab-bolo)** — Static analysis for AI-generated code. Catches hallucinated APIs, stub functions shipped as real code, empty catch blocks, hardcoded secrets, and SQL injection — 50+ checks across Python, JS, Go, and more. SARIF output for GitHub Code Scanning.

**[NAAb Passage](https://github.com/b-macker/naab-passage)** — Data gateway that blocks PII from reaching your LLMs and external APIs. SSNs, credit cards, API keys — intercepted and redacted before they leave your system. HIPAA/GDPR compliant, sovereign architecture.

**[NAAb Pivot](https://github.com/b-macker/naab-pivot)** — Rewrites slow Python/Ruby/JS code to Go/Rust/C++ with statistical proof of correctness. 3-60x speedups. Useful when AI generates correct but slow code.

---

*All four projects are open source (MIT). Built on Termux + Android.*
