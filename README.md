# Engineering skills

71 skills for building backend, data science, ML and GenAI software with a coding agent, and the guides they use.

- Choose a skill: [skills/INDEX.md](skills/INDEX.md)
- Layout for a new service: [docs/SERVICE_LAYOUT.md](docs/SERVICE_LAYOUT.md)
- Delivery gates: [docs/END_TO_END_PROJECT_LIFECYCLE.md](docs/END_TO_END_PROJECT_LIFECYCLE.md)
- Testing and release policy: [docs/TESTING_AND_RELEASE_POLICY.md](docs/TESTING_AND_RELEASE_POLICY.md)
- Instructions for agents: [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md)

## Check the skills

```
python -m pip install -r skills/validation/requirements.txt
python skills/validation/end_to_end_skill_validator.py --repo-root .
python -m pytest -q skills/validation/test_end_to_end_skill_validator.py skills/tools/test_tools.py
```
