# Agent Workspace

This repository collects reusable workspace configurations and guidelines for working with AI coding tools across projects.

## Configuration files

- `AGENTS.md` guides AI coding tools through engineering decisions, from understanding the user's workflow to defining module boundaries, managing state, and testing changes. It also covers workspace layout and Git practices.

## Usage

Place `AGENTS.md` at `<project>/AGENTS.md` in the outer workspace. The same-named child directory, `<project>/<project>/`, is the active Git checkout where you edit code and run tests.

If the workspace already has an `AGENTS.md`, merge the relevant sections. If your AI tool only reads instructions inside the checkout, provide the outer file explicitly.
