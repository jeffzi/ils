# ils

`ils` (Instrument Landing System) lands a change on GitHub in fixed, checked steps. It starts a
branch, pushes it and opens its pull request, waits for the checks, squash-merges it, and tags a
release. It is built for the large language model (LLM) agents that do this work for you.

An agent lands code the way its instructions describe, and it skips or paraphrases instructions
written as prose. The result is a merge while a check is red, a push to the default branch, a
force push over someone else's commits, or a stale run reported as green. `ils` moves the steps that
must not fail out of the prose and into a binary. Each command checks its preconditions first and
refuses, with a reason, what must not happen. Each ends with an exit code, and with a `Next:` line
whenever a step follows; an agent can act on either without reading the rest. A guard refuses the
destructive `git` commands before they run.

Everything `ils` does, you could do by hand with `git` and `gh`: it adds the order and the
refusals. [VISION.md](VISION.md) ranks the principles behind these choices.

- [Example](#example)
- [Commands](#commands)
- [The flow](#the-flow)
- [Typical workflows](#typical-workflows)
- [The guard](#the-guard)
- [Install](#install)
- [Set up](#set-up)
- [Reference](#reference)
- [Contributing](#contributing)
- [License](#license)

## Example

<!-- The output below is verbatim and a terminal soft-wraps it, so its lines stay whole. -->
<!-- markdownlint-disable MD013 -->

```console
$ ils push
Pushed tidy-readme at 4f2a9c1
Opened pull request #12 against main, titled tidy-readme with no body: https://github.com/you/repo/pull/12
Checks for 4f2a9c1: 3 passed
Next: write the pull request's title and body as the squash commit's message with `gh pr edit --repo github.com/you/repo 12 --title … --body …`, then run ils merge
```

<!-- markdownlint-enable MD013 -->

The `Next:` line names the step that follows: here, writing the squash commit's message, then
`ils merge`.

## Commands

```bash
ils branch <name>     # start a branch from origin's default branch
ils push              # push the branch, open its pull request, wait for the checks
ils merge             # squash-merge the pull request once its checks are green
ils status            # where the checkout stands, and what to run next
ils release <X.Y.Z>   # tag the release commit once its checks are green, then publish it
ils init claude       # install the skills and wire the guard into Claude Code
```

[`ils branch <name>`](docs/reference.md#ils-branch) creates the branch at origin's default branch
and switches to it, carrying your uncommitted changes along. New work never starts from a stale
local default branch, or from another work branch whose commits would ride along into the new pull
request. While the local default branch holds commits origin lacks, it refuses, lists them, and
names the one command that moves them to a branch of their own. `ils push` and `ils merge` refuse
the same way. `ils` never moves those commits itself.

[`ils push`](docs/reference.md#ils-push) pushes the branch by name, never with a force flag, opens
its pull request on the first push, and waits for the checks of the pushed commit. It refuses,
among others, the default branch, changes to tracked files, a branch behind or diverged from its
copy on origin, and a branch that already merged.
[What push refuses](docs/reference.md#what-push-refuses) lists every refusal. A red check, a
conflict, or a required check that never ran ends at exit 5, never as green.

[`ils merge`](docs/reference.md#ils-merge) squash-merges the pull request with its title and body
as the commit message, deletes the branch, and leaves the checkout on origin's default branch. It
never pushes and has no `--force`. It refuses, among others, a red or missing check, a draft, and a
review still required. It also refuses a commit not yet on the pull request, and a title that is not
a conventional commit subject. [What merge refuses](docs/reference.md#what-merge-refuses) lists
every refusal. After a merge done on the web, it finishes the local steps.

[`ils status`](docs/reference.md#ils-status) says where the checkout stands and what to run next.
It fetches from origin and writes nothing of yours.

[`ils release <X.Y.Z>`](docs/reference.md#ils-release) finds the commit `chore: release v<X.Y.Z>`
on origin's default branch, waits for its checks, tags it, and pushes the tag. It then creates the
GitHub release from that version's section of `CHANGELOG.md`. It refuses, among others, a version
that is not above every version tag on origin, a missing changelog section, and a failed check.
[What release refuses](docs/reference.md#what-release-refuses) lists every refusal.

[`ils init claude`](docs/reference.md#ils-init) installs the agent skills that ship inside the
binary and adds the guard's hook and the flow's permission rules to Claude Code's settings. It
writes them under your home directory or, with `--project`, in the repository.
[Use with Claude Code](#use-with-claude-code) walks through it.

Each of these commands takes `--json` for JavaScript Object Notation (JSON) output, `-d` for a trace
of each `git` and `gh` call, and `--help`. [Flags](docs/reference.md#flags) lists them all, and
[Exit codes](docs/reference.md#exit-codes) lists what each exit means.

## The flow

| Step | What happens                                                                      | Command               | Who runs it                                     |
| ---- | --------------------------------------------------------------------------------- | --------------------- | ----------------------------------------------- |
| 1    | Start a branch from origin's default branch                                       | `ils branch <name>`   | the agent                                       |
| 2    | Commit                                                                            | `git commit`          | the agent                                       |
| 3    | Push, open the pull request, wait for the checks; again until green               | `ils push`            | the agent, on your word on a private repository |
| 4    | Write the pull request's title and body, which become the squash commit's message | `gh pr edit`          | agent or you                                    |
| 5    | Squash-merge the pull request and delete the branch                               | `ils merge`           | you                                             |
| 6    | Tag and publish a release, when you want one                                      | `ils release <X.Y.Z>` | you                                             |

The agent runs steps 1 to 4 on its own, except the push on a private repository. The worst a push
leaves behind is a pull request with red checks, so on a public repository the agent pushes at the
end of each request. On a private one it commits each request and pushes when you say so, since
each push starts continuous integration (CI) runs that spend your GitHub Actions minutes. There,
the guard asks you before every `ils push` and `ils push --wait`. The merge and the release change
what other people see, so
they wait for your word.
[Use with Claude Code](#use-with-claude-code) shows how to make Claude Code ask you before each.

## Typical workflows

**One change, start to finish.** `ils branch fix-typo`, edit, `git commit`, then `ils push` until
it is green. Write the title and body with the `gh pr edit` command `Next:` prints, then
`ils merge`.

**CI is red.** `ils push` exits 5 and prints the failing check, its web address (URL), and the end
of its log. Fix the cause on the same branch, commit, and run `ils push` again. For a
conflict, or a branch behind the default branch, merge the default branch into the branch,
resolve, commit, and run `ils push` again.

**A follow-up change.** When the first pull request has merged, start the next with
`ils branch <name>`: the default branch already holds the first change. While the first pull
request is still open, the agent asks you where a request outside it lands:

- **A new branch from the default branch:** one more pull request, and one more CI run.
- **The open branch:** `ils push` updates the same pull request. The squash merge folds both
  changes into one commit, and you or the agent write its title and body once, at merge time, for
  the whole branch.

**A run was killed, or you acted on the web.** Run the same command again. `ils push`
pushes nothing new and waits for the same commit's checks. `ils merge` finishes the local steps of
a merge made on the web. `ils release` finishes a release whose tag push or GitHub release failed.

**Cutting a release.** Releases are optional: `ils branch`, `ils push`, and `ils merge` never read
a version, a tag, or a changelog. To release 1.2.0, land a commit titled `chore: release v1.2.0`
through `ils branch`, `ils push`, and `ils merge`. The commit bumps the version and adds the
`## [1.2.0]` section to `CHANGELOG.md`. Then run `ils release 1.2.0`. It reads the release from
origin whatever is checked out, and finds the release commit on origin's default branch even after
later merges. The `write-release` skill (see [Use with Claude Code](#use-with-claude-code))
prepares that commit.

## The guard

The guard judges a shell command before an agent runs it, and answers allow, refuse, or ask. It
refuses `git` operations that destroy work or skip the hooks, and every `git push`. It also refuses
commits on the default branch of every GitHub repository, protected or not, and `gh` calls that
land or publish a change without the checks of `ils`. It asks you before `ils merge`,
`ils release`, `gh pr merge`, and `gh release create`, and before `ils push` on a private
repository.

Three commands run the guard:

- [`ils guard`](docs/reference.md#ils-guard) judges a shell command as if it ran in a given
  directory, and prints the verdict and its reason.
- [`ils parse`](docs/reference.md#ils-parse) shows how the guard reads a command, with no verdict.
- [`ils hook claude`](docs/reference.md#ils-hook) is the Claude Code hook that `ils init` wires in:
  it judges each Bash call before Claude Code runs it.

[Use with Claude Code](#use-with-claude-code) sets it up.
[The guard](docs/reference.md#the-guard) in the reference lists every rule, and
[What the guard does not see](docs/reference.md#what-the-guard-does-not-see) lists what gets past
it.

## Install

### Requirements

To build:

- Go 1.27 or later.
- [Task](https://taskfile.dev), to install from a clone.

To run:

- [`git`](https://git-scm.com/downloads) 2.34.1 or later, on `PATH`.
- [`gh`](https://cli.github.com) 2.81.0 or later, installed and logged in to the host of `origin`
  (`gh auth login --hostname <host>`). `ils` owns no token and no login flow.
- A remote named `origin` on GitHub that you can push to and that is not a fork.

`ils` runs on macOS and Linux.

### Build the binary

With Go:

```bash
go install github.com/jeffzi/ils@latest
```

`@latest` installs the newest release. This README follows the main branch: for the changes under
Unreleased in [CHANGELOG.md](CHANGELOG.md), install with `go install github.com/jeffzi/ils@main`.

From a clone, `task install` builds the binary and copies it to the directory `go install` writes
to:

```bash
task install
```

## Set up

### Start a repository

`ils branch`, `ils push`, `ils merge`, and `ils release` need a remote named `origin`. Set one up
once, by hand:

1. Create the repository on GitHub and push to it:

   ```bash
   gh repo create --source . --push --private
   ```

   Use `--public` in place of `--private` to get rulesets on a free plan; see step 2.

2. Protect the default branch with a ruleset. Rulesets need a public repository or a paid GitHub
   plan; on a free private repository, skip this step. `ils` works either way.

   In the repository on GitHub, open Settings, then Rules, then Rulesets. Create a branch ruleset
   that targets the default branch with these rules:

   - require a pull request before merging, with squash as the only merge method;
   - require status checks to pass;
   - block force pushes.

   If your CI runs outside GitHub Actions, make the ruleset require its checks. Without that,
   `ils` treats the repository as having no CI. GitHub's guide to
   [creating rulesets for a repository](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)
   has the details.

   `ils merge` refuses a red merge on its own; the ruleset is what blocks one made by hand. A
   repository you share with a team needs the paid plan or must be public. Without the ruleset,
   nothing stops a teammate from pushing to the default branch or merging red. The gates of `ils`
   hold only for your own agent.

3. Make a squash merge from GitHub's web page use the pull request's title and body, as
   `ils merge` does. In Settings, then General, then Pull Requests, under "Allow squash merging",
   choose "Pull request title and description". GitHub's default fills the squash commit's message
   with the list of the branch's commits, so a merge from the web page drops the body your agent
   wrote. Every plan has this setting. The command below sets it too:

   ```bash
   gh api -X PATCH repos/<owner>/<repo> \
     -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY
   ```

### A slow pre-push hook

GitHub closes a Secure Shell (SSH) connection that has been idle for 6 minutes, and `git` keeps
origin's connection idle while your pre-push hook runs. `ils push` and the tag push of
`ils release` add an ssh keep-alive to the push when `git` runs its default ssh command and your
ssh config leaves `ServerAliveInterval` unset or at 0 for the host. If you set `GIT_SSH_COMMAND`,
`core.sshCommand`, or `GIT_SSH`, add the keep-alive to `~/.ssh/config` yourself:

```text
Host github.com
  ServerAliveInterval 60
```

### Use with Claude Code

`ils init claude` needs `ils` 0.6.0 or later. The guard's hook needs Claude Code 2.1.295 or later
to block a command when the hook cannot run.

Decide first where the setup goes. The setup under your home directory puts every repository you
open in Claude Code under this workflow: the guard refuses a commit on any GitHub default branch.
To leave a repository out, such as one where you commit to the default branch directly, skip the
home-directory setup. Instead, run `ils init claude --project` in each repository you want under
the workflow. It puts the skills and the settings in `.claude/` at the top level of the repository
you are in, for a setup you commit with the project.

With the binary installed, set up every repository with one command:

```bash
ils init claude
```

It installs the two agent skills that ship inside the binary into `~/.claude/skills/`: `ils`, which
runs the binary, and `write-release`, which prepares the release commit. It also adds the guard's
hook and the flow's permission rules to `~/.claude/settings.json`. The hook is a `PreToolUse` hook
on `Bash` that runs the `ils` skill's `hook.sh`. When you set `CLAUDE_CONFIG_DIR` to move Claude
Code's directory, both land in that directory instead.

The rules allow `ils branch` and `ils status`. They make Claude Code ask you before every
`ils merge`, `ils release`, `gh pr merge`, and `gh release create`. They deny `git push`. No rule
covers `ils push`: the guard answers `ils push` and `ils push --wait` itself, allowing them on a
public repository and asking you on a private one.

Your own settings stay. `ils init` replaces any earlier guard hook with its own, and running it
again changes nothing already in place. After you upgrade `ils`, run it again to update the skills
to the new binary's.
[ils init](docs/reference.md#ils-init) lists every step, the exact rules, and the same setup by
hand.

`ils` has no command that undoes the setup. To take it out of the home directory, delete
`~/.claude/skills/ils/` and `~/.claude/skills/write-release/`. Then remove from
`~/.claude/settings.json` the `PreToolUse` hook that runs `skills/ils/hook.sh`, and the rules
[Init by hand](docs/reference.md#init-by-hand) lists.

With the skills installed, `/ils status`, `/ils branch <name>`, `/ils push`, `/ils merge`, and
`/ils release <X.Y.Z>` run the binary and relay its output. The `ils` skill tells an agent how to
react to each exit code. The merge and the release stay the user's decision: the skill runs
`ils merge` and `ils release` only when you ask for them. Asked for a release, an agent uses
`write-release` to land the release commit through `ils branch`, `ils push`, and `ils merge`, then
tells you to run `ils release <X.Y.Z>`.

### Work with the guard in Claude Code

A missing or broken binary blocks every command. Reinstall it from Claude Code's prompt with a `!`
command, which skips the hook: `! go install github.com/jeffzi/ils@main`, or `! task install`
from a clone of `ils`.

The permission rules are the first layer and the guard the second. Add `deny` rules for the other
commands you never want run, such as `Bash(gh auth token *)`.

In a repository made with `gh repo create --source . --push`, run
`git remote set-head origin --auto` once, as a `!` command or outside the agent. The guard then
knows the default branch when origin cannot be reached.
[Pushes and the default branch](docs/reference.md#pushes-and-the-default-branch) has the details.

## Reference

[docs/reference.md](docs/reference.md) holds the details a caller looks up:

- [Commands](docs/reference.md#commands), each command's steps and flags, and the by-hand steps
  for `ils branch`, `ils push`, a red merge, `ils release`, and `ils init`;
- [Exit codes](docs/reference.md#exit-codes), and what to do after each;
- [Time limits](docs/reference.md#time-limits), how long each command waits for the checks;
- [Stopping a run](docs/reference.md#stopping-a-run) with Ctrl-C or SIGTERM;
- [Refusals](docs/reference.md#refusals), every precondition each command checks;
- [JSON output](docs/reference.md#json-output), the object `--json` prints and each command's
  payload;
- [The guard](docs/reference.md#the-guard): `ils guard`, `ils parse`, and `ils hook`, and every
  rule;
- [Terminal output](docs/reference.md#terminal-output): the spinner, step lines, color, and `-d`.

## Contributing

[VISION.md](VISION.md) states what `ils` is for and ranks the principles that decide what it takes
on. Read it before you propose a change.

The development tasks in `Taskfile.yml` need [Task](https://taskfile.dev),
[prek](https://github.com/j178/prek), and [dprint](https://dprint.dev/install/). `task --list`
shows them all. `task check` runs every pre-commit hook (format, lint, spelling) and `task test`
runs the tests; run both before pushing.

## License

[MIT](LICENSE)
