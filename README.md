# Claire Novotny LLC Plugins

Choose a plugin for Codex or Claude Code. If your agent already handles the task, skip the extra install.

[Railyard and Roundhouse](https://railyard.express/) · [Installation guide](https://railyard.express/start/install/)

## Included Plugins

| Plugin and source | When to use it |
| --- | --- |
| [`railyard`](https://github.com/novotnyllc/railyard) | Give a change one owner for review, repairs and verification. Direct an AI product manager across milestones with [Manage](https://railyard.express/skills/manage/). Ask [Recommend](https://github.com/novotnyllc/railyard/tree/main/plugins/railyard/skills/recommend) for model and effort advice before starting. |
| [`roundhouse`](https://github.com/novotnyllc/roundhouse) | Check whether one computer can run a job. Compare installations, diagnose SSH access, or keep a fleet in sync. |
| [`agent-utilities`](https://github.com/novotnyllc/agent-utilities) | Use a single skill to audit installed skills, drive a browser, design a CLI, profile an app, compare chezmoi state, manage UniFi or diagnose OneDrive. |
| [`dotnet-artisan`](https://github.com/novotnyllc/dotnet-artisan) | Work with C#, ASP.NET, MAUI, Blazor and cloud-native .NET apps. |
| [`tart-xcode-runner`](https://github.com/novotnyllc/tart-xcode-runner) | Run isolated Xcode builds and XCUITests in reusable Tart macOS VMs. |

Each plugin installs independently. Start with Railyard to coordinate a change or with [Roundhouse alone](https://github.com/novotnyllc/roundhouse/blob/main/docs/guide.md#check-one-machine) to check one computer. You choose whether an agent may edit, publish, or run work on another computer.

Choose your client below. Add the marketplace once, then install only the plugin you want. To try another plugin, replace `railyard` with its name from the table.

## Install (Codex)

```bash
codex plugin marketplace add novotnyllc/marketplace
codex plugin add railyard@novotnyllc
codex plugin list --json
```

## Install (Claude Code)

```bash
claude plugin marketplace add novotnyllc/marketplace
claude plugin install railyard@novotnyllc
claude plugin list
```

## Try a Safe Read-Only Check

Check that the plugin is installed and enabled in the list. Open a fresh chat in your repository. Use the client’s permission settings to enforce read-only access.

With **Railyard** (use `/railyard:orchestrate` in Claude Code)

```text
$railyard:orchestrate Find this repository’s pull request checks.
Show the workflows and local commands. Flag anything that needs a service
or another machine. Read only. Do not edit files or run the checks.
```

Compare the answer with your workflow files. [Try this on a public checkout](https://railyard.express/start/). A list of checks gives you commands to run, without claiming a pass.

To list plugins in one client, use `codex plugin list --json` or `claude plugin list`. For an inventory across clients, try **[Roundhouse](https://railyard.express/roundhouse/)** on its own.

```text
Use Roundhouse to list the agent plugins on this machine only.
If you need a config, show me a proposal first.
Don't change settings, install anything or contact other hosts.
```

Compare the result with the plugin list above, or inspect the proposed configuration before saving it.

See [Examples](https://railyard.express/what-it-does/) and [Skills](https://railyard.express/skills/) for more detail.

## Marketplace Manifests

- [Codex catalog](.agents/plugins/marketplace.json) and [versions](.agents/plugins/plugin-versions.json)
- [Claude Code catalog](.claude-plugin/marketplace.json)

Plugins published to both manifests use the same repository and subdirectory path.

## License

MIT — see [LICENSE](LICENSE). This repository holds only catalog manifests and the repin script. Each listed plugin carries its own license, and any third-party notices live in that plugin's own repository.
