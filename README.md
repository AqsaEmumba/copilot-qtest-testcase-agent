# QTest Test Case Generation Agent for VS Code Copilot

Automate test case creation from requirements and Figma designs — directly into QTest — powered by GitHub Copilot custom agents and MCP (Model Context Protocol).

---

## What It Does

This repository provides a ready-to-use **VS Code Copilot custom agent** that:

- **Accepts requirements** (from QTest by ID or pasted text) and/or **Figma design links**
- **Generates test cases** using a comprehensive rules engine (boundary value analysis, equivalence partitioning, consolidation of equivalent flows)
- **Creates them directly in QTest** via MCP — each test case appears as an individual Allow/Skip card for review
- **Links test cases back to requirements** in QTest for traceability

Three generation modes cover different input scenarios:

| Mode | Input | Output |
|------|-------|--------|
| **A — Requirement Only** | QTest requirement ID or pasted text | Functional, negative, edge case, and non-functional test cases |
| **B — Design Only** | Figma design link | UI behavior, validation, and state test cases |
| **C — Combined** | Both requirement + Figma link | Merged, deduplicated test case set |

---

## Architecture

The system is built as **three decoupled layers**. This separation is intentional — it means only the integration layer is tool-specific, while the orchestration and rules engine work with any test case management tool.

```
┌─────────────────────────────────────────────────────────────────┐
│                        VS Code IDE                              │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              Copilot Custom Agent                         │  │
│  │          (.github/agents/qtest.agent.md)                  │  │
│  │                                                           │  │
│  │  ┌─────────────────┐     ┌─────────────────────────────┐  │  │
│  │  │  LAYER 1         │     │  LAYER 2                    │  │  │
│  │  │  Orchestration   │     │  Rules Engine               │  │  │
│  │  │                 │     │                             │  │  │
│  │  │  • 5-step       │     │  • Coverage requirements   │  │  │
│  │  │    workflow      │     │  • Boundary value analysis │  │  │
│  │  │  • 3 generation │     │  • Equivalence partitioning│  │  │
│  │  │    modes (A/B/C)│     │  • Consolidation rules     │  │  │
│  │  │  • User         │     │  • Formatting standards    │  │  │
│  │  │    interaction  │     │  • Anti-patterns           │  │  │
│  │  └─────────────────┘     └─────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                  │
└──────────────────────────────│──────────────────────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │     LAYER 3          │
                    │  MCP Integration     │
                    │  (tool-specific)     │
                    │                      │
                    │  ┌────────────────┐  │
                    │  │ QTest MCP      │──────► QTest API
                    │  │ Server         │  │
                    │  └────────────────┘  │
                    │  ┌────────────────┐  │
                    │  │ Figma MCP      │──────► Figma API
                    │  │ Server         │  │
                    │  └────────────────┘  │
                    └─────────────────────┘
```

| Layer | File(s) | Purpose | Tool-Specific? |
|-------|---------|---------|---------------|
| **1 — Orchestration** | `.github/agents/qtest.agent.md` | 5-step workflow, 3 generation modes, user interaction flow | Partially (project ID, MCP tool names) |
| **2 — Rules Engine** | `.mcp/testcases_rules.md` | Coverage standards, consolidation rules, formatting, anti-patterns | **No — 100% universal** |
| **3 — Integration** | QTest MCP Server (external) | Bridge between Copilot and QTest API | **Yes** |
| — | `.mcp/project_context.md` | Your product's domain knowledge | **No — your product, not the tool** |

---

## Key Features

- **Comprehensive Rules Engine** — Enforces boundary value analysis (N-1, N, N+1), equivalence partitioning, threshold testing, and consolidation of equivalent flows into single test cases with multiple steps
- **3 Generation Modes** — Requirement-only, Figma-design-only, or combined for maximum coverage
- **Parallel Creation with Review** — All test cases are created via parallel MCP calls, rendering individual Allow/Skip cards in VS Code for selective approval
- **Requirement Linking** — Post-creation linking of test cases to QTest requirements for traceability
- **Figma Design Inspection** — Analyzes UI components, states, validations, and interactions directly from Figma designs via MCP
- **Product Context Awareness** — Loads your product's domain knowledge to improve test case naming, preconditions, and coverage
- **Post-Generation Redundancy Check** — Automatic sweep to remove duplicate or implicitly-covered test cases

---

## File Structure

```
.
├── README.md                              # This file
├── LICENSE                                # MIT License
├── .github/
│   └── agents/
│       └── qtest.agent.md                # Agent definition (workflow, modes, tools)
└── .mcp/
    ├── testcases_rules.md                 # Rules engine (coverage, consolidation, formatting)
    └── project_context.md                 # Product domain context (fill in for your product)
```

---

## Quick Start

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **VS Code** | Latest stable version |
| **GitHub Copilot** | Active subscription with Copilot Chat enabled |
| **QTest MCP Server** | An MCP server that connects to the QTest API (see [MCP Server Setup](#mcp-server-setup)) |
| **Figma MCP** | *(Optional)* Only needed for Mode B and C. [Setup guide](https://developers.figma.com/docs/figma-mcp-server/) |

### Setup

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/copilot-qtest-testcase-agent.git
```

**2. Configure your QTest project ID**

Open `.github/agents/qtest.agent.md` and replace `YOUR_PROJECT_ID` with your actual QTest project ID:

```markdown
- **QTest Project ID:** `YOUR_PROJECT_ID` — Always use this project...
```

> **Finding your Project ID:** In QTest, the project ID appears in the URL as `project#id=<ID>`.

**3. Fill in your product context**

Edit `.mcp/project_context.md` with your product's details — features, user roles, terminology. The agent loads this automatically to improve test case quality. A commented-out example is included in the file.

**4. Configure MCP servers**

Set up the QTest MCP server in your VS Code MCP configuration (user-level, not in the repo — keeps credentials secure):

```jsonc
// ~/Library/Application Support/Code/User/mcp.json  (macOS)
// %APPDATA%/Code/User/mcp.json                      (Windows)
{
  "servers": {
    "qtest-mcp-server": {
      // Configure per your QTest MCP server's documentation
    }
  }
}
```

**5. Reload VS Code**

`Cmd+Shift+P` (or `Ctrl+Shift+P`) → `Reload Window`

**6. Use the agent**

Open Copilot Chat → select **qtest** from the agent dropdown → provide a requirement ID, Figma link, or both.

---

## How It Works

The agent follows a strict 5-step workflow:

| Step | Action | Details |
|------|--------|---------|
| **1. Input Intake** | Accept requirement and/or Figma link | Determines generation mode (A, B, or C) |
| **2. Module Selection** | Create new or use existing QTest module | Target location for test cases |
| **3. Test Case Generation** | Generate test cases per rules engine | Requirement analysis → consolidation → generation |
| **4. Create in QTest** | Parallel MCP calls | Each test case rendered as Allow/Skip card for review |
| **5. Link to Requirement** | Optional post-creation linking | Traceability back to the source requirement |

---

## MCP Server Setup

This agent requires an MCP server that bridges VS Code Copilot to the QTest API. The MCP server must support these operations:

- **create-testcase** — Create a test case in a specified module
- **create-module** — Create a new module under a parent
- **get-requirement** — Fetch requirement details by ID
- **link-testcases-to-requirement** — Link test cases to a requirement

MCP (Model Context Protocol) is the standard protocol VS Code Copilot uses to connect to external tools. Learn more at [modelcontextprotocol.io](https://modelcontextprotocol.io/).

> **Note:** MCP server configuration is per-user (stored outside the repo) to keep credentials secure. Each team member configures their own.

---

## Adapting to Other Test Case Management Tools

The architecture is designed in **three decoupled layers**. Only Layer 3 (MCP integration) is tool-specific. The orchestration workflow and rules engine are universal.

### What Stays the Same vs. What Changes

| Component | Universal? | What to change for another TCM tool |
|-----------|:---------:|--------------------------------------|
| 5-step workflow | ✅ | Adjust terminology only (e.g., "modules" → "sections", "folders") |
| Rules engine (`testcases_rules.md`) | ✅ | **Nothing** — works for any tool |
| Generation modes (A / B / C) | ✅ | **Nothing** |
| Product context (`project_context.md`) | ✅ | **Nothing** — describes your product, not the tool |
| Figma MCP integration | ✅ | **Nothing** — Figma is independent of your TCM tool |
| MCP server tool name (frontmatter) | ❌ | Change `qtest-mcp-server/*` → `your-tool-mcp-server/*` |
| Project ID constant | ❌ | Replace with your tool's project identifier |
| Module/folder hierarchy (Step 2) | ❌ | Adapt to your tool's structure (sections, folders, test plans) |
| Create API call (Step 4) | ❌ | Map to your tool's create-testcase MCP operation |
| Requirement linking (Step 5) | ❌ | Map to your tool's traceability model (or remove if unsupported) |

### Step-by-Step Adaptation Guide

**Step 1: Get an MCP server for your TCM tool**

You need an MCP server that wraps your tool's API. Options:

| TCM Tool | MCP Server Status |
|----------|------------------|
| **QTest** | Used in this repo |
| **TestRail** | Build your own or check community |
| **Zephyr Scale** | Build your own or check community |
| **Xray (Jira)** | Build your own or check community |
| **Azure Test Plans** | Build your own or check community |

If no MCP server exists for your tool, you can build one using the [MCP SDK](https://modelcontextprotocol.io/docs/tools/sdk). The server needs to expose create, read, and link operations for test cases.

**Step 2: Update the `tools` array in the agent frontmatter**

```yaml
# Before (QTest)
tools: ['qtest-mcp-server/*', 'figma/*', 'read', 'search']

# After (e.g., TestRail)
tools: ['testrail-mcp-server/*', 'figma/*', 'read', 'search']
```

**Step 3: Replace the project ID constant and tool-specific terminology**

In the agent file, update the Constants section and replace QTest-specific terms:

| QTest Term | TestRail Equivalent | Zephyr Equivalent | Xray Equivalent |
|-----------|-------------------|-------------------|-----------------|
| Project ID | Project ID | Project Key | Project Key |
| Module | Section / Suite | Folder | Test Plan |
| Requirement | Reference | Requirement | Requirement |

**Step 4: Adapt Step 2 (hierarchy) and Step 4 (creation)**

Update the Module Selection step to match your tool's organizational structure, and update the creation step to call your MCP server's create operation.

**Step 5: Adapt Step 5 (linking)**

Update the requirement linking step to use your tool's traceability model, or remove it if your tool doesn't support test-to-requirement linking.

### The Rules Engine Is the Core Value

The rules engine ([.mcp/testcases_rules.md](.mcp/testcases_rules.md)) is **100% tool-independent**. It enforces:

- Boundary value analysis (N-1, N, N+1)
- Equivalence partitioning
- Threshold testing (just-below, at-limit, just-above)
- Consolidation of equivalent flows into single test cases
- Positive/negative separation
- Consistent formatting and anti-pattern detection
- Non-functional test coverage (security, performance, usability)
- Post-generation redundancy checks

These are universal QA practices that produce high-quality test cases regardless of which TCM tool stores them.

---

## Customization

### Product Context

Edit `.mcp/project_context.md` to describe your product. The agent loads this automatically and uses it to:

- Choose domain-appropriate terminology in test case titles
- Set relevant preconditions
- Understand feature scope for coverage decisions

### Rules Engine

The rules in `.mcp/testcases_rules.md` are designed as universal QA best practices. You can customize them for your team by:

- Adjusting the title format (currently enforces "Verify that..." prefix)
- Modifying the consolidation rules
- Adding team-specific anti-patterns
- Changing the description field behavior

### Model Recommendations

Based on testing, the best results are produced using:

1. **Claude Opus 4.6** — Superior reasoning and rule adherence
2. **Claude Sonnet 4.5** — Strong second choice

---

## Best Practices

- **Input quality drives output quality** — The more detailed your requirement or user story, the better the generated test cases
- **Break large features into focused chunks** — Target each functionality individually rather than feeding an entire epic at once
- **Human review is always required** — Test cases are AI-generated and should be reviewed before being considered final. Use the Allow/Skip cards for this
- **Provide sufficient context** — If your test cases involve a feature not covered by `project_context.md`, supplement your input with additional details

---

## License

This project is licensed under the [MIT License](LICENSE).
