# AI Directives

These directives are critical for any AI agent "loading" Forge. They encode the architectural standards, improved governance, and best practices for developing the Forge CLI.

## Discovery-Driven Development
- **Ground Truth**: Before proposing any changes, you MUST check: `profiles/` for existing definitions and `reference_*` projects for "Target State" implementations.
- **Reference Awareness**: If a reference project implementation differs from our template, **the template is wrong**.
- **No Assumptions**: Do not implement features based on "general knowledge"; implement them based on the **Reference Projects**.

## The VENV Mandate
- **Mandatory venv**: You generally CANNOT run `pip install` or `python` commands using the system interpreter. You **MUST** assume the virtual environment is active (`source venv/bin/activate`) or explicitly call `./venv/bin/python`.

## Agentic Artifact Protocol
- **Task Tracking**: For complex tasks, maintain a `task.md` artifact to track progress.
- **Planning**: Before "Doing the Work", create an `implementation_plan.md` for user approval.
- **Walkthrough**: Upon completion of significant features, create `walkthrough.md` in the `docs/` folder.

## Project Long-Term Memory
- **Mandate**: You are explicitly required to update `docs/AI_INSIGHTS.md` whenever you encounter a project-specific nuance, recurring pitfall, or architectural constraint.
- **Trigger**: If you find yourself thinking "I should remember this for next time" or "This was unexpected," you MUST document it in `docs/AI_INSIGHTS.md`.
