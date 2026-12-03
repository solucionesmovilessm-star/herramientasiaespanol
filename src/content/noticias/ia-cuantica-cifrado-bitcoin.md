---
title: "IA, computación cuántica y Bitcoin: qué se ha dicho, qué es cierto y qué es ruido"
date: 2026-12-03
summary: "Tras los avisos de Cloudflare, Elon Musk y el Gobierno de EE. UU., separamos hechos y rumores: no hay evidencia pública de que la IA haya roto SHA-256 ni las firmas de Bitcoin. El riesgo real, de momento, es otro."
sources:
  - https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
  - https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
  - https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
  - https://x.com/eastdakota/status/2128329678633287903
  - https://x.com/eastdakota/status/2128333858798186982
  - https://x.com/eastdakota/status/2128344665791598969
  - https://x.com/eastdakota/status/2128381823898337691
  - https://x.com/elonmusk/status/2128358091607642482
  - https://x.com/elonmusk/status/2128373091260633307
  - https://x.com/VitalikButerin/status/2128284044098220408
  - https://x.com/adam3us/status/2128234534999408822
  - https://blog.cloudflare.com/pq-is-still-safe/
  - https://herramientasiaespanol.com/noticias/anthropic-claude-cifrado-postcuantico/
  - https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf
  - https://bitcoin.org/bip/360/
  - https://bitcoin-risq-list.projecteleven.com/faqs
  - https://www.cointribune.com/en/quantum-risk-8-to-35-of-bitcoin-exposed/
---

En pocos días se ha mezclado de todo: un paper de Anthropic, un comunicado del Gobierno de EE. UU., un aviso urgente del CEO de Cloudflare y mensajes de Elon Musk. En redes la conclusión rápida ha sido que «la IA ya puede romper el cifrado de Bitcoin», a menudo confundiendo los *hashes* SHA-256 con las firmas de las monedas. Hay que ir más despacio. Este texto separa lo que está publicado, lo que las agencias dicen en voz alta y lo que todavía no se ha enseñado. No es asesoramiento financiero.

## Qué se está diciendo

El 2 de diciembre de 2026, la Oficina del Director Nacional de Ciberseguridad (ONCD), la NSA y CISA publicaron un [comunicado conjunto](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities). Afirman que empresas estadounidenses de IA «frontera» (el texto habla de modelos de *super intelligence*) han revelado descubrimientos que «afectan a la seguridad de alguna criptografía actualmente en uso». A renglón seguido, y «en consulta con estas empresas tecnológicas», su evaluación es que esos avances **«no presentan una amenaza inmediata y generalizada»** a esa criptografía. Piden, aun así, acelerar la modernización y la migración a la criptografía postcuántica de NIST. El texto **no nombra** ni RSA, ni curvas elípticas, ni Bitcoin, ni SHA-256.

El mismo día, la NSA [pidió](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) a los dueños de sistemas de seguridad nacional que aceleren de inmediato esa transición (suite CNSA 2.0) y recordó que ya hay quien guarda tráfico cifrado para descifrarlo más adelante (*harvest now, decrypt later*). Tampoco aporta una demostración pública de que un algoritmo concreto haya caído.

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle respaldaron esa guía en un [comunicado de ocho empresas](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) y pidieron acelerar la migración «lo antes posible». Una versión temprana del [post de Cloudflare](https://x.com/Cloudflare/status/2128331729010115041) llegó a mencionar también a SpaceX; los comunicados oficiales de Anthropic y OpenAI, y la versión final de ese post, no la incluyen.

En la madrugada del 3 de diciembre (hora de Madrid), **Matthew Prince**, consejero delegado de Cloudflare, citó ese comunicado y escribió: «Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it’s a big deal. No, we can’t give you all the details yet. But it is urgent to move encrypted systems to post-quantum (maybe more appropriately called post-AI) standards.» ([el post](https://x.com/eastdakota/status/2128329678633287903)). Preguntado por qué sistemas asumir como afectados, respondió: «Assume anything that uses RSA or Elliptic Curve cryptography.» ([la respuesta](https://x.com/eastdakota/status/2128333858798186982)). Horas después añadió que no estamos «condenados», que los investigadores han sido responsables y que «tenemos tiempo antes de que se publiquen posibles técnicas», pero que «esto ya no es un simulacro» ([el post](https://x.com/eastdakota/status/2128381823898337691)).

Esa frase sobre RSA y las curvas elípticas es la que ha puesto a Bitcoin en el centro del debate: Bitcoin firma con ECDSA y Schnorr sobre la curva **secp256k1**, que es criptografía de curva elíptica. Prince no ha publicado el briefing ni ha demostrado, en un artículo técnico, que esa curva esté rota.

**Elon Musk** enlazó el aviso de la NSA y escribió: «Very important to upgrade your cryptography. Older protocols are no longer secure.» ([el post](https://x.com/elonmusk/status/2128358091607642482), a las 06:18, hora de Madrid). Casi una hora después citó una respuesta de [Grok](https://x.com/grok/status/2128368445200715848) a la pregunta de si Bitcoin estaba «jodido» y añadió: «Ur btc is safe (for now) 😂» ([el post](https://x.com/elonmusk/status/2128373091260633307)). El texto de Grok —no de Musk— dice que ni los ordenadores de hoy ni «incluso una IA sofisticada» pueden abrir esa cerradura, y que solo podría hacerlo un ordenador cuántico futuro que aún no existe.

Otras voces piden menos misterio. **Vitalik Buterin** escribió que la semana de anuncios habría ido mucho mejor si, en lugar de insinuaciones, se publicaran los resultados «de forma abierta y científica», y que nada de lo visto se acerca al umbral de algo «demasiado peligroso para publicar» ([el post](https://x.com/VitalikButerin/status/2128284044098220408)). **Adam Back**, cofundador de Blockstream, sostiene que la NSA «no está implicando nada nuevo» sobre las curvas elípticas de 256 bits y recuerda la frase de CISA de que no hay amenaza inmediata y generalizada ([el post](https://x.com/adam3us/status/2128234534999408822)).

## Lo que es cierto

Primero, una distinción que en el ruido se pierde. Los **hashes** de Bitcoin (SHA-256, a menudo aplicado dos veces en la minería, y junto con RIPEMD-160 en muchas direcciones) no son lo mismo que las **firmas** que autorizan un gasto (ECDSA o Schnorr). Romper un hash no es lo mismo que robar una moneda. Un ordenador cuántico útil, si existiera, atacaría las firmas con el algoritmo de **Shor**, siempre que la clave pública esté a la vista. Contra SHA-256 el atajo cuántico teórico es el de **Grover**, una aceleración mucho menos dramática. A 3 de diciembre de 2026 no hay evidencia pública de que la IA haya vuelto práctico un ataque de fuerza bruta a SHA-256 completo (64 pasos). Una prepublicación de noviembre describe una colisión solo en una versión **reducida a 38 pasos**; eso no se transfiere a la minería ni a los hashes que usa Bitcoin de verdad.

Segundo, los [cuatro artículos de Anthropic del 30 de noviembre](https://herramientasiaespanol.com/noticias/anthropic-claude-cifrado-postcuantico/) no rompen Bitcoin ni el cifrado de internet que usas hoy. Un Claude interno halló un algoritmo cuántico teórico más rápido, en el papel, contra las matemáticas de los estándares postcuánticos ML-KEM y ML-DSA. Contra los parámetros reales el coste es «galáctico» y peor que ataques ya conocidos. El [análisis de Cloudflare del 1 de diciembre](https://blog.cloudflare.com/pq-is-still-safe/) lo deja claro: la investigación es teórica y no afecta a los sistemas desplegados. Ese día, Cloudflare cifraba ya con postcuántica el 73 % de su tráfico humano. Y Prince, el 3 de diciembre, dijo que el briefing de esa mañana estaba **«aislado»** de lo anunciado el día anterior ([el post](https://x.com/eastdakota/status/2128344665791598969)). Son dos historias distintas.

Tercero, el riesgo **documentado** para Bitcoin no es que la IA haya abierto SHA-256. Es este: el día en que exista un ordenador cuántico criptográficamente relevante, Shor podría derivar una clave privada a partir de una clave pública **ya expuesta**. No todas las monedas están igual de expuestas. Las direcciones P2PK (las más antiguas), algunas multifirma y Taproot (`bc1p`) muestran una clave al recibir fondos. En el resto, gastar revela la clave: si reutilizas la dirección y queda saldo, ese saldo queda abierto a un ataque de «larga exposición». Un ataque «al vuelo» sobre la mempool (la ventana de unos diez minutos en la que una transacción aún no está confirmada) exigiría una máquina mucho más rápida. Hoy no existe.

Las cifras de monedas con clave ya visible en la cadena no coinciden, porque cada estudio cuenta cosas distintas. Una [compilación de noviembre](https://www.cointribune.com/en/quantum-risk-8-to-35-of-bitcoin-exposed/) las sitúa entre unos **1,6 millones de BTC (8 %)**, si se mira sobre todo el P2PK antiguo, y unos **33 %–35 %** si se incluye la reutilización de direcciones. Project Eleven, en un recuento de febrero de 2026, habla de 6.909.255 BTC: 1.716.814 en P2PK, 198.106 en Taproot y 4.994.044 en direcciones reutilizadas. Esa empresa comercializa infraestructura postcuántica; conviene leer el total con ese contexto. Son medidas de exposición potencial, no de un robo en curso.

Cuarto, hay estimaciones de hardware, no una fecha de caducidad. Un [whitepaper de Google Quantum AI y coautores](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf) (30 de marzo de 2026) calcula que romper el logaritmo discreto en secp256k1 podría hacerse, en ciertos modelos, con menos de 1.200–1.450 cúbits *lógicos* y, en máquinas superconductoras con una tasa de error de 1 por mil, en minutos y con menos de medio millón de cúbits *físicos*. Distinguen máquinas de reloj rápido (posible ataque en la mempool) y de reloj lento (más bien ataque a claves ya expuestas). Eso es un modelo. No es una máquina que exista hoy, y los horizontes que circulan (2030, 2033, «los años 2030 o más tarde») son escenarios, no un consenso cerrado.

## Lo que es ruido

No hay un paper público que demuestre que la IA haya roto SHA-256 completo, RSA-2048 o las firmas de Bitcoin. Quien lo afirme está adelantando una conclusión que las propias agencias, en su texto, no sostienen.

La frase de Prince —«asume todo lo que use RSA o curvas elípticas»— es una **precaución** de alguien que dice haber sido informado en privado. No es una rotura reproducible. El Gobierno, en consulta con las empresas, dice que no hay amenaza inmediata y generalizada. Esa tensión no está resuelta en público. Lo honesto es dejarla a la vista, no elegir solo el titular más alarmante.

Tampoco ayuda confundir el paper de Anthropic (retículos postcuánticos, ataque impracticable) con una quiebra de RSA o de ECDSA. Son matemáticas distintas. Los rumores de finales de noviembre sobre una rotura de RSA no se han traducido, a esta fecha, en un resultado publicado que lo demuestre.

La primera frase de Musk («los protocolos más antiguos ya no son seguros») es más tajante que el comunicado oficial al que enlaza. El propio Musk, poco después, difundió la idea de que Bitcoin está a salvo «por ahora». Conviene leer las dos frases juntas, no solo la primera.

## Qué está haciendo Bitcoin

La red no tiene aún un cambio activado. El [BIP-360](https://bitcoin.org/bip/360/), ahora llamado Pay-to-Merkle-Root (P2MR), sigue en estado de borrador: propone un tipo de salida parecido a Taproot, pero sin el gasto por clave que queda expuesto a ataques de larga duración. No añade, por sí solo, firmas postcuánticas. El 3 de diciembre se corrigieron vectores de prueba en el repositorio de BIPs; eso no es una activación. Hay otros borradores más ambiciosos de migración por fases, también en discusión. Mientras no se active un cambio en el consenso, la protección práctica del usuario es, sobre todo, no dejar claves públicas innecesariamente a la vista.

## Qué puedes hacer tú (sin pánico)

Nada de lo anterior es una orden de vender, de comprar o de mover monedas a ciegas. Sí es higiene útil, también si el riesgo cuántico tarda años:

- No reutilices direcciones. Al gastar, el cambio debería ir a una dirección nueva que no haya revelado aún su clave pública. Muchas carteras con direcciones `bc1q` (SegWit nativo) lo hacen si no se fuerza lo contrario.
- Mira el formato: una dirección `bc1p` (Taproot) deja una clave visible al recibir; las que empiezan por `1`, `3` o `bc1q` la ocultan hasta el primer gasto, salvo que se hayan reutilizado o se haya expuesto la clave fuera de la cadena.
- Si una dirección ya gastó y aún tiene saldo, ese saldo cuenta como exposición por uso. Enviarlo a una dirección nueva y no volver a usarla reduce esa exposición de larga duración. No te protege, en cambio, del instante del gasto en la mempool frente a un hipotético ordenador cuántico muy rápido, que hoy no existe.
- No hace falta abandonar la web cifrada ni cambiar todas tus contraseñas por este titular: la migración postcuántica de internet ya está en marcha.
- Desconfía de quien te pida, con urgencia, enviar monedas «a una dirección cuántica segura» de un tercero. El fraude se alimenta del miedo.

Esto no es asesoramiento financiero. Es un recorte de lo que, a 3 de diciembre de 2026, está publicado y de lo que todavía no se ha enseñado. Si el briefing privado se convierte en un paper, habrá que leerlo. Hasta entonces, el dato más sólido sigue siendo este: no hay una rotura pública de SHA-256 ni de las firmas de Bitcoin, y el trabajo serio —migrar lo que sí es vulnerable a Shor, el día en que esa máquina exista— ya estaba sobre la mesa antes de este runrún.
