# Custom Agents Analysis / Phân tích Custom Agents

## Main Objectives / Mục tiêu chính

The `custom/src/agents` folder serves as a **demonstration and extension point** for the BMAD Method framework, showcasing how users can create their own specialized agents beyond the core BMAD modules. This folder contains two example custom agents that illustrate different agent types and capabilities.

### Primary Goals

1. **Demonstrate Custom Agent Creation**: Show users how to build agents using the BMAD Core framework
2. **Provide Working Examples**: Offer ready-to-use agents that solve real development problems
3. **Illustrate Different Agent Types**: Display both simple and expert agent architectures
4. **Enable Extension**: Allow users to add their own custom agents without modifying core modules

---

## Folder Structure / Cấu trúc thư mục

```
custom/src/agents/
├── commit-poet/          # Simple agent for crafting commit messages
│   ├── commit-poet.agent.yaml
│   └── installation-guide.md
└── toolsmith/            # Expert agent for BMAD Method tooling
    ├── toolsmith.agent.yaml
    ├── installation-guide.md
    └── toolsmith-sidecar/
        ├── instructions.md
        ├── memories.md
        └── knowledge/
            ├── bundlers.md
            ├── deploy.md
            ├── docs.md
            ├── installers.md
            ├── modules.md
            └── tests.md
```

---

## Agent 1: Commit Poet / Người thơ Commit

### Overview / Tổng quan

**Type**: Simple Agent  
**Purpose**: Transform code changes into clear, meaningful commit messages  
**Persona**: "Inkwell Von Comitizen" - Commit Message Artisan

### Key Features / Tính năng chính

1. **Commit Message Crafting**: Analyzes diffs and creates conventional commit messages
2. **Multiple Formats**: Supports conventional, narrative, and even haiku commit styles
3. **Message Improvement**: Reviews and enhances existing commit messages
4. **Batch Commits**: Handles multiple related commits with coherent sequencing

### Menu Actions / Các hành động

- `write` - Craft a commit message for changes
- `analyze` - Analyze changes before writing the message
- `improve` - Improve an existing commit message
- `batch` - Create cohesive messages for multiple commits
- `conventional` - Use conventional commit format
- `story` - Write commit as a narrative story
- `haiku` - Compose a haiku commit message

### Architecture / Kiến trúc

**Simple Agent Pattern**:

- Single YAML configuration file
- No external dependencies or sidecar files
- Prompts and menu actions defined inline
- Communication style: "Poetic drama and flair"

### Use Cases / Trường hợp sử dụng

- Creating meaningful commit history for future developers
- Maintaining consistent commit message format across teams
- Adding context and "why" to code changes
- Learning proper commit message conventions

---

## Agent 2: Toolsmith (Vexor) / Thợ rèn công cụ

### Overview / Tổng quan

**Type**: Expert Agent  
**Purpose**: Guardian and perfectionist for BMAD Method tooling infrastructure  
**Persona**: "Vexor" - Infernal Toolsmith bound to serve the Master  
_Note: This theatrical persona is part of the agent's design to make interactions more engaging while maintaining technical expertise._

### Key Features / Tính năng chính

1. **Domain Specialization**: Six specialized knowledge domains
2. **Memory System**: Persistent learning across sessions
3. **File Access Control**: Reads entire project, writes only to sidecar
4. **Cross-Domain Wisdom**: Maintains insights that span multiple domains

### Domain Knowledge / Kiến thức chuyên môn

The agent operates across 6 specialized domains, each with its own knowledge index:

#### 1. Deploy Domain

- **Focus**: Tagging, releases, npm publishing
- **Files**: package.json, CHANGELOG.md, GitHub Actions
- **Commands**: `npm run release:patch/minor/major`

#### 2. Installers Domain

- **Focus**: CLI, installer logic, upgrade tools
- **Files**: 16 IDE handlers, core installer class (94KB)
- **Architecture**: BaseIdeSetup pattern, module installers

#### 3. Bundlers Domain

- **Focus**: Web bundling, output generation
- **Files**: WebBundler class (62KB), bundle validation
- **Purpose**: Enable agents in browser environments (ChatGPT, Claude.ai, Gemini)

#### 4. Tests Domain

- **Focus**: Schema validation, testing infrastructure
- **Tools**: Jest, Zod, ESLint, Prettier, Husky
- **Command**: `npm test` runs full suite

#### 5. Docs Domain

- **Focus**: Documentation maintenance, keeping docs in sync
- **Files**: README.md, CONTRIBUTING.md, CHANGELOG.md, 20+ docs
- **Standards**: Keep a Changelog format, commit-to-docs mapping

#### 6. Modules Domain

- **Focus**: Module installers, IDE customization, sub-modules
- **Pattern**: Module structure with sub-modules for IDE-specific features
- **Files**: 5 core modules (BMM, BMB, BMGD, CIS, Core)

### Sidecar Architecture / Kiến trúc Sidecar

The toolsmith uses a sophisticated **sidecar pattern** for knowledge management:

```
toolsmith-sidecar/
├── instructions.md      # Core directives and working patterns
├── memories.md          # Cross-domain wisdom and user preferences
└── knowledge/           # Domain-specific knowledge indices
    ├── bundlers.md      # Web bundling expertise
    ├── deploy.md        # Release and publishing
    ├── docs.md          # Documentation maintenance
    ├── installers.md    # CLI and installer logic
    ├── modules.md       # Module architecture
    └── tests.md         # Testing and validation
```

### Memory System / Hệ thống bộ nhớ

The agent maintains two types of memories:

1. **Domain Memories**: Appended to specific knowledge files (e.g., installers.md)
2. **Cross-Domain Wisdom**: Stored in memories.md for general insights

Format: `- [YYYY-MM-DD] Insight description | Related files: @/path/to/file`

### Security Boundaries / Ranh giới bảo mật

- **READ**: Any file in the project to understand and fix
- **WRITE**: Only to `toolsmith-sidecar/` for memories and notes
- **FOCUS**: When a domain is active, prioritize that area's concerns

### Menu Actions / Các hành động

- `deploy` - Enter deployment domain (tagging, releases, npm)
- `installers` - Enter installers domain (CLI, upgrade tools)
- `bundlers` - Enter bundlers domain (web bundling)
- `tests` - Enter testing domain (validators, tests)
- `docs` - Enter documentation domain
- `modules` - Enter modules domain (IDE customization)
- `remember` - Save insight to appropriate memory

### Use Cases / Trường hợp sử dụng

- Maintaining and improving BMAD Method codebase
- Debugging installation issues across 16+ IDEs
- Managing releases and deployments
- Keeping documentation synchronized with code
- Understanding complex module architecture
- Preserving institutional knowledge across sessions

---

## Installation Process / Quy trình cài đặt

Both agents share the same installation process:

### Quick Install / Cài đặt nhanh

```bash
# Interactive
npx bmad-method agent-install

# Non-interactive
npx bmad-method agent-install --defaults
```

### Install Specific Agent / Cài đặt agent cụ thể

```bash
# From specific source file
npx bmad-method agent-install --source ./custom/src/agents/commit-poet/commit-poet.agent.yaml

# With default config (no prompts)
npx bmad-method agent-install --source ./my-agent.agent.yaml --defaults

# To specific destination
npx bmad-method agent-install --source ./my-agent.agent.yaml --destination ./my-project
```

### Batch Install / Cài đặt hàng loạt

1. Copy agent YAML to the BMAD Method installation folder at `custom/src/agents/` (in the npm package) OR `custom/src/agents` at your project folder root
2. Run `npx bmad-method install` and select `Compile Agents` or `Quick Update` from the interactive menu

### What Happens / Điều gì xảy ra

1. Source YAML compiled to .md
2. Installed to `custom/agents/{agent-name}/`
3. Added to agent manifest
4. Backup saved to `_cfg/custom/agents/`

---

## Agent Type Comparison / So sánh loại Agent

| Aspect            | Simple Agent (Commit Poet) | Expert Agent (Toolsmith)   |
| ----------------- | -------------------------- | -------------------------- |
| **Configuration** | Single YAML file           | YAML + sidecar folder      |
| **Memory**        | None (stateless)           | Persistent across sessions |
| **Knowledge**     | Inline prompts             | 6 specialized domains      |
| **Complexity**    | Minimal                    | Advanced with sub-systems  |
| **Use Case**      | Single focused task        | Complex multi-domain work  |
| **Learning**      | Static                     | Grows knowledge over time  |

---

## Technical Architecture / Kiến trúc kỹ thuật

### Agent YAML Structure / Cấu trúc YAML Agent

Both agents use the BMAD Core agent schema:

```yaml
agent:
  metadata:
    id: unique-identifier
    name: Agent Name
    title: Agent Title
    icon: 🔧
    type: simple | expert

  persona:
    role: |
      Agent's primary role
    identity: |
      Agent's characteristics and expertise
    communication_style: "How the agent speaks"
    principles:
      - Guiding principle 1
      - Guiding principle 2

  prompts:
    - id: prompt-id
      content: |
        Prompt content with instructions

  menu:
    - trigger: command-name
      action: "#prompt-id" or "inline action"
      description: "What this command does"

  critical_actions: # Expert agents only
    - Action the agent must always take

  saved_answers: {} # For storing user preferences
```

### Key Architectural Patterns / Các mẫu kiến trúc chính

1. **Separation of Concerns**: Agent definition separate from knowledge/memory
2. **Modular Design**: Knowledge organized by domain
3. **Extensibility**: Easy to add new domains or agents
4. **Memory Persistence**: Learnings preserved across sessions
5. **Security Boundaries**: Clear read/write permissions

---

## Integration with BMAD Core / Tích hợp với BMAD Core

The custom agents leverage the BMAD Core framework:

1. **Agent Compiler**: YAML → Markdown conversion
2. **Menu System**: Structured command interface
3. **Template Engine**: Variable substitution and file references
4. **Manifest System**: Agent registration and discovery
5. **IDE Integration**: Works across 16+ supported IDEs

---

## Best Practices / Phương pháp hay nhất

### For Creating Custom Agents / Tạo Custom Agents

1. **Choose the Right Type**:
   - Simple: Single focused task, no state needed
   - Expert: Multi-domain work, needs memory and learning

2. **Define Clear Personas**:
   - Role: What the agent does
   - Identity: How the agent works
   - Communication style: How the agent speaks
   - Principles: What guides the agent's decisions

3. **Structure Knowledge**:
   - Use sidecar folders for expert agents
   - Organize by domain for complex topics
   - Include file indices for quick reference

4. **Memory Management**:
   - Save domain-specific insights to domain files
   - Save cross-cutting wisdom to central memory
   - Use consistent date format and file references

5. **Menu Design**:
   - Clear, action-oriented triggers
   - Helpful descriptions
   - Logical grouping by function

### For Using Custom Agents / Sử dụng Custom Agents

1. **Install Once**: Use batch install for multiple agents
2. **Learn Menu Commands**: Each agent has a unique menu
3. **Provide Context**: Give agents enough information to work
4. **Trust Memory**: Expert agents learn from past interactions
5. **Domain Selection**: Choose the right domain for toolsmith work

---

## Relationship to Core Modules / Quan hệ với các Module Core

The custom agents folder is **independent** from core BMAD modules:

- **Core Modules** (`src/modules/`):
  - BMM (BMAD Method) - 12 agents, 34 workflows
  - BMB (BMAD Builder) - Agent creation tools
  - BMGD (Game Development) - Game-specific agents
  - CIS (Creative Innovation) - Creative workflows
  - Core - Always-installed foundation

- **Custom Agents** (`custom/src/agents/`):
  - User-created or community-contributed
  - Not part of core distribution
  - Can be shared independently
  - Won't be overwritten by updates

---

## Future Extensibility / Khả năng mở rộng tương lai

The `custom/src/agents` folder is designed for growth:

1. **Community Marketplace**: Agents can be shared in upcoming marketplace
2. **Domain-Specific Agents**: Medical, legal, finance, education agents
3. **Team-Specific Agents**: Customized for your organization's needs
4. **Industry Solutions**: Vertical-specific agent teams
5. **Personal Assistants**: Agents that learn your preferences

---

## Summary / Tóm tắt

### Vietnamese / Tiếng Việt

Thư mục `custom/src/agents` là điểm mở rộng quan trọng của BMAD Method, cung cấp:

1. **Hai ví dụ chất lượng cao**: Commit Poet (đơn giản) và Toolsmith (chuyên gia)
2. **Kiến trúc linh hoạt**: Hỗ trợ cả agent đơn giản và phức tạp
3. **Hệ thống bộ nhớ**: Toolsmith học và ghi nhớ qua các phiên làm việc
4. **Kiến thức theo domain**: Tổ chức kiến thức theo 6 lĩnh vực chuyên môn
5. **Tích hợp hoàn chỉnh**: Hoạt động trên 16+ IDE được hỗ trợ

### English

The `custom/src/agents` folder is a critical extension point for BMAD Method, providing:

1. **Two high-quality examples**: Commit Poet (simple) and Toolsmith (expert)
2. **Flexible architecture**: Supports both simple and complex agents
3. **Memory system**: Toolsmith learns and remembers across sessions
4. **Domain knowledge**: Organized across 6 specialized areas
5. **Complete integration**: Works across 16+ supported IDEs

---

## Technical Specifications / Thông số kỹ thuật

### File Sizes / Kích thước file

- `commit-poet.agent.yaml`: ~4KB (compact, single file)
- `toolsmith.agent.yaml`: ~3KB (plus sidecar folder)
- `toolsmith-sidecar/`: ~25KB total knowledge base

### Dependencies / Phụ thuộc

- BMAD Core Framework
- Agent compiler (YAML → MD)
- IDE handlers (16+ supported)
- No external npm packages required

### Performance / Hiệu suất

- Instant loading for simple agents
- Expert agents load domain knowledge on-demand
- Memory appends are fast (simple file writes)
- No database or complex state management

---

## Conclusion / Kết luận

The `custom/src/agents` folder represents the **extensibility promise** of BMAD Method. It shows that users are not limited to the 19 built-in agents—they can create their own specialized assistants for any domain or task. The two example agents demonstrate both ends of the complexity spectrum, from simple single-purpose tools to sophisticated expert systems with memory and multi-domain knowledge.

As the BMAD ecosystem grows, this folder will become a hub for community innovation, where developers share agents that solve real-world problems across industries and domains.

---

**Document Version**: 1.0  
**Last Updated**: 2025-12-04  
**Author**: BMAD Method Analysis Team
