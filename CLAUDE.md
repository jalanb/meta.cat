# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a planning directory for adding Metacat capabilities to the existing Copycat implementation. Metacat extends Copycat by enabling the analogy-maker to observe and find analogies in its own analogy-making process - "meta-analogical reasoning".

**Current status:** Documentation/planning phase only. No Python code yet.

## Key Resources

- `metacat.pdf` - James Marshall's thesis describing Metacat architecture and extensions to Copycat
- The working Copycat implementation is at `../co.py.cat/` (see its CLAUDE.md for development commands)

## Goals

1. Upgrade the `co.py.cat` implementation to Python 3.13+
2. Add Metacat affordances (self-watching, meta-level perception) as described in the PDF

## Parent Project

The `copycats/` directory contains multiple clones of the Copycat repository:
- `__main__/` - main branch clone
- `co.py.cat/` - active development clone with existing CLAUDE.md
- `meta/` - this planning directory
