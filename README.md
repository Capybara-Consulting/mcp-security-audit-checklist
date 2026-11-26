# MCP / AI Agent Security Audit Checklist

A field-tested checklist for auditing the security of AI agents and MCP (Model Context Protocol) servers — credential scoping, blast radius, irreversible-action gates, and causal logging.

Sanitized from production agent-security reviews. No client identifiers, no infrastructure specifics. Bring it to your next review.

> The core reframing: **stop asking "how do we make the agent safe?"** and ask **"if the agent is fully compromised tomorrow morning, what is the ceiling on the damage?"** You will never fully trust the model — that's a property of the architecture, not a defect you can patch. You can make credential compromise survivable.

## The threat model, compressed

Treat the agent stack as three boxes and distrust the boundaries:

| Box | Property |
|---|---|
| **The model** | Untrusted. Any input passing through untrusted content (web pages, emails, PDFs, tickets, code) can carry instructions — and instructions in context are commands to a model. This is *indirect prompt injection*, and no system prompt eliminates it. |
| **The tools** | The blast radius. What the agent can touch — which systems, which scopes, which write paths — defines the worst day you can have. |
| **The credentials** | The persistence. A hijacked session is bad for an hour. An exfiltrated token is bad until rotation catches up — which, for OAuth grants nobody remembers approving, can be never. |

Model compromise without tool access is an embarrassment. Model compromise with a privileged tool is an incident.

---

## 1 · Credential inventory

- [ ] Every credential the agent stack can currently reach is listed (API keys, OAuth grants, DB DSNs, service accounts, webhook secrets)
- [ ] Two independent people produce the *same* list — if they can't, that's the finding
- [ ] Each credential's worst permitted action is documented (not its *intended* action — its *permitted* one)
- [ ] Each credential's lifetime/TTL is documented, including OAuth grants nobody remembers approving
- [ ] Credentials are discoverable by grep in the agent's config/context, not only by the person who set them up

## 2 · Credential scoping

- [ ] Credentials are scoped **per tool**, not per agent (no shared wide-role service account across tools)
- [ ] Read-only credentials wherever writes aren't needed
- [ ] Narrowest data grants possible (single-table / single-bucket, not whole-DB)
- [ ] Short TTLs are the default, not the exception
- [ ] Compromise of any *one* tool's token would be boring — verify by walking each token through "what if this leaked?"

## 3 · Network path / blast radius

- [ ] Agent egress is pinned to its legitimate destinations and nothing else (network policy, not intent)
- [ ] An exfiltrated token *doesn't work* from outside the cage — tested, not assumed
- [ ] Token use from an unexpected source raises an alert, not a puzzle
- [ ] The agent cannot reach network destinations it doesn't need (not "isn't supposed to" — *can't*)

## 4 · Irreversible actions

- [ ] Every tool is classified by reversibility (read-only vs. send/pay/delete/merge/deploy)
- [ ] Side-effect actions require a human confirmation step
- [ ] The human sees the **actual payload** in the confirmation — the diff, the email body, the transfer amount — not a summary the model wrote
- [ ] The system renders ground truth; the model summarizes. Never the reverse.

## 5 · Logging / causal chain

- [ ] Logs capture the full causal chain: originating user request → retrieved content in context at decision time → model reasoning → tool call → tool return
- [ ] "Agent called `crm.update` at 14:02" is *not* considered adequate logging
- [ ] When the agent does something unexpected, the why is reconstructible from logs alone, in under an hour

## 6 · MCP-specific items

MCP servers add their own attack surface beyond the general agent model:

- [ ] **Tool descriptions are attacker-reachable input.** Descriptions, names, and schemas travel into the model's context — a poisoned tool description is an injection vector that arrives pre-trusted. Audit them like code, not like documentation.
- [ ] **Tool results are instructions in disguise.** Any tool that fetches remote content (web, RSS, DB rows with free text, ticket bodies) returns text that lands in context with the same authority as your own prompts. Treat every such tool as an injection *source*.
- [ ] **Rug-pull resistance.** A server's tool set and descriptions can change after you approved them. Pin versions / hash tool manifests where possible; re-audit on change.
- [ ] **Cross-server shadowing.** Multiple MCP servers offering similarly-named tools can shadow or override each other in the client — enumerate what's actually registered, not what you think is registered.
- [ ] **Server transport auth.** Local stdio servers: what can spawn/replace the binary? Remote servers: real auth on the transport, or a URL anyone on the network can hit?
- [ ] **OAuth flows on MCP servers** are a confused-deputy hazard: the server can ask for scopes the user didn't intend to grant, and token exchange can smuggle creds. Review what the server asks for, not just what it says it needs.
- [ ] **Third-party servers run third-party code on your model's context.** Audit them with the same care as a new dependency in your build.

## 7 · Anti-patterns — controls that fail on contact

Do not count any of these as security controls in an audit:

- **Guardrail prompts as a control.** "Never exfiltrate credentials" in the system prompt is asking nicely. The attacker's injection sits in the same context, often *later* in the conversation, with exactly the same authority as your instruction.
- **URL allow-lists enforced in prompts.** The model is not a firewall. If enforcement lives in the prompt, the bypass lives in the prompt too.
- **Red-teaming the model and calling the agent secure.** Model red-teaming finds jailbreaks. Agent security is about what happens *after* the model is jailbroken. Both are worth doing; only one is on fire.

## 8 · Five questions for Monday

1. List every credential your AI tooling can currently reach. If two people produce the same list, you're ahead of most teams. If they can't, that's the finding.
2. For each: what's the worst action it permits, and how long does it live?
3. Can the agent reach any network destination it doesn't need? (Not "is it supposed to" — *can it*.)
4. Which agent actions are irreversible, and what does the human actually see before approving one?
5. When the agent does something unexpected, can you reconstruct why — from logs alone, in under an hour?

Score honestly. A rough answer to all five is a stronger posture than a polished answer to two.

---

## Why the levers are old

The asymmetry is real: the attacker needs one injected instruction to land, and you carry the roadmap. The temptation is to answer it with fear — bigger guardrail decks, more scanning, vendor logos. The levers that actually move the odds are unglamorous and decades old: **least privilege, network segmentation, human gates on irreversible actions, real audit trails.** Infrastructure engineering solved these for services; agents are just the newest service.

Your AI agents will be compromised eventually — by injection, a poisoned dependency, or a bug. The engineering question is not "how do we prevent that." It's **"what does the system look like the morning after."**

---

## Provenance

Sanitized from production agent & MCP security review work by [Capybara Consulting](https://capybaraconsulting.agency). The longer-form reasoning behind this checklist is [Field Note 001: "Your AI Agent Has Credentials. Now What?"](https://capybaraconsulting.agency/blog/agent-credentials-threat-model).

## License

[CC BY 4.0](./LICENSE) — reuse freely, attribute "Capybara Consulting — capybaraconsulting.agency".
