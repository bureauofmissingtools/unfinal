<!-- BEGIN bureauofmissingtools/.github/ORG-AGENTS.md -->
<!--
GitHub Actions syncs these instructions from bureauofmissingtools/.github/ORG-AGENTS.md
into participating repositories. For setup and manual updates, see
https://github.com/bureauofmissingtools/.github/blob/main/README.md
-->

# Bureau of Missing Tools engineering standards

## Organization accounts

- [Bureau of Missing Tools website](https://missingtools.dev)
- [GitHub organization](https://github.com/bureauofmissingtools)
- [Hugging Face organization](https://huggingface.co/missingtools)
- [Linear workspace](https://linear.app/missing-tools) · team `BUE`
- PyPI organization `missingtools` was requested. Confirm approval before using it for releases.

## Work tracking

- Use the initiative linked in the repository’s own instructions. Search for matching issues and projects before creating records. Track exploration separately from delivery commitments.
- Automatically update issue and project statuses, blockers and milestones as work progresses. On completion, record the outcome, date and links to relevant commits, pull requests or experiments. If Linear is unavailable, report what remains to sync.

## Engineering and interfaces

- Preserve strict type checks. Fix compiler and linter errors. Avoid suppressions and justify any necessary exception at the narrowest scope.
- Test behavior changes, including error paths and edge cases. Never weaken tests, coverage requirements or lint rules just to pass CI.
- Prefer event-driven updates for real-time progress and state changes. Restore current state on reconnect.
- Keep interfaces keyboard accessible, make focus visible and expose meaningful names, roles, values, states and actions to assistive technology. Check web layouts at phone and desktop widths.

## Performance and design

- Make the fastest correct implementation the default. Measure representative workloads before and after changes, including startup, repeated use and resource consumption. Verify correctness and coverage with the regression suite.
- Challenge existing architecture when it limits performance. Seriously evaluate a ground-up rewrite alongside incremental changes. Replace slower designs when measurements justify it. Keep compatibility layers only for a demonstrated need, and document breaking changes and migration steps.

## Infrastructure and releases

- Manage web infrastructure through OpenTofu. Run production plans, infrastructure changes and deployments only through the designated GitHub Actions workflows. Never run a production plan or apply locally, deploy directly with Wrangler or edit production through a dashboard.
- Keep credentials, infrastructure state and saved plans out of Git and logs.
- Before reporting deployment success, verify the deployed revision and live service. Where the workflow checks the plan and runs a follow-up plan, confirm the guard passed and no unexpected changes remain.
<!-- END bureauofmissingtools/.github/ORG-AGENTS.md -->

# Unfinal

Track work in the [Unfinal initiative](https://linear.app/missing-tools/initiative/unfinal-aafcc3b3f989) in Linear.

Anti-draft public live-writing tool for fighting perfectionism: if text exists, it is already out there.

## Product

Unfinal is a tiny writing space where each URL is a live document. Visitors can read in real time; authenticated writers can edit, all changes are public in real-time.

See `FEATURES.md` for the canonical concise list of product and internal features.

## Tech Stack

Elixir/Phoenix LiveView app with Phoenix PubSub, Clerk OAuth/OIDC auth stored in signed session cookies, `.env` config, and S3-compatible object storage for document persistence.

## Development rules

- Use precise types throughout the Elixir codebase, including at the boundaries of gradually typed code.
- Bare javascript is *strongly* discouraged. Use TypeScript instead wherever possible.
- Global CSS styles defined in `.css` files are strongly discouraged. Use tailwind wherever possible.

