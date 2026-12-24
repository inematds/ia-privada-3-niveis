# IA privada en 3 niveles — tu IA, en tu máquina, conectada todo el tiempo

[![IA privada en 3 niveles](guia/assets/banner-es.jpg)](https://inematds.github.io/ia-privada-3-niveis/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Kit gratuito de INEMA para tener un modelo de IA que **no envía nada fuera** y que puedes usar desde el
celular, desde cualquier lugar. Elige el modelo adecuado para tu máquina (normal o sin censura), mide la
velocidad, comprueba que el puerto esté cerrado y muestra dos formas de mantener la IA siempre conectada:
la tarjeta gráfica de casa por Tailscale o un modelo pequeño en una VPS. Todo medido de verdad, con las
cifras en la guía.

## 📖 Guía de uso

**https://inematds.github.io/ia-privada-3-niveis/guia/es/**

## Los 3 niveles

| Nivel | Dónde se ejecuta el modelo | Qué pagas | Dónde está |
|---|---|---|---|
| 1 · API | servidor de otra empresa | por uso | kit [ia-sem-censura-defensiva](https://inematds.github.io/ia-sem-censura-defensiva/guia/es/) |
| 2 · Local | en tu computadora | electricidad y disco | [`kit/guias/2-local.md`](kit/guias/2-local.md) (en portugués) |
| 3 · Siempre conectada | GPU de casa por Tailscale (A) o VPS sin GPU (B) | nada (A) o la VPS (B) | [`kit/guias/3-sempre-ligada.md`](kit/guias/3-sempre-ligada.md) (en portugués) |
| + Voz | Jarvis Local con cerebro sin censura | nada | [`kit/guias/4-voz-jarvis.md`](kit/guias/4-voz-jarvis.md) (en portugués) |

Antes de empezar: [`kit/USO-RESPONSAVEL.md`](kit/USO-RESPONSAVEL.md) (en portugués) y el cuadrante
([`kit/guias/1-quadrante.md`](kit/guias/1-quadrante.md)) (en portugués).

## Cuánto cuesta

La guía, el kit y la IA que se ejecuta en tu computadora son gratis: solo pagas la luz y no hay cobro por uso. Si quieres la IA en un servidor alquilado (VPS), hay mensualidad: revisa el precio en el sitio oficial. Una suscripción de IA solo si quieres que un asistente lo instale por ti.

- **🧠 IA:** Opcional: un asistente como Claude Code o Codex sigue los prompts del kit e instala todo. Eso consume el límite de tu plan. Puedes hacerlo a mano, sin él.
- **⚙️ Programa, sin IA:** Los scripts en Python eligen el modelo, miden la velocidad y comprueban el puerto. Ollama ejecuta la IA en tu máquina, sin cobro por palabra.
- **🔌 Servicio externo:** Ninguna API de pago en los scripts. Tailscale, que conecta tus dispositivos, es gratis para uso personal. La VPS del Camino B es opcional y tiene mensualidad.

## Qué incluye el kit

Este kit te ayuda a tener una IA privada en tu computadora, con el modelo que cabe en ella, y a usarla desde el celular sin abrir un puerto en internet. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Prueba del cuadrante](kit/scripts/quadrante.py)**: hace dos preguntas, sobre confidencialidad y rechazo, y dice si tu caso requiere IA en la nube o local, normal o sin censura.
- **[Selector de modelo](kit/scripts/escolhe_modelo.py)**: lee la memoria y el disco y muestra el mejor modelo normal y el mejor sin censura que caben. No descarga nada por su cuenta.
- **[Medidor de velocidad y puerto](kit/scripts/checa_local.py)**: le hace una pregunta al modelo, mide la velocidad y avisa si el puerto de Ollama está abierto a la red.
- **[3 prompts para tu asistente](kit/prompts)**: guían a tu IA para instalar el modelo, usar el de casa en otros dispositivos o descargar uno más pequeño en un servidor alquilado.
- **[4 guías paso a paso](kit/guias)**: explican dónde ejecutar la IA, cómo instalarla, cómo dejarla siempre encendida y cómo hablar con ella por voz.

**Lo que viene incluido**

- **[Lista de modelos](kit/modelos.json)**: reúne 7 tamaños de modelo, cada uno en versión normal y sin censura, con el espacio que ocupa y para qué sirve.
- **[Reglas de uso responsable (en portugués)](kit/USO-RESPONSAVEL.md)**: muestra los cuidados con el modelo sin censura y cuándo es mejor quedarse con el normal.
- **[Ejemplo para usar con voz](kit/config/jarvis-cerebros.exemplo.json)**: trae dos modelos listos para adaptar y copiar en la configuración de Jarvis Local, otro kit gratuito, de voz.
- **[Mediciones reales](kit/verificacao)**: guarda 7 pruebas hechas en una computadora con tarjeta gráfica y en un servidor alquilado, con velocidad y respuesta.
- **[Pruebas automáticas](kit/testes/test_kit.py)**: comprueban, sin internet, si la elección del modelo, el cuadrante y la lectura del puerto funcionan como se espera.

## El proceso, de principio a fin

Quién lo hace: 🧠 tú en una sesión con el asistente · ⚙️ script del kit · 🤖 agente/modelo.

| # | Paso | Comando / archivo | Quién |
|---|---|---|---|
| 1 | Leer las reglas | [`kit/USO-RESPONSAVEL.md`](kit/USO-RESPONSAVEL.md) (en portugués) | 🧠 |
| 2 | Ejecutar las pruebas del kit (sin conexión) | `python3 -m unittest discover -s kit/testes -v` | ⚙️ |
| 3 | Decidir el cuadrante | `python3 kit/scripts/quadrante.py` | 🧠 + ⚙️ |
| 4 | Instalar Ollama | `curl -fsSL https://ollama.com/install.sh \| sh` (Linux) o instalador (Mac/Windows) | 🧠 / 🤖 con el [prompt 01](kit/prompts/01-instalar-e-escolher.md) (en portugués) |
| 5 | Elegir el modelo según la máquina | `python3 kit/scripts/escolhe_modelo.py` | ⚙️ |
| 6 | Descargar y medir | `ollama pull <modelo>` + `python3 kit/scripts/checa_local.py --modelo <modelo>` | ⚙️ |
| 7 | Comprobar el puerto | `python3 kit/scripts/checa_local.py --so-porta` → `loopback` | ⚙️ |
| 8a | Siempre conectada mediante la GPU de casa | `tailscale serve --bg --tcp 11434 tcp://127.0.0.1:11434` ([prompt 02](kit/prompts/02-casa-pelo-tailscale.md)) (en portugués) | 🤖, comprobado por 🧠 |
| 8b | Siempre conectada en una VPS sin GPU | [prompt 03](kit/prompts/03-vps-sempre-ligada.md) (en portugués) | 🤖, comprobado por 🧠 |
| 9 | Medir desde otro dispositivo | `checa_local.py --base-url http://100.x.y.z:11434 --modelo <modelo>` | ⚙️ |
| 10 | Voz (opcional) | cerebros de [`kit/config/jarvis-cerebros.exemplo.json`](kit/config/jarvis-cerebros.exemplo.json) en Jarvis Local | 🧠 |

## Requisitos

Python 3.10+ (solo biblioteca estándar), Ollama y, para el nivel 3, una cuenta gratuita de Tailscale. Para
la opción B, una VPS Ubuntu con 8 GB de RAM o más.

## Licencia

MIT: consulta [LICENSE](LICENSE).