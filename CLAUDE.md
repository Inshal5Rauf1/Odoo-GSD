# odoo-gsd -- Odoo ERP Module Orchestrator

An orchestration system built on Claude Code for generating, validating, and shipping cross-module-consistent Odoo ERP modules.

## Architecture

### Core Value
Cross-module coherence: every generated Odoo module must be referentially consistent with all other modules in the project (model references, security rules, menu hierarchies, view inheritance).

### Module Lifecycle
```
planned -> spec_approved -> generated -> checked -> shipped
```
Modules progress through these states sequentially. Only one module generates at a time (the odoo-gen belt needs exclusive Docker access).

### State Files (.planning/)
| File | Purpose |
|------|---------|
| `config.json` | Profile, workflow toggles, branching strategy |
| `STATE.md` | Current position, decisions, blockers, session continuity |
| `ROADMAP.md` | Phase definitions, plan progress tables |
| `PROJECT.md` | Core value, key decisions, project identity |
| `REQUIREMENTS.md` | Requirement traceability with completion status |
| `model_registry.json` | Central registry of all Odoo models across modules (future) |
| `module_status.json` | Per-module lifecycle state tracking (future) |

### CLI Tool
```bash
node odoo-gsd/bin/odoo-gsd-tools.cjs <command> [args] [--raw] [--cwd <path>]
```

Key commands: `state`, `resolve-model`, `find-phase`, `commit`, `verify-summary`, `roadmap`, `requirements`, `phase`, `validate`, `init`, `frontmatter`, `template`, `scaffold`, `progress`.

### Directory Structure
```
odoo-gsd/
  bin/
    odoo-gsd-tools.cjs    # CLI entry point
    install.js             # Claude-Code-only installer
    lib/                   # CJS modules (core, state, phase, config, etc.)
  workflows/               # Workflow definitions (execute-plan, plan-phase, etc.)
  references/              # Reference docs (checkpoints, git integration, etc.)
  templates/               # Document templates (summary, plan, project, etc.)
commands/odoo-gsd/         # Slash commands (/odoo-gsd:*)
agents/                    # Agent definitions (odoo-gsd-*.md)
hooks/                     # Hook scripts (odoo-gsd-*.js)
tests/                     # Test suite (*.test.cjs)
```

## Command Reference

All commands use the `/odoo-gsd:` prefix:

| Command | Purpose |
|---------|---------|
| `/odoo-gsd:new-project` | Initialize a new odoo-gsd project |
| `/odoo-gsd:research-phase` | Research a phase before planning |
| `/odoo-gsd:plan-phase` | Create plans for a phase |
| `/odoo-gsd:execute-phase` | Execute plans in a phase |
| `/odoo-gsd:verify-work` | Verify completed work |
| `/odoo-gsd:validate-phase` | Validate phase consistency |
| `/odoo-gsd:progress` | Show project progress |
| `/odoo-gsd:quick` | Quick single-task execution |
| `/odoo-gsd:health` | Check project health |
| `/odoo-gsd:help` | Show all available commands |

## Rules

1. **Sequential generation only** -- one module at a time through the belt
2. **All state changes through CLI subcommands** -- never edit STATE.md or config.json manually
3. **Atomic writes for JSON state** -- write complete files, never partial updates
4. **Immutable data patterns** -- create new objects, never mutate existing
5. **CJS module format** -- all lib modules use CommonJS (require/module.exports)
6. **Zero npm runtime dependencies** -- only Node.js built-ins at runtime

## Development

### Running Tests
```bash
npm test                    # Run all tests
npm run test:coverage       # Run with coverage (80%+ required)
```

### Test Structure
- Tests are in `tests/*.test.cjs`
- Test helpers in `tests/helpers.cjs`
- `TOOLS_PATH` points to `odoo-gsd/bin/odoo-gsd-tools.cjs`
- Tests create temp directories, never modify the real project

### Code Quality
- Functions under 50 lines
- Files under 800 lines
- No deep nesting (max 4 levels)
- No hardcoded secrets
- Proper error handling at every level
