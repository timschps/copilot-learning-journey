# Feature Catalog

Reference of Copilot CLI features used for "Next Steps" recommendations.
Organized by complexity tier to match user's current phase.

## Tier 1: Foundations (Explorer → Builder)

| Feature | What It Does | Detection Signal | Unlock Potential |
|---------|-------------|-----------------|-----------------|
| **@file mentions** | Reference specific files in your prompt for targeted help | `@` in user messages | Better answers by providing context |
| **Multi-file editing** | Let Copilot modify multiple files in one session | 3+ files in session_files | 2-5x faster refactoring |
| **Git integration** | Copilot creates commits with proper messages | refs with type "commit" | Skip manual commit message writing |
| **/diff** | Review all changes made in current session | `/diff` in turns | Catch issues before committing |

## Tier 2: Power Features (Builder → Orchestrator)

| Feature | What It Does | Detection Signal | Unlock Potential |
|---------|-------------|-----------------|-----------------|
| **/review** | AI code review of your changes | `/review` in turns | Catch bugs before PR, save review cycles |
| **Skills** | Domain-specific capabilities loaded on demand | `skill` in content | Specialized workflows without context setup |
| **MCP servers** | Connect external tools (databases, APIs, services) | `MCP` or `mcp-server` in content | Direct tool access without leaving CLI |
| **/research** | Deep investigation using web + GitHub search | `/research` in turns | Thorough answers with sources for complex questions |
| **Custom instructions** | AGENTS.md / CLAUDE.md for project context | Presence of instruction files | Consistent behavior without repeating context |

## Tier 3: Orchestration (Orchestrator → Architect)

| Feature | What It Does | Detection Signal | Unlock Potential |
|---------|-------------|-----------------|-----------------|
| **/delegate** | Send task to GitHub for async PR creation | `/delegate` in turns | Background work while you do other things |
| **/fleet** | Parallel sub-agents for complex tasks | `/fleet` in turns | Dramatically faster multi-part work |
| **Custom skills** | Build your own reusable skill files | Skill authoring patterns | Encode your workflows for repeated use |
| **Plugin ecosystem** | Install community plugins for specialized tasks | `/plugin` in turns | Leverage others' work |
| **Multi-repo work** | Work across multiple directories/projects | `/add-dir` in turns | Cross-project refactoring and analysis |

## Tier 4: Meta (Architect level)

| Feature | What It Does | Detection Signal | Unlock Potential |
|---------|-------------|-----------------|-----------------|
| **Building MCP servers** | Create your own tool integrations | MCP server code in session_files | Extend Copilot with any API/service |
| **Sharing plugins** | Publish skills/plugins for others | Plugin marketplace patterns | Multiply your impact across teams |
| **Teaching/workshops** | Using Copilot to prepare educational content | Workshop/training patterns | Scale your knowledge |

## Recommendation Logic

When recommending next steps:
1. Identify current phase from scoring
2. Look at the NEXT tier up
3. Filter to features NOT detected in their history
4. Rank by relevance to their observed usage patterns
5. Present top 2-3 with concrete examples tied to their domain

### Example Recommendation Templates

**For a Builder who does lots of code gen but no reviews:**
> 💡 **Try `/review` before committing**
> You're generating code across multiple files regularly — that's great!
> Running `/review` takes 30 seconds and catches issues that would otherwise
> cost you a PR revision cycle (typically 30-60 min round-trip with reviewers).

**For an Orchestrator who hasn't tried /delegate:**
> 💡 **Try `/delegate` for your next feature branch**
> You're already working on complex multi-file tasks. With `/delegate`,
> you can describe the task and let Copilot create a PR in the background
> while you move on to other work. Like having a junior dev handle the implementation.

**For a Builder who hasn't used custom instructions:**
> 💡 **Add an AGENTS.md to your most-used repo**
> You revisit the same projects often. An AGENTS.md file at the repo root
> gives Copilot persistent context about your project's conventions,
> architecture, and preferences — no need to re-explain every session.
