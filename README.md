# Commons Sprint Kit

Contributor tooling for [Salesforce.org Open Source Commons](https://www.salesforce.org/open-source-commons/) sprint projects, for the period after Metecho.

Metecho created your task branch, built a configured scratch org from the project's own CumulusCI flows, listed your org changes as checkboxes, and pointed the pull request at the sprint branch. The product is frozen and there is no hosted replacement, so contributors work locally — and the conventions Metecho held invisibly now have to be written down. That is what this is.

Nothing here is specific to one project. Both skills discover the repository, the sprint branch, the Dev Hub, and the CumulusCI flows from wherever they run.

## Skills

**`metecho-local`** — the contribution loop:

- A doctor pass that probes the local toolchain, reports what is present and what is missing, and asks before installing anything or writing config.
- Start a task: branch from the discovered sprint branch, build a `dev_org`, baseline source tracking.
- Save work: `list_changes` before `retrieve_changes`, with every component accounted for rather than silently dropped.
- Submit: pull request based on the sprint branch, and a check that the commit email resolves to a GitHub account so the CLA bot does not park it.
- Review: a clean `qa_org` from the contributor's branch, including what `config_qa` does not assign that `config_dev` does.

**`agents-md`** — derives a project's `AGENTS.md` from its metadata rather than its documentation, on the rule that every count in the file traces to a command run while writing it. Includes the step most repos miss: Claude Code reads `CLAUDE.md`, so an `AGENTS.md` alone is invisible to it.

## Install

As a Claude Code plugin:

```
/plugin marketplace add orlybg/commons-sprint-kit
```

```
/plugin install commons-sprint-kit@commons-sprints
```

Or copy either skill into your personal skills directory:

```
cp -r skills/metecho-local ~/.claude/skills/
```

A project can also vendor a skill into its own `.claude/skills/`, which makes it available to anyone who clones that repository with nothing to install. That trades a copy to maintain for zero onboarding friction — worth it for projects whose contributors are mostly admins rather than developers.

## Testing the loop without an org

`metecho-local` ships dry evals that assert its behaviour against generated fixtures — no scratch org, no Dev Hub slot, no remote:

```
./skills/metecho-local/evals/make-fixtures.sh
```

The fixtures include a repository whose live sprint branch carries a commit the default branch does not, so a branch cut from the wrong base is provable by ancestry, and a commit authored from an address GitHub cannot resolve. `evals/evals.json` holds the prompts and assertions.

## Known constraint this exists because of

CumulusCI 4.10 reads a scratch org's access token from `sf org display --json`, which Salesforce CLI 2.136 and later redact. Every `cci` command that touches an org currently needs a `SF_TEMP_SHOW_SECRETS=true` prefix, or the flow creates the org and then fails with `INVALID_AUTH_HEADER`, leaving an orphan consuming a Dev Hub slot. Tracked upstream as CumulusCI [#3987](https://github.com/SFDO-Tooling/CumulusCI/issues/3987) and [#3998](https://github.com/SFDO-Tooling/CumulusCI/issues/3998). Pass it as a command prefix rather than exporting it, so a bare `sf org display` against a production org keeps redacting the token.

When those issues close, the prefix comes out of both skills.

## License

BSD 3-Clause, matching the Commons projects this is meant to serve.
