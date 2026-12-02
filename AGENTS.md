# Agent instructions

Read `README.md` and `SECURITY.md`; preserve read-only defaults, explicit safety boundaries and existing skill contracts. Use the repository's documented test commands; do not make automated Git mutations more permissive.

## Engineering judgment and diminishing returns

- Start from the actual requirement, defect or evidenced risk. Prefer the simplest reliable solution and existing patterns. Treat working alternatives and stylistic preferences as optional, not defects.
- Before a nontrivial refactor, abstraction, dependency, fallback or extra safeguard, identify its concrete benefit, a simpler alternative (including no change), and its maintenance/regression cost. Do not reverse a previous agent's sound decision without new evidence.
- During audits/reviews, separate blocking defects and material risks from optional ideas. Fix or prioritize the former; do not manufacture findings or automatically implement every suggestion. Prefer focused, behavior-preserving changes and risk-proportionate tests.
- Stop when acceptance criteria and applicable quality gates are met and no material improvement remains. In the existing PR/handoff, briefly state why further work is unnecessary or defer justified follow-ups. A no-change review is a valid outcome.
- This is not permission to skip required tests, security, correctness, accessibility, data integrity, agreed architecture/debt work or approval gates. Autonomy includes deciding what not to change.
