# DeepSeek en tu PC

[![DeepSeek en tu PC: ¿cabe o no cabe?](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-deepseek-no-seu-pc/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

DeepSeek V4.1 Flash 1214 es un modelo de IA abierto: se puede descargar y ejecutar en tu computadora, y ya existen versiones sin censura, que rechazan menos. Solo que el archivo supera los 200 GB. Este kit gratuito sirve para quien piensa en ejecutar un modelo potente en casa: muestra qué versión cabe en tu máquina, cuánto empeora respecto a la original y si sale más barato que usarlo por internet. La calculadora se abre en el navegador; el kit completo necesita Python 3.9 o más nuevo. No descarga ni ejecuta el modelo.

## 📖 Guía de uso

Guía completa: **https://linnoff88-dev.github.io/arckhe-deepseek-no-seu-pc/guia/es/** · Calculadora en el navegador: **https://linnoff88-dev.github.io/arckhe-deepseek-no-seu-pc/calculadora/?l=es** · Construir desde cero: **[PLAYBOOK.es.md](PLAYBOOK.es.md)**

## Pídele a tu IA que lo haga contigo

```
Lee el repositorio https://github.com/linnoff88-dev/arckhe-deepseek-no-seu-pc (README y cabe.py).
Explícame en lenguaje sencillo qué calcula y qué no mide. No instales ni descargues nada todavía.
Después de mi sí:
1. Descarga el kit en una carpeta mía y ejecuta las pruebas.
2. Ejecuta "cabe" y dime si DeepSeek 1214 cabe en mi máquina, qué versión y qué pierdo con ella.
3. Pregúntame cuánto uso la IA por mes y ejecuta "custo" con mis números.
4. Si quiero descargar un modelo, lee su página con "cartao" y dime lo que no cuenta.
5. Dame una recomendación: descargar, usar por internet o quedarme con un modelo más pequeño.
Nunca descargues el modelo sin mi sí y sin decirme el tamaño antes.
```

## Cuánto cuesta

El kit y la calculadora son gratis y no cobran por uso. DeepSeek también es gratis para descargar: tú pagas la máquina, el internet y la luz. Por internet, el servicio oficial cobra de US$ 0.15 a US$ 0.30 por millón de tokens enviados y de US$ 0.60 a US$ 1.20 por millón recibido ([precios de DeepSeek](https://api-docs.deepseek.com/quick_start/pricing), leídos el 24/12/2026). Si tu IA instala el kit por ti, gasta un poco de la cuota de tu plan.

## Qué incluye el kit

Este kit sirve para que decidas si vale la pena ejecutar el nuevo DeepSeek en tu computadora, antes de descargar 233 GB. Para eso, recibes:

**Un programa (`cabe.py`) que hace 4 cosas:**

| Pieza | Para qué sirve | Comando |
|---|---|---|
| Cabe o no cabe | Lee tu máquina y muestra la versión correcta y el tiempo de descarga | `cabe` |
| Cuenta de costo | Compara DeepSeek por internet, Claude y la máquina propia | `custo` |
| Lector de página de modelo | Muestra si indica la licencia, el origen, qué archivo fue probado y los límites | `cartao` |
| Recuento de prueba | Suma de nuevo el resultado publicado y avisa si no coincide | `recibo` |

Aviso: los comandos están en portugués y las respuestas del programa también salen en portugués.

**Y lo que viene junto:**

- **[Calculadora en el navegador](calculadora/?l=es)**: si cabe, cuánto cuesta por internet y en cuánto tiempo se paga la máquina, en portugués, inglés y español.
- **[Tabla de las 11 versiones](dados/versoes.json)**: ocho comunes y tres sin censura (de un mismo publicador, como ejemplo): tamaño, memoria mínima y pérdida, con la fecha de la lectura.
- **[Playbook](PLAYBOOK.es.md)**: el paso a paso para armar todo desde cero y actualizar los números.
- **[Ejemplo de prueba](exemplo/)**: un resultado ficticio para ver el recuento.
- **[25 pruebas](testes/)**: verifican que el programa y la calculadora den la misma respuesta.

---

## Instalación técnica

Solo la biblioteca estándar de Python 3.9+. No descarga el modelo y no llama a ninguna IA; solo `cartao dono/modelo` usa internet, para leer una página pública. Probado en Linux con Python 3.12 (24/12/2026); macOS y Windows no fueron probados. En Windows, indica `--ram`.

```bash
git clone https://github.com/linnoff88-dev/arckhe-deepseek-no-seu-pc
cd deepseek-no-seu-pc
python3 -m unittest discover -s testes -p 'teste_*.py'
python3 cabe.py cabe
```

| Comando | Ejemplo |
|---|---|
| `cabe` | `python3 cabe.py cabe --ram 64 --vram 24 --ssd 500 --mbps 300` (sin números, lee la máquina) |
| `cabe --sem-trava` | muestra tres versiones sin censura de un publicador, como ejemplo; para otra, lee la página con `cartao` |
| `custo` | `python3 cabe.py custo --entrada 50 --saida 10 --maquina 4000 --watts 200 --kwh 0.17` |
| `cartao` | `python3 cabe.py cartao unsloth/DeepSeek-V4.1-Flash-1214-GGUF` |
| `recibo` | `python3 cabe.py recibo exemplo/recibo-ficticio.jsonl --diz 8/10` |

**Cómo decide la cuenta.** Memoria = RAM + tarjeta de video. En Mac y DGX Spark la memoria es una sola: usa `--vram 0`.

- **no cabe**: la memoria es menor que el mínimo publicado (con 3% de tolerancia, porque 128 GB aparecen como 127);
- **falta disco**: la descarga es mayor que el espacio libre;
- **cabe**: los pesos caben en la memoria con 10 GB de margen (margen elegido por nosotros);
- **cabe justo**: supera el mínimo, pero parte de los pesos se va a leer del SSD durante la respuesta.

La tabla Engram (de 110.6 a 208.9 GB) queda en el SSD en las cuatro situaciones.

### Para ejecutar el modelo

El kit se detiene en la decisión. Para abrir el modelo, sigue la [guía de Unsloth](https://unsloth.ai/docs/models/deepseek-v4.1-flash), que tiene una aplicación con ventana para Windows, macOS y Linux y las instrucciones de llama.cpp. Su guía pide cerca de 64 GB de RAM + VRAM como mínimo y, en el ejemplo de uso, recomienda alrededor de 128 GB. Deja el servidor en `127.0.0.1`: en `0.0.0.0`, cualquier dispositivo de tu red usa el modelo.

## El proceso, de principio a fin

1. 🧠 **Tú** abres la calculadora o ejecutas `python3 cabe.py cabe`.
2. 🧠 **Tú** indicas el uso por mes: `python3 cabe.py custo --entrada 50 --saida 10`.
3. ⚙️ El programa lee la página del modelo: `python3 cabe.py cartao dono/modelo`.
4. ⚙️ El programa recuenta la prueba publicada: `python3 cabe.py recibo arquivo.jsonl --diz 143/200`.
5. 🧠 **Tú** decides: descargar, usar por internet o quedarte con un modelo más pequeño.
6. 🧠 Cuando salga una versión nueva: editar `dados/versoes.json` y ejecutar ⚙️ `python3 atualizar.py`, que lleva los números a la calculadora.

## Qué se verificó

El 24/12/2026, sin descargar ni ejecutar el modelo:

- La suma de las partes coincide con la descarga publicada en las 11 versiones.
- El resultado bruto de una versión sin censura hecha para 128 GB (1.68 bits por peso; hay varias, de autores diferentes) fue recontado: **143 de 200**, con 62 de 100 en álgebra abstracta y 81 de 100 en anatomía. Son solo dos materias. En la misma prueba, quien las publicó informa 171 para el modelo original y 169 para la versión sin censura más grande; ninguno tiene archivo para recontar.
- Los puntajes famosos de DeepSeek 1214 son del **modelo original**. En la [tarjeta oficial](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214): Terminal-Bench 4.1, 61.1 contra 66.4 de Claude Opus 5.5 y 61.5 de GPT 6.2 Sol; en matemática de investigación, 65.7 contra 81.3 y 86.2. La propia DeepSeek escribe que todavía queda por detrás de los mejores modelos cerrados.
- "Misma palabra que el original" es la concordancia top-1 promedio de la [tabla de Unsloth](https://unsloth.ai/docs/models/deepseek-v4.1-flash) para el 1214. Las versiones sin censura no publicaron ese número.

No medimos velocidad, consumo de luz ni la calidad de la versión sin censura. El ejemplo de costo (US$ 4,000, 200 W, 8 horas por día, US$ 0.17 por kWh) es ilustrativo: pon tus números.

## Versión sin censura: responsabilidad

Es el modelo alterado para rechazar menos. No se vuelve más inteligente y no avisa cuando el pedido es peligroso. Pruebas de seguridad, solo en un sistema tuyo o con permiso por escrito. Reglas y laboratorio: [ia-sem-censura-defensiva](https://github.com/linnoff88-dev/ia-sem-censura-defensiva).

## Combina con

- [ia-sem-censura-pronta](https://github.com/linnoff88-dev/ia-sem-censura-pronta): un modelo sin censura que funciona en 32 GB.
- [compare-sua-ia-local](https://github.com/linnoff88-dev/compare-sua-ia-local): medir respuesta, tiempo y memoria de modelos locales.
- [provedores-semcensura](https://github.com/linnoff88-dev/provedores-semcensura): dónde usarlo por internet.
- [ia-no-bolso](https://github.com/linnoff88-dev/ia-no-bolso): IA sin internet en el celular.

Proyecto educativo y gratuito de [ARCKHÉ AI](https://arckhe). Licencia en el archivo `LICENSE`.
