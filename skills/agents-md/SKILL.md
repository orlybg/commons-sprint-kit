---
name: agents-md
description: Derive a Salesforce project's AGENTS.md from its actual metadata rather than from its documentation. Use when a CumulusCI or SFDX repo has no agent instructions, when its architecture is undocumented, when an existing AGENTS.md has drifted from the code, or when onboarding notes need to become a file in the repo.
---

# agents-md

Community Salesforce projects rotate contributors every few months and rarely document their architecture, so each arrival re-derives the same map by opening every file. This turns that one-time derivation into a file the repo keeps.

The rule that makes the output trustworthy: **every count and every name in the file comes from a command run in this session.** Documentation, wikis, and READMEs in these repos are usually older than the metadata and disagree with it. Where they disagree, the metadata wins and the discrepancy is worth a line in the file.

## 1. Inventory the metadata

Run these from the repo root and keep the raw output — the numbers in the finished file must trace back to it.

```
ls force-app/main/default/objects
ls force-app/main/default/flows | wc -l
ls force-app/main/default/classes | grep '\.cls$'
ls force-app/main/default/permissionsets
ls force-app/main/default/triggers
cat sfdx-project.json
```

Separate the objects by suffix as you read them: `__c` custom objects, `__e` platform events, `__mdt` custom metadata types, and bare names, which are standard objects the project extends. Split the Apex list into production and test classes by suffix, and note which suffix form the project uses.

Done when every directory under `force-app/main/default/` has been listed, including the ones you did not expect to matter.

## 2. Read the CumulusCI configuration

`cumulusci.yml` is where a project's non-obvious behaviour lives, and it is short. Read all of it.

```
cat cumulusci.yml
cci flow list
cci flow info dev_org
cci flow info qa_org
```

Look for what the project *overrides* rather than what it inherits: a customized `config_dev` that assigns permission sets or deploys an extra directory means a `qa_org` built from the stock flow behaves differently, which is the kind of trap that costs a reviewer an afternoon. Note the project name and package name — they often differ from the repository name, which explains org and directory names that otherwise look unrelated.

Done when you can state, for each org config the project defines, what it gets that the others do not.

## 3. Find the inconsistencies

This is where contributor time actually goes, and none of it is in any README:

- **Naming that breaks its own convention** — a suffix or prefix in the wrong position, two components describing one operation under different names, an unfinished rename.
- **Near-duplicate components** — two permission sets, two record types, or two fields with transposed names, where only one is live.
- **Mixed conventions inside one directory** — test-class suffixes in two casings, or two field-naming styles.
- **Orphans** — a platform event with no subscriber, a flow marked obsolete that still ships, a constant that should be configuration.

Each one goes in the file as a trap with its consequence, not as a complaint. "Only `config_dev` assigns this permission set, so reviewers building a QA org land without access" tells the reader what to do; "the permission sets are messy" does not.

Done when every inconsistency you found is either written up with its consequence or discarded as harmless, deliberately.

## 4. Read the contribution conventions off the repo

```
git branch -r
gh pr list --state open --json number,baseRefName,createdAt
git log --format='%ae' -50 | sort -u
```

The base branch most open pull requests target is the live sprint branch. Stale bases on old pull requests tell you how long a review takes and whether branches get retired. Commit-author addresses that GitHub cannot resolve are why some pull requests never merge — worth stating as a convention rather than leaving each contributor to discover it.

## 5. Write the file

Structure it so a reader can stop early and still be helped: what the project is, how to get a working org, the architecture, the conventions that gate a merge, the traps, then the working rules for agents.

- **Lead with the trap that costs the most time**, not with the project description.
- **Name the thing, not the category** — component API names, not "several objects".
- **Label anything you could not verify** as a hypothesis, and say what would confirm it. Static reading is genuinely all you have on flow-heavy projects with no test coverage, which makes the labelling the whole discipline.
- **Say that agent use is contributor tooling**, separate from whatever the project's position is on AI as a product feature. Several Commons projects have taken an explicit position on the latter.
- Keep it a single file until it exceeds what a contributor will read in one sitting; only then split, and leave pointers behind.

Done when every number in the file traces to output from step 1 or 2, every trap in step 3 appears with its consequence, and any claim that survived from existing documentation without verification has either been checked or removed.

## 6. Make it reachable

Claude Code reads `CLAUDE.md`, not `AGENTS.md`. A repo that ships only `AGENTS.md` is invisible to it, which is the most common way this work gets wasted.

Add a `CLAUDE.md` containing `@AGENTS.md` and any Claude-specific notes below it. Prefer the import over a symlink in a public repo: symlinks need administrator rights on Windows, so an import keeps every contributor covered.

Done when both files exist and `AGENTS.md` is the only place the instructions live.
