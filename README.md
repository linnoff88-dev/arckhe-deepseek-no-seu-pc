# DeepSeek no seu PC

[![DeepSeek no seu PC: cabe ou não cabe?](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-deepseek-no-seu-pc/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O DeepSeek V4.1 Flash 1214 é um modelo de IA aberto: dá para baixar e rodar no seu computador, e já existem versões sem trava, que recusam menos. Só que o arquivo passa de 200 GB. Este kit gratuito serve para quem pensa em rodar um modelo forte em casa: ele mostra qual versão cabe na sua máquina, quanto ela piora em relação à original e se sai mais barato do que usar pela internet. A calculadora abre no navegador; o kit completo precisa de Python 3.9 ou mais novo. Ele não baixa nem roda o modelo.

## 📖 Guia de uso

Guia completo: **https://linnoff88-dev.github.io/arckhe-deepseek-no-seu-pc/guia/** · Calculadora no navegador: **https://linnoff88-dev.github.io/arckhe-deepseek-no-seu-pc/calculadora/** · Construir do zero: **[PLAYBOOK.md](PLAYBOOK.md)**

## Peça para a sua IA fazer com você

```
Leia o repositório https://github.com/linnoff88-dev/arckhe-deepseek-no-seu-pc (README e cabe.py).
Me explique em linguagem simples o que ele calcula e o que ele não mede. Não instale nem baixe nada ainda.
Depois do meu sim:
1. Baixe o kit numa pasta minha e rode os testes.
2. Rode "cabe" e me diga se o DeepSeek 1214 cabe na minha máquina, qual versão e o que eu perco nela.
3. Me pergunte quanto eu uso de IA por mês e rode "custo" com os meus números.
4. Se eu quiser baixar um modelo, leia a página dele com "cartao" e me diga o que ela não conta.
5. Me dê uma recomendação: baixar, usar pela internet ou ficar com um modelo menor.
Nunca baixe o modelo sem o meu sim e sem me dizer o tamanho antes.
```

## Quanto custa

O kit e a calculadora são grátis e não cobram por uso. O DeepSeek também é grátis para baixar: você paga a máquina, a internet e a luz. Pela internet, o serviço oficial cobra de US$ 0,15 a US$ 0,30 por milhão de tokens enviados e de US$ 0,60 a US$ 1,20 por milhão recebido ([preços da DeepSeek](https://api-docs.deepseek.com/quick_start/pricing), lidos em 24/12/2026). Se a sua IA instalar o kit para você, ela gasta um pouco da cota do seu plano.

## O que vem no kit

Este kit serve para você decidir se vale rodar o novo DeepSeek no seu computador, antes de baixar 233 GB. Para isso, você recebe:

**Um programa (`cabe.py`) que faz 4 coisas:**

| Peça | Para que serve | Comando |
|---|---|---|
| Cabe ou não cabe | Lê a sua máquina e mostra a versão certa e o tempo de download | `cabe` |
| Conta de custo | Compara o DeepSeek pela internet, o Claude e a máquina própria | `custo` |
| Leitor de página de modelo | Mostra se ela diz a licença, a origem, qual arquivo foi testado e os limites | `cartao` |
| Recontagem de teste | Soma de novo o resultado publicado e avisa se não bate | `recibo` |

**E o que vem junto:**

- **[Calculadora no navegador](calculadora/)**: se cabe, quanto sai pela internet e em quanto tempo a máquina se paga, em português, inglês e espanhol.
- **[Tabela das 11 versões](dados/versoes.json)**: oito comuns e três sem trava (de um mesmo publicador, como exemplo): tamanho, memória mínima e perda, com a data da leitura.
- **[Playbook](PLAYBOOK.md)**: o passo a passo para montar tudo do zero e atualizar os números.
- **[Exemplo de teste](exemplo/)**: um resultado fictício para ver a recontagem.
- **[25 testes](testes/)**: conferem se o programa e a calculadora dão a mesma resposta.

---

## Instalação técnica

Só a biblioteca padrão do Python 3.9+. Não baixa modelo e não chama IA; só `cartao dono/modelo` usa a internet, para ler uma página pública. Testado em Linux com Python 3.12 (24/12/2026); macOS e Windows não foram testados. No Windows, informe `--ram`.

```bash
git clone https://github.com/linnoff88-dev/arckhe-deepseek-no-seu-pc
cd deepseek-no-seu-pc
python3 -m unittest discover -s testes -p 'teste_*.py'
python3 cabe.py cabe
```

| Comando | Exemplo |
|---|---|
| `cabe` | `python3 cabe.py cabe --ram 64 --vram 24 --ssd 500 --mbps 300` (sem números, lê a máquina) |
| `cabe --sem-trava` | mostra três versões sem trava de um publicador, como exemplo; para outra, leia a página com `cartao` |
| `custo` | `python3 cabe.py custo --entrada 50 --saida 10 --maquina 4000 --watts 200 --kwh 0.17` |
| `cartao` | `python3 cabe.py cartao unsloth/DeepSeek-V4.1-Flash-1214-GGUF` |
| `recibo` | `python3 cabe.py recibo exemplo/recibo-ficticio.jsonl --diz 8/10` |

**Como a conta decide.** Memória = RAM + placa de vídeo. Em Mac e DGX Spark a memória é uma só: use `--vram 0`.

- **não cabe**: a memória é menor que o mínimo publicado (com 3% de tolerância, porque 128 GB aparecem como 127);
- **falta disco**: o download é maior que o espaço livre;
- **cabe**: os pesos cabem na memória com 10 GB de folga (folga escolhida por nós);
- **cabe justo**: passa do mínimo, mas parte dos pesos vai ser lida do SSD durante a resposta.

A tabela Engram (de 110,6 a 208,9 GB) fica no SSD nas quatro situações.

### Para rodar o modelo

O kit para na decisão. Para abrir o modelo, siga o [guia da Unsloth](https://unsloth.ai/docs/models/deepseek-v4.1-flash), que tem aplicativo com janela para Windows, macOS e Linux e as instruções do llama.cpp. O guia deles pede cerca de 64 GB de RAM + VRAM no mínimo e, no exemplo de uso, recomenda perto de 128 GB. Deixe o servidor em `127.0.0.1`: em `0.0.0.0`, qualquer aparelho da sua rede usa o modelo.

## O processo, do início ao fim

1. 🧠 **Você** abre a calculadora ou roda `python3 cabe.py cabe`.
2. 🧠 **Você** informa o uso por mês: `python3 cabe.py custo --entrada 50 --saida 10`.
3. ⚙️ O programa lê a página do modelo: `python3 cabe.py cartao dono/modelo`.
4. ⚙️ O programa reconta o teste publicado: `python3 cabe.py recibo arquivo.jsonl --diz 143/200`.
5. 🧠 **Você** decide: baixar, usar pela internet ou ficar com um modelo menor.
6. 🧠 Quando sair versão nova: editar `dados/versoes.json` e rodar ⚙️ `python3 atualizar.py`, que leva os números para a calculadora.

## O que foi conferido

Em 24/12/2026, sem baixar nem rodar o modelo:

- A soma das partes bate com o download publicado nas 11 versões.
- O resultado bruto de uma versão sem trava feita para 128 GB (1,68 bit por peso; há várias, de autores diferentes) foi recontado: **143 de 200**, sendo 62 de 100 em álgebra abstrata e 81 de 100 em anatomia. São só duas matérias. Na mesma prova, quem publicou relata 171 para o modelo original e 169 para a maior versão sem trava; esses dois não têm arquivo para recontar.
- Os placares famosos do DeepSeek 1214 são do **modelo original**. No [cartão oficial](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214): Terminal-Bench 4.1, 61,1 contra 66,4 do Claude Opus 5.5 e 61,5 do GPT 6.2 Sol; em matemática de pesquisa, 65,7 contra 81,3 e 86,2. A própria DeepSeek escreve que ele ainda fica atrás dos melhores modelos fechados.
- "Mesma palavra que o original" é a concordância top-1 média da [tabela da Unsloth](https://unsloth.ai/docs/models/deepseek-v4.1-flash) para o 1214. As versões sem trava não publicaram esse número.

Não medimos velocidade, consumo de luz nem a qualidade da versão sem trava. O exemplo de custo (US$ 4.000, 200 W, 8 horas por dia, US$ 0,17 por kWh) é ilustrativo: ponha os seus números.

## Versão sem trava: responsabilidade

É o modelo alterado para recusar menos. Ele não fica mais inteligente e não avisa quando o pedido é perigoso. Teste de segurança, só em sistema seu ou com permissão por escrito. Regras e laboratório: [ia-sem-censura-defensiva](https://github.com/linnoff88-dev/arckhe-ia-sem-censura-defensiva).

## Combina com

- [ia-sem-censura-pronta](https://github.com/linnoff88-dev/arckhe-ia-sem-censura-pronta): um modelo sem trava que roda em 32 GB.
- [compare-sua-ia-local](https://github.com/linnoff88-dev/arckhe-compare-sua-ia-local): medir resposta, tempo e memória de modelos locais.
- [provedores-semcensura](https://github.com/linnoff88-dev/arckhe-provedores-semcensura): onde usar pela internet.
- [ia-no-bolso](https://github.com/linnoff88-dev/arckhe-ia-no-bolso): IA sem internet no celular.

Projeto educacional e gratuito do [ARCKHÉ AI](https://github.com/linnoff88-dev/arckhe-deepseek-no-seu-pc). Licença no arquivo `LICENSE`.
