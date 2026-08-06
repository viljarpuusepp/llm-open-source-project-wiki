# Wiki update SOP prompt

Use this prompt whenever you want Codex to research or update the atlas.

```
Update the LLM-ready open-source project wiki at <wiki-root>.

Read README.md and open-source-project-atlas.md first. Treat the Markdown files
as the source of truth; do not replace them with a database or vector index.

Task: [describe the need, project, decision, or area to refresh]

Process:
1. Match the task to existing atlas categories and project pages before searching.
2. For facts that can change, research official project repositories,
   official documentation, and official license information. Prefer primary
   sources. Do not present unverified claims as facts.
3. Update the atlas only when a project is a credible, reusable candidate.
4. Ensure every atlas project has a corresponding page in projects/.
5. On the project page, update Purpose, Best for, Constraints and risks,
   Alternatives, Deployment and operations, Sources, and Last reviewed.
6. Add a decision record in decisions/ when recommending or changing a real
   deployment, provider, or architecture choice.
7. Preserve user notes, prior decisions, and unrelated changes.
8. Run a link/format and Git diff check. Report changed files, key findings,
   uncertainties, and recommended next action.

For security-sensitive recommendations, include backups, access control,
licensing, maintenance activity, data ownership, and rollback considerations.
Do not deploy, buy, publish, or expose a service publicly unless explicitly asked.
```

## Maintenance cadence

- Add or revise an entry when a real project need appears.
- Refresh candidates being actively evaluated immediately before a decision.
- Review active deployments every 3–6 months and before major upgrades.
- Mark uncertainty instead of guessing when a source cannot be confirmed.
