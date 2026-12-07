# Launchpad Architecture Diagrams

This directory contains interactive architecture diagrams for Launchpad, hosted on GitHub Pages.

## Viewing the Diagrams

Visit the GitHub Pages site: `https://<username>.github.io/<repository-name>/`

Or open the diagrams directly:
- [Launchpad Code Infrastructure](diagrams/launchpad-architecture.html)
- [Operational Architecture](diagrams/launchpad-ops-architecture.html)
- [Service Boundaries](diagrams/launchpad-services-boundaries.html)
- [Build System Architecture](diagrams/launchpad-build-system.html)
- [Git Repository Permissions](diagrams/launchpad-git-permissions.html)

## Diagram Features

Each diagram is an interactive HTML file with:
- **Pan & Zoom**: Navigate through the architecture
- **Dark/Light Themes**: Toggle between themes
- **Click to Focus**: Click on components for detailed information
- **Export**: Download as PNG, SVG, or WebM video
- **Search**: Find components by name

## Regenerating Diagrams

The diagrams are generated using Archify. To regenerate them:

```bash
# Install Archify skill
unzip archify.zip -d ~/.config/opencode/skills/

# Generate diagram (example)
node ~/.config/opencode/skills/archify/bin/archify.mjs finalize architecture \
  source.json output.html --quality standard --json
```

## Diagram Sources

The JSON source files for each diagram are stored in `.archify/` directories:
- `.archify/architecture-launchpad-20261206-143000/launchpad-architecture.json`
- `.archify/architecture-launchpad-ops-20261206-144000/launchpad-ops-architecture.json`
- `.archify/launchpad-services-deps-20261206-150000/services-dependencies.json`
- `.archify/launchpad-build-system-20261206-151500/build-system.json`
- `.archify/launchpad-git-permissions-20261207-150000/git-permissions.json`

## Architecture Overview

Launchpad is Canonical's collaboration and code-hosting platform:

- **Web Application**: WSGI/Gunicorn-based Python 3 application
- **Domains**: Registry, Bugs, Code Hosting, Translations, Soyuz
- **Services Layer**: Database, config, mail, job queue, librarian
- **Deployment**: Juju charms orchestrated by Mojo
- **Build Farm**: buildd-manager supervising launchpad-buildd workers

## License

The diagrams are generated from the Launchpad codebase, which is licensed under AGPLv3.
