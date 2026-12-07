<div align="center">

# @idaria/plugin-llm-anthropic

### Use Anthropic's Claude models for any agent in your idaria team.

A signed idaria plugin that adds Claude (Opus, Sonnet, Haiku) as a provider you pick on the admin Providers page. Declarative: no runtime code, the model catalog ships in the manifest.

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Built for idaria](https://img.shields.io/badge/built%20for-idaria-2496ED.svg)](https://github.com/byte5ai/idaria)
[![TypeScript](https://img.shields.io/badge/built%20with-TypeScript-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[**Main repo**](https://github.com/byte5ai/idaria) · [**Website**](https://idaria.ai) · [**Plugin hub**](https://hub.idaria.ai) · [**Models**](#models) · [**Install**](#install)

🇩🇪 Diese Anleitung gibt es auch [auf Deutsch](./README.de.md).

</div>

---

idaria is a self-hostable agentic OS: compose multi-agent teams from signed plugins, run them on your own machine, and get an auditable trail for every action. This plugin makes Anthropic one of the LLM providers those agents can run on. Main repo: [byte5ai/idaria](https://github.com/byte5ai/idaria).

## Models

| Model | Class |
| --- | --- |
| Claude Opus 5 | frontier |
| Claude Sonnet 5 | balanced |
| Claude Haiku 4.5 | fast |

Agents ask for a class (`fast`, `balanced`, `frontier`). idaria maps the class to the model, so an agent never hard-codes one.

## How it works in idaria

A model plugin (kind `model`); only the kernel's model gateway calls it. It is a declarative provider plugin, so it ships no runtime provider code. The idaria kernel reads the `llm_provider` block from `manifest.yaml` (id, base URL, models) when the plugin loads, before any agent activates, and registers it in the provider catalog. Claude speaks the native Anthropic Messages API, so idaria drives it through its built-in Anthropic adapter.

## Install

1. Install from the [plugin hub](https://hub.idaria.ai) in the idaria admin UI (Store, Upload), or drop the built ZIP in directly.
2. On the admin Providers page, paste your Anthropic API key. idaria stores it encrypted in the vault under `provider:anthropic/api_key`.
3. Assign Anthropic and a model to an agent: the orchestrator, a sub-agent, or the verifier.

## Configuration

| Setup field | Required | Default | Notes |
| --- | :---: | --- | --- |
| `anthropic_base_url` | no | `https://api.anthropic.com` | Point at an Anthropic-compatible gateway if you route through one. |

The key is set centrally on the Providers page, not per plugin, so the orchestrator reads it from the shared vault scope.

## Build from source

```bash
npm ci
npm run build   # tsc, emits dist/
npm test        # validates manifest.yaml against core's invariants
```

`npm ci` is the whole setup: the types come from `@idaria/plugin-api` on npm, pinned exactly in `devDependencies`. That version is also the lower bound of `compat.core` in `manifest.yaml`; `npm run package` fails if they differ, so raise both together. `@idaria/plugin-api` and `@idaria/llm-provider` are provided by the idaria host at runtime (optional peer deps).

## License

[MIT](LICENSE), byte5 GmbH
