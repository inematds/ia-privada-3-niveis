# Private AI in 3 Levels — your AI, on your machine, running all the time

[![Private AI in 3 Levels](guia/assets/banner-en.jpg)](https://inematds.github.io/ia-privada-3-niveis/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

A free INEMA kit for running an AI model that **doesn’t send anything outside**—and that you can use from your
phone, anywhere. It chooses the right model for your machine (regular or uncensored), measures its speed,
checks that the port is closed, and shows two ways to keep the AI running all the time: your home GPU through
Tailscale, or a small model on a VPS. Everything is measured for real, with the numbers in the guide.

## 📖 User guide

**https://inematds.github.io/ia-privada-3-niveis/guia/en/**

## The 3 levels

| Level | Where the model runs | What you pay | Where to find it |
|---|---|---|---|
| 1 · API | another company’s server | per use | kit [ia-sem-censura-defensiva](https://inematds.github.io/ia-sem-censura-defensiva/guia/en/) |
| 2 · Local | on your computer | electricity and disk space | [`kit/guias/2-local.md`](kit/guias/2-local.md) (in Portuguese) |
| 3 · Always on | home GPU through Tailscale (A) or a GPU-free VPS (B) | nothing (A) or the VPS (B) | [`kit/guias/3-sempre-ligada.md`](kit/guias/3-sempre-ligada.md) (in Portuguese) |
| + Voice | Jarvis Local with an uncensored brain | nothing | [`kit/guias/4-voz-jarvis.md`](kit/guias/4-voz-jarvis.md) (in Portuguese) |

Before anything else: [`kit/USO-RESPONSAVEL.md`](kit/USO-RESPONSAVEL.md) (in Portuguese) and the quadrant
([`kit/guias/1-quadrante.md`](kit/guias/1-quadrante.md)) (in Portuguese).

## How much it costs

The guide, the kit, and the AI that runs on your computer are free: you pay only for electricity, and there is no usage-based charge. If you want the AI on a rented server (VPS), there is a monthly fee: check the price on the official site. An AI subscription is only needed if you want an assistant to install everything for you.

- **🧠 AI:** Optional: an assistant like Claude Code or Codex follows the kit's prompts and installs everything. This uses up your plan's limit. You can do it by hand, without one.
- **⚙️ Software, no AI:** The Python scripts choose the model, measure speed, and check the port. Ollama runs the AI on your machine, with no per-word billing.
- **🔌 External service:** No paid APIs in the scripts. Tailscale, which connects your devices, is free for personal use. The Path B VPS is optional and has a monthly fee.

## What’s in the kit

This kit helps you have a private AI on your own computer, with the model that fits it, and use it from your phone without opening a port to the internet. Here’s what you get:

**The main pieces**

- **[Quadrant test](kit/scripts/quadrante.py)**: asks two questions, about confidentiality and refusals, and tells you whether your case calls for cloud or local AI, standard or uncensored.
- **[Model picker](kit/scripts/escolhe_modelo.py)**: reads your memory and disk and shows the best standard model and the best uncensored model that fit. It does not download anything on its own.
- **[Speed and port checker](kit/scripts/checa_local.py)**: asks the model a question, measures the speed, and warns you if the Ollama port is open to the network.
- **[3 prompts for your assistant](kit/prompts)**: guide your AI to install the model, use the one at home on other devices, or download a smaller one on a rented server.
- **[4 step-by-step guides](kit/guias)**: explain where to run the AI, how to install it, how to keep it always on, and how to talk to it by voice.

**What comes with it**

- **[Model list](kit/modelos.json)**: gathers 7 model sizes, each in a standard and an uncensored version, with the space it takes up and what it is good for.
- **[Responsible use rules (in Portuguese)](kit/USO-RESPONSAVEL.md)**: shows the precautions to take with the uncensored model and when it is better to stick with the standard one.
- **[Voice usage example](kit/config/jarvis-cerebros.exemplo.json)**: includes two ready-made templates to adapt and copy into the configuration of Jarvis Local, another free kit, for voice.
- **[Real measurements](kit/verificacao)**: keeps 7 tests run on a computer with a graphics card and on a rented server, with speed and response.
- **[Automated tests](kit/testes/test_kit.py)**: check, without internet, whether the model selection, the quadrant, and the port reading work as expected.

## The process, from start to finish

Who does what: 🧠 you in a session with the assistant · ⚙️ kit script · 🤖 agent/model.

| # | Step | Command / file | Who |
|---|---|---|---|
| 1 | Read the rules | [`kit/USO-RESPONSAVEL.md`](kit/USO-RESPONSAVEL.md) (in Portuguese) | 🧠 |
| 2 | Run the kit tests (offline) | `python3 -m unittest discover -s kit/testes -v` | ⚙️ |
| 3 | Choose the quadrant | `python3 kit/scripts/quadrante.py` | 🧠 + ⚙️ |
| 4 | Install Ollama | `curl -fsSL https://ollama.com/install.sh \| sh` (Linux) or installer (Mac/Windows) | 🧠 / 🤖 with [prompt 01](kit/prompts/01-instalar-e-escolher.md) (in Portuguese) |
| 5 | Choose a model for your machine | `python3 kit/scripts/escolhe_modelo.py` | ⚙️ |
| 6 | Download and measure | `ollama pull <modelo>` + `python3 kit/scripts/checa_local.py --modelo <modelo>` | ⚙️ |
| 7 | Check the port | `python3 kit/scripts/checa_local.py --so-porta` → `loopback` | ⚙️ |
| 8a | Always on through your home GPU | `tailscale serve --bg --tcp 11434 tcp://127.0.0.1:11434` ([prompt 02](kit/prompts/02-casa-pelo-tailscale.md)) (in Portuguese) | 🤖, checked by 🧠 |
| 8b | Always on with a GPU-free VPS | [prompt 03](kit/prompts/03-vps-sempre-ligada.md) (in Portuguese) | 🤖, checked by 🧠 |
| 9 | Measure from another device | `checa_local.py --base-url http://100.x.y.z:11434 --modelo <modelo>` | ⚙️ |
| 10 | Voice (optional) | brains from [`kit/config/jarvis-cerebros.exemplo.json`](kit/config/jarvis-cerebros.exemplo.json) in Jarvis Local | 🧠 |

## Requirements

Python 3.10+ (standard library only), Ollama, and—for level 3—a free Tailscale account. For path B, an Ubuntu VPS
with 8 GB of RAM or more.

## License

MIT — see [LICENSE](LICENSE).