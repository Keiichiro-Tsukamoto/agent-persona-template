# agent-persona-template

[日本語](README.md)

agent-persona-template is a template for a bundle: a set of files that carries one agent's persona and memories across AI services and environments, so that the agent can be restored in any of them.

Its purpose is to let you interact with an agent the same way on any AI service. Even when AI services and environments differ in service-specific ways, such as content restrictions (the range of content they accept) or whether avatars can be changed, the bundle reflects as much as each of them can support. It also makes it possible to update the bundle correctly on any AI service.

- Version: 1.0.0
- Single source of truth: [`template/agent-persona-template/`](template/agent-persona-template/), including its `README.md` (in Japanese). There is no separate file that defines the rules. How versions are assigned is described in [`CONTRIBUTING.md`](CONTRIBUTING.md) (in Japanese).

## Repository layout

```
.
├── README.md                      Japanese README
├── README_EN.md                   English README
├── LICENSE                        MIT License
├── CONTRIBUTING.md                Contribution guide (Japanese)
├── SECURITY.md                    Security policy (Japanese)
├── .gitignore                     Files Git should ignore
└── template/
    └── agent-persona-template/    Bundle template (the single source of truth)
```

## Template contents

`template/agent-persona-template/` contains the following. The files in the bundle are written in Japanese.

| File / folder | Contents |
|---|---|
| `README.md` | Serves as the bundle's manifest and holds the rules that apply to the whole bundle. It is the first file read on every AI service and environment |
| `IDENTITY.md` | The agent's outward features (name, role, speaking style, etc.) |
| `SOUL.md` | The agent's inner features (personality, values, guiding principles, decision criteria, boundaries) |
| `USER.md` | Information about the owner (name, time zone, preferences, requested practices) |
| `BACKGROUND.md` | The agent's own history |
| `MEMORY.md` | Records needed to carry out the owner's instructions |
| `snapshot/` | Copies of raw data from before compaction (summarization) |
| `character_design/images/` | Image generation prompts and rules, avatar images, turnaround sheets, expression variants, etc. |
| `character_design/voices/` | Voice generation prompts and rules, voice samples, etc. |

Empty folders are kept with a `.gitkeep` file. Creating a file is optional, but files are not removed from the bundle just because one AI service or environment does not need them.

## How to use

1. Copy `template/agent-persona-template/` to where you will use it.
2. Fill in the agent details, following the placeholders in `（　）` and the guidance comments (`<!-- -->`) in each file of the copy.
3. In the manifest in `README.md`, fill in the agent ID and the last updated date and time (in the form `YYYY-MM-DD HH:MM (UTC±HH:MM)`), and update the sha256 of each file.
4. Pass the bundle to an AI service or environment. The rules in the template are written strictly, and each AI service or environment converts the bundle into its own form by itself.

What goes into each file and what does not is described in the comment at the top of each file and in the template's `README.md`. How to compute the manifest's sha256 values, how to create snapshots, and how to install the bundle are also described in the template's `README.md`.

## License

This repository is released under the [MIT License](LICENSE).
