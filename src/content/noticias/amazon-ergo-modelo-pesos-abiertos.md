---
title: "Amazon lanza Ergo, un modelo de pesos abiertos barato y rápido, pero una auditoría discute sus comparativas"
date: 2026-12-01
summary: "Amazon publica Ergo, un modelo de razonamiento agéntico con pesos abiertos, 1,1 billones de parámetros (55.000 millones activos por token) y un precio de 1 $ por millón de tokens de entrada. Una auditoría independiente señala cifras de rivales que no cuadran con las tablas públicas."
sources:
  - https://www.aboutamazon.com/amazon-ergo
  - https://frontierlog.ai/stories/amazon-ergo-benchmark-audit
---

## Qué ha pasado

El 1 de diciembre de 2026, Amazon presentó **Ergo**, un modelo de razonamiento agéntico pensado para programación y tareas de empresa. Lo publica con **pesos abiertos**, es decir, que se puede descargar (está en Hugging Face), ejecutar con SGLang o vLLM, ajustar y redistribuir. La licencia es gratuita y permite uso comercial siempre que se cumpla la política de uso aceptable.

Según Amazon, es un modelo de tipo *mixture-of-experts* con **1,1 billones de parámetros en total y 55.000 millones activos por token**, con una ventana de contexto de 1 millón de tokens y hasta 128.000 de salida. En Amazon Bedrock cuesta **1 $ por millón de tokens de entrada y 3 $ por millón de salida**, y la compañía dice que supera los 400 tokens por segundo.

## Lo que afirma Amazon

Amazon asegura que Ergo es el primero entre los modelos abiertos de EE. UU. en los siete benchmarks de programación que publica, y que ocupa el primer o el segundo puesto entre todos los modelos abiertos con los que se compara. En su propia tabla, Ergo saca 74,2 en DeepSWE (Kimi K3.1 Pro, abierto, saca 77,9) y 31,5 en FrontierSWE v2. En esa misma tabla, Claude Fable 5.2 saca 75,2 en DeepSWE y 69,9 en FrontierSWE v2.

En una prueba interna con tareas reales de Amazon (FMR-Bench), Ergo promedia 14,3 minutos y 1,41 $ por tarea, frente a 21,7 minutos y 1,58 $ de Kimi K3.1 Pro.

## Lo que discute la auditoría

El 3 de diciembre, la publicación Frontier Log revisó la tabla de Amazon. Su conclusión:

- De 20 cifras de rivales que Amazon marca como resultado de un ranking público independiente, **cuatro no aparecen en esos rankings**.
- En las pruebas que Amazon ejecutó por su cuenta, las cifras de los rivales no coinciden con las que publican los propios laboratorios, y Amazon no indica ni el entorno de pruebas ni el esfuerzo de razonamiento usados.
- En tres de los gráficos de cabecera, Amazon deja fuera a Claude Fable 5.2, que sí figura en la tabla. Con él, Ergo pasaría de la posición 2, 2 y 4 a la 3, 3 y 5.
- En AutomationBench-AA, en cambio, las doce cifras de rivales sí coinciden con el ranking de Artificial Analysis.

Frontier Log no audita las cifras del propio Ergo.

## Qué significa para ti

Ergo es una opción abierta y barata a tener en cuenta si trabajas con agentes de programación, y sus pesos se pueden descargar. Pero con **1,1 billones de parámetros** no es un modelo para un ordenador doméstico. Y conviene leer sus comparativas con cautela: los resultados que publica Amazon los ha medido la propia Amazon, y en programación difícil (FrontierSWE v2) sus propias cifras lo dejan muy por detrás de Fable 5.2.
