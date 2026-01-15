---
name: flowcode-project
description: Provides Claude with FlowCode project status, architectural decisions, current development phase, design principles, and milestones. Use when working on FlowCode development, making design decisions, tracking progress, or understanding project context. Essential for anyone collaborating on FlowCode.
license: MIT
---

# FlowCode Project Context

This skill provides complete context about the FlowCode visual programming project.

## Quick Reference

**Phase:** Foundation & Proof of Concept  
**Current:** Building skills, setting up Git, DIA XML parser next  
**Status File:** `~/flowcode-project.md` (read for detailed status)  
**White Paper:** `~/flowcode/docs/whitepaper/` (architecture & vision)

## When to Use This Skill

- Working on FlowCode features
- Making architectural decisions
- Understanding design trade-offs
- Tracking what's done vs what's next
- Collaborating with others on the project
- Explaining FlowCode to potential contributors

## Core Information

### Project Status File

Location: `/home/stevo/flowcode-project.md`

This file contains:
- Current development phase
- Completed milestones
- Active work in progress
- Design decisions and rationale
- Architecture overview
- Next steps and blockers
- Important chat/conversation references

### Architecture Principles

**Documentation-First:**
- Flowcharts ARE the documentation AND the code
- No code-documentation drift
- Visual design translates directly to execution

**Transparency & Auditability:**
- All generated code visible
- AI assistance is explainable
- No black boxes
- Verifiable compilation

**Accessibility:**
- Target non-programmers
- Progressive complexity (start simple, grow advanced)
- Multiple learning paths
- Contextual AI help

**AI Integration:**
- Help system (contextual assistance)
- Code generation (flowchart → code)
- Immune system (testing, profiling, security)
- But always transparent and auditable

## Usage Examples

**Example 1: Design decision**
```
User: "Should we support loops in the first version?"
Claude: [reads flowcode-project.md]
"We're starting with IF statements only for proof-of-concept. Loops are phase 2."
```

**Example 2: Progress check**
```
User: "What's left before we can do the parser?"
Claude: [reads flowcode-project.md]
"Skills ✓, Git setup next, then parser. You're almost there!"
```

**Example 3: Collaboration context**
```
New Contributor: "Where should I start?"
Claude: [reads flowcode-project.md]
"Check the white paper in docs/whitepaper/ for vision, then flowcode-project.md for current status."
```

## Project Structure

```
flowcode/
├── docs/              # Documentation
│   ├── whitepaper/    # Vision & architecture
│   ├── notes/         # Working thoughts
│   └── references/    # Research & chat links
├── skills/            # Claude context skills
├── proof-of-concept/  # Experimental code
│   ├── dia-xml-parser/  # DIA → Python
│   └── examples/      # Sample flowcharts
└── src/               # Future: Real FlowCode
```

## Development Phases

**Phase 1: Foundation** (Current)
- Directory structure ✓
- Skills system ✓
- Git workflow (next)
- DIA XML parser (next)

**Phase 2: Proof of Concept**
- IF statements working
- Generate Python from flowcharts
- Validate the architecture
- Document learnings

**Phase 3: Expansion**
- Loops, functions, variables
- Multi-language support
- Custom visual IDE
- AI help system

**Phase 4: Polish**
- Immune system (testing/security)
- Performance optimization
- Documentation completion
- Release preparation

## Design Trade-offs

**Transparency vs Convenience:**
- Always choose transparency
- Generated code must be readable
- Users should understand what's happening

**Simplicity vs Power:**
- Start simple (IF only!)
- Add power incrementally
- Don't overwhelm beginners
- But don't create permanent ceilings

**Visual vs Textual:**
- Visual is primary interface
- But generated text must be clear
- Bridge between visual and text thinking

## Related Projects

**GNU World Order:**
- Blockchain democracy tools
- Ethereum contract editing via FlowCode
- Transparent governance
- Related but separate codebase

## Related Skills

- `system-context` - Development environment
- `personal-context` - Why FlowCode matters
- `networking` - Collaboration & community
