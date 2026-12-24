# IA privada em 3 níveis — sua IA, na sua máquina, ligada o tempo todo

[![IA privada em 3 níveis](guia/assets/banner.jpg)](https://inematds.github.io/ia-privada-3-niveis/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Kit gratuito do INEMA para ter um modelo de IA que **não manda nada para fora** — e que você pode usar do
celular, de qualquer lugar. Ele escolhe o modelo certo para a sua máquina (normal ou sem censura), mede a
velocidade, confere se a porta está fechada e mostra dois jeitos de deixar a IA sempre ligada: a placa de
vídeo de casa pelo Tailscale, ou um modelo pequeno numa VPS. Tudo medido de verdade, com os números no guia.

## 📖 Guia de uso

**https://inematds.github.io/ia-privada-3-niveis/guia/**

## Os 3 níveis

| Nível | Onde o modelo roda | O que você paga | Onde está |
|---|---|---|---|
| 1 · API | servidor de outra empresa | por uso | kit [ia-sem-censura-defensiva](https://inematds.github.io/ia-sem-censura-defensiva/guia/) |
| 2 · Local | no seu computador | luz e disco | [`kit/guias/2-local.md`](kit/guias/2-local.md) |
| 3 · Sempre ligada | GPU de casa pelo Tailscale (A) ou VPS sem GPU (B) | nada (A) ou a VPS (B) | [`kit/guias/3-sempre-ligada.md`](kit/guias/3-sempre-ligada.md) |
| + Voz | Jarvis Local com cérebro sem censura | nada | [`kit/guias/4-voz-jarvis.md`](kit/guias/4-voz-jarvis.md) |

Antes de tudo: [`kit/USO-RESPONSAVEL.md`](kit/USO-RESPONSAVEL.md) e o quadrante
([`kit/guias/1-quadrante.md`](kit/guias/1-quadrante.md)).

## Quanto custa

O guia, o kit e a IA que roda no seu computador são grátis: você paga só a luz e não há cobrança por uso. Se quiser a IA num servidor alugado (VPS), há mensalidade: confira o preço no site oficial. Assinatura de IA só se quiser um assistente instalando por você.

- **🧠 IA:** Opcional: um assistente como Claude Code ou Codex segue os prompts do kit e instala tudo. Isso gasta o limite do seu plano. Dá para fazer à mão, sem ele.
- **⚙️ Programa, sem IA:** Os scripts em Python escolhem o modelo, medem a velocidade e conferem a porta. O Ollama roda a IA na sua máquina, sem conta por palavra.
- **🔌 Serviço externo:** Nenhuma API paga nos scripts. O Tailscale, que liga seus aparelhos, é grátis para uso pessoal. A VPS do caminho B é opcional e tem mensalidade.

## O que vem no kit

Este kit serve para ter uma IA privada no seu computador, com o modelo que cabe nele, e usá-la do celular sem abrir porta na internet. Para isso, você recebe:

**As peças principais**

- **[Teste do quadrante](kit/scripts/quadrante.py)**: faz duas perguntas, sobre sigilo e recusa, e diz se o seu caso pede IA na nuvem ou local, normal ou sem censura.
- **[Escolhedor de modelo](kit/scripts/escolhe_modelo.py)**: lê a memória e o disco e mostra o melhor modelo normal e o melhor sem censura que cabem. Não baixa nada sozinho.
- **[Medidor de velocidade e porta](kit/scripts/checa_local.py)**: faz uma pergunta ao modelo, mede a velocidade e avisa se a porta do Ollama está aberta para a rede.
- **[3 prompts para o seu assistente](kit/prompts)**: orientam a sua IA a instalar o modelo, usar o de casa em outros aparelhos ou baixar um menor num servidor alugado.
- **[4 guias passo a passo](kit/guias)**: explicam onde rodar a IA, como instalar, como deixar sempre ligada e como falar com ela por voz.

**O que vem junto**

- **[Lista de modelos](kit/modelos.json)**: reúne 7 tamanhos de modelo, cada um em versão normal e sem censura, com o espaço que ocupa e para que serve.
- **[Regras de uso responsável](kit/USO-RESPONSAVEL.md)**: mostra os cuidados com o modelo sem censura e quando é melhor ficar com o normal.
- **[Exemplo para usar com voz](kit/config/jarvis-cerebros.exemplo.json)**: traz dois modelos prontos para adaptar e copiar na configuração do Jarvis Local, outro kit gratuito, de voz.
- **[Medições reais](kit/verificacao)**: guarda 7 testes feitos em computador com placa de vídeo e em servidor alugado, com velocidade e resposta.
- **[Testes automáticos](kit/testes/test_kit.py)**: confere, sem internet, se a escolha do modelo, o quadrante e a leitura da porta funcionam como esperado.

## O processo, do início ao fim

Quem faz: 🧠 você numa sessão com o assistente · ⚙️ script do kit · 🤖 agente/modelo.

| # | Passo | Comando / arquivo | Quem |
|---|---|---|---|
| 1 | Ler as regras | [`kit/USO-RESPONSAVEL.md`](kit/USO-RESPONSAVEL.md) | 🧠 |
| 2 | Rodar os testes do kit (offline) | `python3 -m unittest discover -s kit/testes -v` | ⚙️ |
| 3 | Decidir o quadrante | `python3 kit/scripts/quadrante.py` | 🧠 + ⚙️ |
| 4 | Instalar o Ollama | `curl -fsSL https://ollama.com/install.sh \| sh` (Linux) ou instalador (Mac/Windows) | 🧠 / 🤖 com o [prompt 01](kit/prompts/01-instalar-e-escolher.md) |
| 5 | Escolher o modelo pela máquina | `python3 kit/scripts/escolhe_modelo.py` | ⚙️ |
| 6 | Baixar e medir | `ollama pull <modelo>` + `python3 kit/scripts/checa_local.py --modelo <modelo>` | ⚙️ |
| 7 | Conferir a porta | `python3 kit/scripts/checa_local.py --so-porta` → `loopback` | ⚙️ |
| 8a | Sempre ligada pela GPU de casa | `tailscale serve --bg --tcp 11434 tcp://127.0.0.1:11434` ([prompt 02](kit/prompts/02-casa-pelo-tailscale.md)) | 🤖, conferido por 🧠 |
| 8b | Sempre ligada numa VPS sem GPU | [prompt 03](kit/prompts/03-vps-sempre-ligada.md) | 🤖, conferido por 🧠 |
| 9 | Medir de outro aparelho | `checa_local.py --base-url http://100.x.y.z:11434 --modelo <modelo>` | ⚙️ |
| 10 | Voz (opcional) | cérebros de [`kit/config/jarvis-cerebros.exemplo.json`](kit/config/jarvis-cerebros.exemplo.json) no Jarvis Local | 🧠 |

## Requisitos

Python 3.10+ (só biblioteca padrão), Ollama, e — para o nível 3 — uma conta gratuita no Tailscale. Para o
caminho B, uma VPS Ubuntu com 8 GB de RAM ou mais.

## Licença

MIT — veja [LICENSE](LICENSE).
