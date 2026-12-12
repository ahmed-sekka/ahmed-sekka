**Senior Tech Lead · AppSec · Java · Python · Generative AI**

I build AI agents that can run in production on the JVM, and I look for the ways they break: multi-agent orchestration, human approvals, budget and tool policies, LLM security.

- Creator of [AgentFlow4J](https://github.com/datallmhub/agentflow4j), a governed multi-agent runtime for Spring, now at 1.1 and on Maven Central.
- Found two high-severity vulnerabilities in Spring AI and worked with the Spring team on the fixes. Both are credited in the Spring security advisories.
- Contributor to [Spring AI](https://github.com/spring-projects/spring-ai): security research, bug fixes and pull requests.

### Security research

| CVE | Product | Severity | Issue | Fixed in |
|---|---|---|---|---|
| [CVE-2026-41712](https://spring.io/security/cve-2026-41712) | Spring AI, chat memory | High (CVSS 7.5) | An implicit default conversation ID could expose one user's conversation history to other users | 1.0.7, 1.1.6 |
| [CVE-2026-41713](https://spring.io/security/cve-2026-41713) | Spring AI, chat memory | High (CVSS 8.2) | Persistent prompt injection: input stored in conversation memory could steer the model in later turns | 1.0.7, 1.1.6 |

Both are remote and need no authentication or user interaction. Disclosed in May 2026.

### Projects

| Project | What it does |
|---|---|
| [agentflow4j](https://github.com/datallmhub/agentflow4j) | Runtime for governed, stateful multi-agent workflows on Spring: graph execution, parallel branches, checkpoints, durable runs, approval, budget and tool gates |
| [agentflow4j-cookbook](https://github.com/datallmhub/agentflow4j-cookbook) | 11 runnable Java recipes: RAG, ticket triage, MCP-governed agent, LLM as a judge, parallel research squad, governed OpenHands |
| [claude-governance](https://github.com/datallmhub/claude-governance) | Claude Code governance templates by tech stack: CLAUDE.md, scoped rules, architecture docs, cost control |
| [ragctl](https://github.com/datallmhub/ragctl) | CLI to manage, test and optimize RAG pipelines from the terminal |

### Writing

- [Why Spring Teams Don't Need a Second Runtime for AI Agents](https://foojay.io/today/spring-ai-agents-no-second-runtime/), foojay.io, June 2026

### Stack

- Build: Java, Spring Boot, Spring AI, Python, MCP, multi-agent orchestration
- Secure: AppSec, LLM security, prompt injection, DevSecOps, responsible disclosure

### Certifications

- AWS Certified Generative AI Developer - Professional
- SailPoint Identity Security

### Links

- [AgentFlow4J documentation](https://datallmhub.github.io/agentflow4j)
