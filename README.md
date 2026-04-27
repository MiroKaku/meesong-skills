# meesong-skills

A curated marketplace of assorted [Claude Code](https://docs.claude.com/en/docs/claude-code) skills for everyday development — coding guidelines, best practices, and more to come.

## Overview

This repository is published as a **Claude Code plugin marketplace** (see [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)). It currently ships a single plugin, `coding-guidelines`, which bundles multiple language-specific skills. The marketplace itself is intentionally open-ended — future plugins and skills on other topics (tooling, workflows, domain-specific practices, etc.) will be added here.

## Marketplace Layout

```
.
├── .claude-plugin/
│   └── marketplace.json          # Marketplace manifest
└── skills/
    ├── cpp-design-guidelines/    # Modern C++ (C++20/23/26) design & style
    └── python-best-practices/    # Modern Python (3.10+) patterns
```

## Plugins

### `coding-guidelines`

Coding guidelines and best practices. Bundles the following skills:

| Skill | Scope |
|-------|-------|
| [`cpp-design-guidelines`](skills/cpp-design-guidelines/SKILL.md) | C++20/23/26 — naming, type/member design, functional patterns (ranges, monadic chaining), no-throw error handling (`std::expected`/`std::optional`), RAII, modern ownership. |
| [`python-best-practices`](skills/python-best-practices/SKILL.md) | Python 3.10+ — type hints, dataclasses, error handling, async, Protocol vs ABC, repository/DI/UoW architecture, pytest (TDD, mocks, fakes, integration), FastAPI/Flask, Pydantic. |

## Installation

In Claude Code, add this repository as a marketplace and install the plugin:

```bash
# Add the marketplace
/plugin marketplace add MiroKaku/meesong-skills

# Install the bundled plugin
/plugin install coding-guidelines@meesong-skills
```

Once installed, the skills activate automatically when you ask Claude to write, review, or refactor code in the relevant languages.

## Recommended Skills

Other high-quality skill collections worth exploring alongside this marketplace:

- [skillsmp.com](https://skillsmp.com) — Community hub for discovering and sharing Claude skills and marketplaces.
- [anthropics/skills](https://github.com/anthropics/skills) — Official skills repository from Anthropic.
- [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) — Skills inspired by Andrej Karpathy's engineering style and teaching.
- [uditgoenka/autoresearch](https://github.com/uditgoenka/autoresearch) — Automated research workflow skills.
- [gmh5225/awesome-game-security](https://github.com/gmh5225/awesome-game-security) — Curated resources and skills for game security / reverse engineering.

## Contributing

New skills are welcome. Each skill should live under `skills/<skill-name>/` with a top-level `SKILL.md` following the standard frontmatter format (`name`, `description`). Reference material belongs in a sibling folder such as `references/` or `standards/`.

## License

Unless stated otherwise in a specific skill's directory, content in this repository is provided as-is for personal and team use. Add a `LICENSE` file to formalize the terms if you plan to distribute.
