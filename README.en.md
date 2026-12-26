# DeepSeek on your PC

[![DeepSeek on your PC: does it fit or not?](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-deepseek-no-seu-pc/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

DeepSeek V4.1 Flash 1214 is an open AI model: you can download it and run it on your own computer, and there are already uncensored versions, which refuse less. The catch is that the file is over 200 GB. This free kit is for anyone thinking about running a strong model at home: it shows which version fits your machine, how much worse it gets compared with the original, and whether it works out cheaper than using it over the internet. The calculator opens in the browser; the full kit needs Python 3.9 or newer. It does not download or run the model.

## 📖 User guide

Full guide: **https://linnoff88-dev.github.io/arckhe-deepseek-no-seu-pc/guia/en/** · Calculator in the browser: **https://linnoff88-dev.github.io/arckhe-deepseek-no-seu-pc/calculadora/?l=en** · Build it from scratch: **[PLAYBOOK.en.md](PLAYBOOK.en.md)**

## Ask your AI to do it with you

```
Read the repository https://github.com/linnoff88-dev/arckhe-deepseek-no-seu-pc (README and cabe.py).
Explain to me in plain language what it calculates and what it does not measure. Do not install or download anything yet.
After I say yes:
1. Download the kit into a folder of mine and run the tests.
2. Run "cabe" and tell me whether DeepSeek 1214 fits my machine, which version, and what I lose with it.
3. Ask me how much AI I use per month and run "custo" with my numbers.
4. If I want to download a model, read its page with "cartao" and tell me what it leaves out.
5. Give me a recommendation: download, use it over the internet, or stick with a smaller model.
Never download the model without my yes and without telling me the size first.
```

## How much it costs

The kit and the calculator are free and do not charge per use. DeepSeek is also free to download: you pay for the machine, the internet and the electricity. Over the internet, the official service charges $0.15 to $0.30 per million tokens sent and $0.60 to $1.20 per million received ([DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing), read on December 24, 2026). If your AI installs the kit for you, it uses up a little of your plan's quota.

## What's in the kit

This kit helps you decide whether it is worth running the new DeepSeek on your computer, before downloading 233 GB. For that, you get:

**A program (`cabe.py`) that does 4 things:**

| Piece | What it's for | Command |
|---|---|---|
| Fits or doesn't fit | Reads your machine and shows the right version and the download time | `cabe` |
| Cost calculation | Compares DeepSeek over the internet, Claude and your own machine | `custo` |
| Model page reader | Shows whether it states the license, the origin, which file was tested and the limits | `cartao` |
| Test recount | Adds up the published result again and warns you if it doesn't match | `recibo` |

**And what comes with it:**

- **[Calculator in the browser](calculadora/?l=en)**: whether it fits, what it costs over the internet and how long the machine takes to pay for itself, in Portuguese, English and Spanish.
- **[Table of the 11 versions](dados/versoes.json)**: eight regular and three uncensored (from a single publisher, as an example): size, minimum memory and loss, with the date they were read.
- **[Playbook](PLAYBOOK.en.md)**: the step-by-step to build everything from scratch and update the numbers.
- **[Test example](exemplo/)**: a fictional result so you can see the recount.
- **[25 tests](testes/)**: they check that the program and the calculator give the same answer.

---

## Technical installation

Only the Python 3.9+ standard library. It does not download a model and does not call any AI; only `cartao dono/modelo` (owner/model) uses the internet, to read a public page. Tested on Linux with Python 3.12 (December 24, 2026); macOS and Windows were not tested. On Windows, pass `--ram`.

> **Note:** the program's output is in Portuguese.

```bash
git clone https://github.com/linnoff88-dev/arckhe-deepseek-no-seu-pc
cd deepseek-no-seu-pc
python3 -m unittest discover -s testes -p 'teste_*.py'
python3 cabe.py cabe
```

| Command | Example |
|---|---|
| `cabe` | `python3 cabe.py cabe --ram 64 --vram 24 --ssd 500 --mbps 300` (with no numbers, it reads the machine) |
| `cabe --sem-trava` | shows three uncensored versions from one publisher, as an example; for another one, read its page with `cartao` |
| `custo` | `python3 cabe.py custo --entrada 50 --saida 10 --maquina 4000 --watts 200 --kwh 0.17` |
| `cartao` | `python3 cabe.py cartao unsloth/DeepSeek-V4.1-Flash-1214-GGUF` |
| `recibo` | `python3 cabe.py recibo exemplo/recibo-ficticio.jsonl --diz 8/10` |

**How the calculation decides.** Memory = RAM + graphics card. On Macs and the DGX Spark there is a single pool of memory: use `--vram 0`.

- **não cabe** (doesn't fit): the memory is less than the published minimum (with a 3% tolerance, because 128 GB shows up as 127);
- **falta disco** (not enough disk): the download is larger than the free space;
- **cabe** (fits): the weights fit in memory with 10 GB to spare (a margin chosen by us);
- **cabe justo** (tight fit): it is above the minimum, but part of the weights will be read from the SSD during the response.

The Engram table (from 110.6 to 208.9 GB) stays on the SSD in all four situations.

### To run the model

The kit stops at the decision. To open the model, follow the [Unsloth guide](https://unsloth.ai/docs/models/deepseek-v4.1-flash), which has a windowed app for Windows, macOS and Linux and the llama.cpp instructions. Their guide asks for about 64 GB of RAM + VRAM at minimum and, in the usage example, recommends close to 128 GB. Keep the server on `127.0.0.1`: on `0.0.0.0`, any device on your network can use the model.

## The process, from start to finish

1. 🧠 **You** open the calculator or run `python3 cabe.py cabe`.
2. 🧠 **You** enter your monthly usage: `python3 cabe.py custo --entrada 50 --saida 10`.
3. ⚙️ The program reads the model's page: `python3 cabe.py cartao dono/modelo`.
4. ⚙️ The program recounts the published test: `python3 cabe.py recibo arquivo.jsonl --diz 143/200`.
5. 🧠 **You** decide: download, use it over the internet, or stick with a smaller model.
6. 🧠 When a new version comes out: edit `dados/versoes.json` and run ⚙️ `python3 atualizar.py`, which carries the numbers over to the calculator.

## What was checked

On December 24, 2026, without downloading or running the model:

- The sum of the parts matches the published download for all 11 versions.
- The raw result of an uncensored version made for 128 GB (1.68 bits per weight; there are several, from different authors) was recounted: **143 out of 200**, with 62 out of 100 in abstract algebra and 81 out of 100 in anatomy. That is only two subjects. On the same test, the publisher reports 171 for the original model and 169 for the largest uncensored version; neither has a file to recount.
- The famous DeepSeek 1214 scores belong to the **original model**. On the [official card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214): Terminal-Bench 4.1, 61.1 versus 66.4 for Claude Opus 5.5 and 61.5 for GPT 6.2 Sol; in research math, 65.7 versus 81.3 and 86.2. DeepSeek itself writes that it still trails the best closed models.
- "Same word as the original" is the average top-1 agreement from the [Unsloth table](https://unsloth.ai/docs/models/deepseek-v4.1-flash) for 1214. The uncensored versions did not publish this number.

We did not measure speed, power consumption or the quality of the uncensored version. The cost example ($4,000, 200 W, 8 hours a day, $0.17 per kWh) is illustrative: put in your own numbers.

## Uncensored version: responsibility

It is the model altered to refuse less. It does not get any smarter and it does not warn you when a request is dangerous. Security testing only on a system of your own or with written permission. Rules and lab: [ia-sem-censura-defensiva](https://github.com/linnoff88-dev/ia-sem-censura-defensiva).

## Goes well with

- [ia-sem-censura-pronta](https://github.com/linnoff88-dev/ia-sem-censura-pronta): an uncensored model that runs in 32 GB.
- [compare-sua-ia-local](https://github.com/linnoff88-dev/compare-sua-ia-local): measure the response, time and memory of local models.
- [provedores-semcensura](https://github.com/linnoff88-dev/provedores-semcensura): where to use it over the internet.
- [ia-no-bolso](https://github.com/linnoff88-dev/ia-no-bolso): AI without internet on your phone.

A free, educational project by [ARCKHÉ AI](https://arckhe). License in the `LICENSE` file.
