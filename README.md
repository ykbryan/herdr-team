# herdr-team

Bryan's standard agent team for [herdr](https://herdr.dev): one command builds the same seven agents for any project, across the Mac and the herdr VMs, and briefs each one with its role.

| Agent | Machine | Tool | Job |
| --- | --- | --- | --- |
| orchestrator | local (Mac) | Claude, Sonnet | Hands out tasks, tracks CI, merges, reports |
| browser-check | local (Mac) | Claude, Opus, Chrome | Visual check of main after each merge |
| reviewer | fusionwork-dev | Claude, Opus | Reviews PRs, CI and devops |
| architect | fusionwork-dev | Codex, gpt-6.2-astra xhigh | Plans |
| implementer | fusionwork-dev | Codex, gpt-6.2-sol high | Opens and fixes PRs |
| qa | fusionwork-dev | Claude, Opus | Tests PRs |
| writer | bryanchua-dev | Codex, gpt-6-luna high | Docs, and second implementer |

Change the team in `team.conf`. Change what each agent does in `roles/`.

## How it works

Everything runs from the Mac. The script reaches the VMs with `herdr --machine <label>`, so the VMs don't need this repo. For each project it:

1. creates a workspace labelled with the project name on each machine, in `<repo root>/<project>`
2. splits panes for that machine's agents
3. starts each agent as `<project>-<role>` (for example `ai-gateway-reviewer`)
4. sends each agent `roles/_team.md`, its own role file, and the team roster

Agents get their role as a message, so editing a role file doesn't change running agents by itself. Run `refresh` to send the new version to every idle agent; busy agents are skipped and listed so you can run it again later.

## Setup (on the Mac)

```bash
brew install jq                      # if you don't have it
git clone git@github.com:ykbryan/herdr-team.git ~/Git/herdr-team
herdr machine list                   # check the VM labels match team.conf
herdr plugin link ~/Git/herdr-team   # optional: adds the plugin actions
```

Check before the first run:

- the machine labels in `team.conf` match `herdr machine list` exactly
- `@root` points at where each machine keeps its repos, and the project folder exists on every machine in the team
- the model and effort flags in `team.conf` match `claude --help` / `codex --help` on each machine

## Use

```bash
~/Git/herdr-team/bin/herdr-team new ai-gateway --dry-run   # print the herdr commands only
~/Git/herdr-team/bin/herdr-team new ai-gateway             # build the team
~/Git/herdr-team/bin/herdr-team list                       # every team agent and its state
~/Git/herdr-team/bin/herdr-team refresh                    # send updated roles to idle agents
~/Git/herdr-team/bin/herdr-team brief ai-gateway reviewer  # resend one agent's full briefing
```

If an agent stops at a startup prompt (folder trust, sign-in), `new` lists it. Clear the prompt in its pane, then run `brief <project> <role>`.

With the plugin linked:

```bash
herdr plugin action invoke ykbryan.team.new       # uses the current workspace's label as the project name
herdr plugin action invoke ykbryan.team.refresh
```

You can bind either action to a key with a `[[keys.command]]` entry of `type = "plugin_action"` in `~/.config/herdr/config.toml`.

## Changing roles

1. Edit `roles/<role>.md` (or `roles/_team.md` for rules every agent follows).
2. Commit and push.
3. Pull on the Mac and run `herdr-team refresh`.

New teams always get the current files.

## Notes

- Agent names must be unique on each herdr server and at most 32 characters, so keep project names short. Two teams for the same project on the same machine would clash.
- The script never closes workspaces, panes or agents.
- Teams are recorded in `~/.local/state/herdr-team/teams.txt`, shared by the CLI and the plugin, so `refresh` and `list` know them.
- Not yet run against a live herdr: the first real run should be `new <project> --dry-run`, then a test project.
