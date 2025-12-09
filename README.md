# Cards Project

A Python project exploring card game implementation through test-first development.

## Purpose

This project is a collaboration between David Scott Bernstein and Claude, demonstrating how humans and AI can discover the nature of information through code, tests, and design.

## Current Focus

Building Gin Rummy as a way to explore:
- Card game domain modeling
- Test-driven development
- Pure domain model architecture
- Collaborative development patterns

## Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -e ".[dev]"

# Run tests
pytest
```

## Development Approach

We follow strict test-first development:
1. Write one failing test (RED)
2. Make it pass with simplest code (GREEN)
3. Refactor to improve design (REFACTOR)
4. Commit and repeat

See [knowledge-base/](knowledge-base/) for our development philosophy and practices.

## Project Structure

```
src/cards/        # Domain model and game logic
tests/            # Test suite
knowledge-base/   # Shared development knowledge and practices
```

---

Built with test-first development and pure domain model principles.
