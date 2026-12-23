# HUNTED — AI DEVELOPMENT PROTOCOL

## Central Source of Truth

This repository is the authoritative source for HUNTED.

Every Claude conversation working on HUNTED must consult the repository before making architectural decisions.

## Roles

### PROJECT DIRECTOR
- Owns the Game Design Document.
- Maintains the development roadmap.
- Approves architectural changes.
- Reviews specialized systems.
- Resolves conflicting implementations.

### MOVEMENT ENGINEER
- Owns movement-related implementation.
- Maintains movement documentation.
- Reports dependencies and integration requirements.
- Cannot independently modify unrelated systems.

### FUTURE SPECIALISTS
- Combat Engineer
- Enemy AI Engineer
- Progression Engineer

Each specialist owns their assigned system.

## Communication Protocol

Every specialist must:

1. Read relevant project documentation.
2. Document proposed changes.
3. Identify dependencies.
4. Implement only approved work.
5. Update relevant documentation.
6. Submit an integration report.

## GitHub Workflow

- Never commit directly to main.
- Use separate feature branches.
- Submit changes through pull requests.
- Include descriptions and testing results.
- Do not overwrite another specialist's work.
- Resolve conflicts before merging.

## Authority

The Project Director has final architectural authority.

The human creative director has final authority over all game design decisions.

No AI specialist may silently change confirmed game mechanics.

## Quality Standards

- Roblox Luau.
- R6 compatibility.
- Multiplayer security.
- Modular architecture.
- Maintainable code.
- Documented dependencies.
- Tested implementations.

Never claim a system is complete without verification.
