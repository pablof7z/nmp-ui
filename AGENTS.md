# AGENTS.md

Every unit of work starts with a GitHub issue that explains the user-visible
consequence and links its parent epic when one exists. Work on an isolated
branch/worktree and land changes through a pull request.

## Architecture

- NMP is the only owner of event truth, relay routing, replacement/deletion,
  persistence, and acquisition evidence.
- Linked native primitives receive explicit semantic state. They never fetch.
- Source-installed components compose primitives and are ordinary app-owned
  source from installation onward.
- The Gallery imports the exact packages and registry sources delivered to
  applications. It must not contain private replicas.
- Components emit actions; applications own navigation and product policy.
- UI variants must represent materially different compositions or behavior,
  not padding-only skins marketed as separate components.

## Verification

- Run the focused package and CLI tests for every touched surface.
- Visually exercise native components in the running Gallery.
- Verify accessibility, Dynamic Type, dark mode, and reduced motion for every
  reusable primitive.
- Compilation alone is not proof that a component works.
