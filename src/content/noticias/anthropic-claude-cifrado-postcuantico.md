---
title: "Anthropic publica un ataque teórico más rápido contra el cifrado postcuántico (no es un riesgo real hoy)"
date: 2026-11-30
summary: "Anthropic publicó cuatro artículos en los que un Claude interno, aún sin lanzar, halló un ataque cuántico teórico más rápido contra ML-KEM y ML-DSA. Los criptógrafos lo llaman «galáctico»: no amenaza los sistemas de hoy."
sources:
  - https://cyberscoop.com/anthropic-claude-post-quantum-encryption-research/
  - https://blog.cloudflare.com/pq-is-still-safe/
  - https://www.bbc.com/news/articles/c6y80vl349zko
---

## Qué ha pasado

El 30 de noviembre de 2026, Anthropic publicó **cuatro artículos** de matemáticas sobre criptografía de retículos, junto con una formalización en Lean. Según CyberScoop, el trabajo lo hicieron **modelos de Claude internos que aún no se han lanzado**.

El artículo principal describe un **algoritmo cuántico** que, en teoría, resuelve más rápido que los métodos conocidos hasta ahora algunos de los problemas matemáticos que sostienen dos estándares postcuánticos de EE. UU.: **ML-KEM** (cifrado e intercambio de claves) y **ML-DSA** (firmas). Anthropic compartió borradores el 16 de noviembre con criptógrafos independientes y con el Gobierno de EE. UU., y después los hizo públicos para que otros revisen el trabajo.

## Por qué no hay que alarmarse

La mejora es, sobre todo, **asintótica**: encaja en el papel cuando el tamaño del problema crece mucho. Contra los parámetros que se usan de verdad, el método es **mucho más lento** que ataques que ya se conocían, y esos ya eran demasiado lentos para importar en la práctica. Anthropic dice que lo comprobó y que **no pudo convertirlo en una amenaza real** para los esquemas desplegados. En declaraciones recogidas por la BBC: «Lo pusimos a prueba para ver si podía extenderse hasta plantear una amenaza práctica a los esquemas de seguridad más usados: no pudo».

Un grupo de 21 criptógrafos (Cryptography Incident Review Group) calculó que romper el cifrado usado hoy exigiría un número «galáctico» de operaciones cuánticas: una cifra de **al menos 302 dígitos**, según CyberScoop. Cloudflare, que ya aplica estos estándares a una gran parte de su tráfico, publicó el 1 de diciembre que **el cifrado postcuántico sigue siendo seguro**. Según sus lecturas del artículo, atacar los parámetros reales de ML-DSA tendría una complejidad del orden de 2^x, con x mayor que mil, frente a un objetivo de seguridad de 2^128 en la variante más pequeña. El algoritmo, además, pediría un ordenador cuántico enorme, con al menos miles de millones de cúbits lógicos, muy por encima de lo que existe hoy.

Anthropic afirma que el hallazgo **rebaja un poco su confianza a largo plazo** en los retículos estructurados, aunque sigue considerando ML-KEM y ML-DSA «dos de los algoritmos de clave pública más sólidos disponibles». Los otros tres artículos, según CyberScoop, refuerzan la confianza en una alternativa más lenta; el NIST ya eligió **HQC**, basado en otra matemática, como estándar de reserva. El grupo de revisión avisa de que es razonable esperar mejoras del ataque; la pregunta abierta es si alguna llegará a hacer práctico romper los sistemas reales.

## Qué cambia para ti

Nada que tengas que hacer hoy. No hace falta cambiar contraseñas ni dejar de usar sitios que ya tienen cifrado postcuántico. Es un avance teórico que conviene seguir, no una rotura de internet.
