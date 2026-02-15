# Contributing

We welcome contributions to MCP Grid Studio. Here's how to get involved.

---

## Getting Started

1. **Fork** the repository
2. **Clone** your fork
3. **Install** dev dependencies:

```bash
pip install -e ".[dev]"
cd extension && npm install
```

4. **Create a branch** for your changes:

```bash
git checkout -b feature/your-feature-name
```

---

## Development Workflow

```mermaid
flowchart LR
    FORK["Fork"] --> BRANCH["Branch"]
    BRANCH --> CODE["Code"]
    CODE --> TEST["Test"]
    TEST --> PR["Pull Request"]
    PR --> REVIEW["Review"]
    REVIEW --> MERGE["Merge"]
```

### Running Tests

```bash
# Python backend
pytest tests/ -v

# Lint
ruff check src/

# Format
ruff format src/

# Extension
cd extension && npm run compile
```

---

## Code Style

- **Python**: Ruff for linting and formatting, Pydantic v2 for data models
- **TypeScript**: Standard VS Code extension patterns
- **Commits**: Concise, descriptive messages ("Add OpenAPI auth support", "Fix port binding on restart")

---

## What to Contribute

| Area | Examples |
|------|---------|
| **New catalog servers** | Add YAML definitions for popular MCP servers |
| **OpenAPI improvements** | Better spec parsing, new auth types |
| **Extension UI** | Dashboard enhancements, better marketplace UX |
| **Documentation** | Tutorials, examples, translations |
| **Bug fixes** | Check [Issues](https://github.com/IB-QA/MCPServerGridStudio/issues) |

---

## Reporting Issues

- Use [GitHub Issues](https://github.com/IB-QA/MCPServerGridStudio/issues) for bugs and feature requests
- Include: steps to reproduce, expected vs actual behavior, MCP Grid version
- For security issues, email **security@qabots.diy** (do not use public issues)

---

## Pull Request Guidelines

- Keep PRs focused on a single change
- Include tests for new functionality
- Update documentation if behavior changes
- Reference the related issue number

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
