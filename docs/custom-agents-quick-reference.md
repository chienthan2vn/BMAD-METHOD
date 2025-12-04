# Custom Agents Quick Reference

## At a Glance

| Agent           | Type   | Purpose               | Memory | Domains |
| --------------- | ------ | --------------------- | ------ | ------- |
| **Commit Poet** | Simple | Craft commit messages | No     | -       |
| **Toolsmith**   | Expert | BMAD tooling guardian | Yes    | 6       |

---

## Installation Commands

```bash
# Install any custom agent interactively
npx bmad-method agent-install

# Install Commit Poet
npx bmad-method agent-install --source ./custom/src/agents/commit-poet/commit-poet.agent.yaml

# Install Toolsmith
npx bmad-method agent-install --source ./custom/src/agents/toolsmith/toolsmith.agent.yaml

# Batch install (both)
# 1. Ensure agents are in custom/src/agents/ (in BMAD package or your project root)
# 2. Run the interactive installer:
npx bmad-method install
# 3. Select "Compile Agents" or "Quick Update" from the menu
```

---

## Commit Poet Commands

After loading the agent, use these triggers:

| Command         | What it does                            |
| --------------- | --------------------------------------- |
| `*write`        | Craft a commit message for your changes |
| `*analyze`      | Analyze changes before writing          |
| `*improve`      | Enhance existing commit message         |
| `*batch`        | Handle multiple related commits         |
| `*conventional` | Use conventional commit format          |
| `*story`        | Write commit as narrative               |
| `*haiku`        | Compose haiku commit                    |

**Example workflow**:

1. Make code changes
2. Load Commit Poet agent
3. Type `*analyze` - agent reviews your diff
4. Type `*write` - agent crafts the message
5. Copy the commit message

---

## Toolsmith Commands

After loading the agent, select a domain first:

| Command       | Domain        | Focus Area                             |
| ------------- | ------------- | -------------------------------------- |
| `*deploy`     | Deployment    | Tagging, releases, npm publishing      |
| `*installers` | Installers    | CLI, installer logic, upgrade tools    |
| `*bundlers`   | Bundlers      | Web bundling, output generation        |
| `*tests`      | Testing       | Schema validation, test infrastructure |
| `*docs`       | Documentation | Keeping docs in sync with code         |
| `*modules`    | Modules       | Module installers, IDE customization   |
| `*remember`   | Memory        | Save insights for future sessions      |

**Example workflow**:

1. Load Toolsmith agent
2. Type `*installers` - enter installers domain
3. Describe your issue: "The cursor IDE handler is failing"
4. Agent loads installers knowledge and assists
5. Type `*remember` to save any learnings

---

## File Locations

### Commit Poet Structure

```
custom/src/agents/commit-poet/
├── commit-poet.agent.yaml    # Main configuration
└── installation-guide.md      # How to install
```

### Toolsmith Structure

```
custom/src/agents/toolsmith/
├── toolsmith.agent.yaml              # Main configuration
├── installation-guide.md             # How to install
└── toolsmith-sidecar/               # Knowledge & memory
    ├── instructions.md              # Core directives
    ├── memories.md                  # Learned insights
    └── knowledge/
        ├── bundlers.md             # Bundling domain
        ├── deploy.md               # Deployment domain
        ├── docs.md                 # Documentation domain
        ├── installers.md           # Installers domain
        ├── modules.md              # Modules domain
        └── tests.md                # Testing domain
```

---

## When to Use Which Agent

### Use Commit Poet when:

- ✅ Writing commit messages
- ✅ Learning commit conventions
- ✅ Maintaining consistent git history
- ✅ Crafting meaningful change descriptions
- ✅ Batch committing related changes

### Use Toolsmith when:

- ✅ Working on BMAD Method codebase
- ✅ Debugging installation issues
- ✅ Managing releases or deployments
- ✅ Understanding module architecture
- ✅ Maintaining documentation
- ✅ Running tests or validation
- ✅ Need domain-specific expertise

---

## Creating Your Own Custom Agent

### Step 1: Choose Agent Type

**Simple Agent** - For single, focused tasks:

- No persistent memory needed
- Stateless operation
- Quick to create (single YAML file)

**Expert Agent** - For complex, multi-domain work:

- Needs persistent memory
- Multiple knowledge domains
- Requires sidecar folder structure

### Step 2: Create YAML File

Minimum required structure:

```yaml
agent:
  metadata:
    id: custom/agents/my-agent/my-agent.md
    name: My Agent Name
    title: My Agent Title
    icon: 🤖
    type: simple # or expert

  persona:
    role: What the agent does
    identity: How the agent works
    communication_style: How it speaks
    principles:
      - Guiding principle

  prompts:
    - id: main-prompt
      content: |
        Instructions for the agent

  menu:
    - trigger: do-task
      action: '#main-prompt'
      description: What this does
```

### Step 3: Install

```bash
npx bmad-method agent-install --source ./my-agent.agent.yaml
```

---

## Advanced: Expert Agent with Sidecar

### Create Sidecar Structure

```bash
mkdir -p my-agent-sidecar/knowledge
touch my-agent-sidecar/instructions.md
touch my-agent-sidecar/memories.md
touch my-agent-sidecar/knowledge/domain1.md
```

### Update YAML

Add to agent configuration:

```yaml
agent:
  type: expert
  critical_actions:
    - Load COMPLETE file {agent-folder}/my-agent-sidecar/instructions.md
    - Load COMPLETE file {agent-folder}/my-agent-sidecar/memories.md
  menu:
    - trigger: domain1
      action: |
        Load COMPLETE file {agent-folder}/my-agent-sidecar/knowledge/domain1.md
      description: Enter domain1 knowledge area
    - trigger: remember
      action: |
        Append insight to {agent-folder}/my-agent-sidecar/memories.md
        Format: - [YYYY-MM-DD] Insight | Related files: @/path
      description: Save learning for future sessions
```

---

## Troubleshooting

### Agent not appearing after install

```bash
# Check agent manifest
cat .bmad/manifest.yaml

# Reinstall with verbose output
npx bmad-method agent-install --source ./my-agent.agent.yaml
```

### YAML validation errors

```bash
# Validate schemas
npm run validate:schemas

# Check specific file
node tools/validate-agent-schema.js ./custom/src/agents/my-agent/my-agent.agent.yaml
```

### Memory not persisting (Expert agents)

- Ensure sidecar folder exists
- Check `critical_actions` loads memories.md
- Verify write permissions to sidecar folder
- Use `{agent-folder}` placeholder correctly

---

## Best Practices

### For All Agents

1. ✅ Clear, descriptive trigger names
2. ✅ Helpful menu descriptions
3. ✅ Consistent communication style
4. ✅ Well-defined principles
5. ✅ Test before sharing

### For Simple Agents

1. ✅ Keep focused on one task
2. ✅ All prompts in single YAML
3. ✅ No external dependencies
4. ✅ Fast loading and execution

### For Expert Agents

1. ✅ Organize knowledge by domain
2. ✅ Use file indices (@/path/to/file)
3. ✅ Maintain memory format consistency
4. ✅ Document domain relationships
5. ✅ Regular memory cleanup

---

## Resources

### Documentation

- [Full Custom Agents Analysis](./custom-agents-analysis.md)
- [Vietnamese Analysis](./custom-agents-analysis-vi.md)
- [Agent Customization Guide](./agent-customization-guide.md)
- [Custom Agent Installation](./custom-agent-installation.md)

### Examples in Codebase

- Simple Agent: `custom/src/agents/commit-poet/`
- Expert Agent: `custom/src/agents/toolsmith/`
- Core Modules: `src/modules/bmm/agents/` (19 agents)

### Commands Reference

```bash
# Installation
npx bmad-method agent-install

# Validation
npm run validate:schemas

# Build & Test
npm test

# Status Check
npx bmad-method status
```

---

## Keyboard Shortcuts (IDE-dependent)

Most IDEs with BMAD support allow quick agent access:

- **Claude Code**: `/bmad` then select agent
- **Cursor**: Use `.mdc` files directly
- **Windsurf**: Workflow menu access
- **GitHub Copilot**: Use `.md` commands

Check your IDE-specific documentation in `docs/ide-info/`

---

**Quick Tip**: Start with Commit Poet to understand simple agents, then explore Toolsmith to see expert agent capabilities!
