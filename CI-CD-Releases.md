# Releases & Installation

## Installation Methods

### Python Package (PyPI)

```bash
# Recommended: run without installing
uvx mcp-grid

# Or install globally
pip install mcp-grid

# Or install in a virtual environment
python -m venv .venv
source .venv/bin/activate
pip install mcp-grid
```

### VS Code Extension

```bash
# From .vsix file (download from Releases)
code --install-extension mcp-grid-studio.vsix

# From VS Code Marketplace (coming soon)
# Search "MCP Grid" in Extensions panel
```

### From GitHub Releases

Download the latest release from [Releases](https://github.com/IB-QA/MCPServerGridStudio/releases).

Each release includes:
- Python wheel (`.whl`)
- VS Code extension (`.vsix`)
- Source archive

---

## Updating

### Python Package

```bash
pip install --upgrade mcp-grid
```

### VS Code Extension

The extension checks for marketplace catalog updates hourly. Critical security patches may trigger an automatic update notification.

To update manually:
1. Download the latest `.vsix` from Releases
2. Run `code --install-extension mcp-grid-studio.vsix`

---

## Version Policy

MCP Grid Studio follows [Semantic Versioning](https://semver.org/):

- **Major** (X.0.0) -- Breaking changes to meta-tool interfaces
- **Minor** (0.X.0) -- New features, new tools, new adapters
- **Patch** (0.0.X) -- Bug fixes, security patches, performance improvements

Pre-release tags: `-alpha`, `-beta`, `-rc`

---

## Release Notes

See [Changelog](Changelog) for detailed release notes.
