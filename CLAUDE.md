# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

VS Code extension that copies file paths with line numbers to clipboard. Supports custom separators and both relative/absolute paths.

## Build Commands

```bash
npm run compile    # Build TypeScript to out/
npm run watch      # Watch mode for development
npm run lint       # Run ESLint on src/
npm run test       # Run tests (requires VS Code test framework)
npm run clean      # Remove out/ directory
```

## Architecture

The extension uses Strategy and Decorator patterns for configurable path formatting:

- **extension.ts** - Entry point; registers 4 commands (`qishan233.copy.*`)
- **facade.ts** - `DoCopy()` orchestrates copy operations; `ConcreteCopyCommand` implements the Command interface
- **resolver_decorator.ts** - Decorator pattern for URI resolution:
  - `UriResolver` - Base resolver for file paths
  - `RelativeUriResolver` / `AbsoluteUriResolver` - Decorators that transform paths
  - `LineInfoMaker` - Extracts line numbers from editor selections
- **symbol_strategy.ts** - Strategy pattern for separator/connector symbols (reads from VS Code settings)
- **const.ts** - Default symbol values

## Configuration Namespace

Settings use `copyPathWithLineNumber.*` namespace:
- `selection.separator` - Between multiple selections (comma/space/semicolon)
- `range.connector` - Between line range start/end (tilde/dash)
- `path.separator` - Path separator (system/slash/backslash)
- `show.message` - Show clipboard confirmation

## Commands

| Command | Context |
|---------|---------|
| `qishan233.copy.relative.path` | Explorer, Tab Title, Editor |
| `qishan233.copy.absolute.path` | Explorer, Tab Title, Editor |
| `qishan233.copy.relative.path.line` | Editor only |
| `qishan233.copy.absolute.path.line` | Editor only |
