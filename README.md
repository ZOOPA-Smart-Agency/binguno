# BINGUNO

**Juego original de Zoopa** — una rifa/bingo con mecánica de **ventana deslizante** de 4 cifras y 10 premios. Este repo rescata el juego, lo documenta y lo reconstruye en digital.

> Estrenado en la gala benéfica **«Somos Uno»** (2019, estadio del RCD Espanyol) ante **1.000 jugadores**. **Récord histórico de recaudación de la gala: x3 frente al año anterior**, para la fundación **Invest for Children** y el **Hospital Sant Joan de Déu**.

## Jugar

▶ **[Abrir el motor de sorteo](https://zoopa-smart-agency.github.io/binguno/)** _(GitHub Pages)_

Pensado para **proyectar en pantalla grande** durante un evento.

- **Empezar** saca las 4 primeras bolas → primer número.
- **Sacar bola** (o `Espacio`) desliza la ventana: cae la más antigua, entra una nueva.
- **¡BINGUNO!** (o `B`) registra un ganador con el número en juego.
- Historial de números, panel de 10 premios, confetti y sonido.
- Botón **🎫** genera e imprime boletos; botón **?** muestra las reglas.

## Archivos

| Archivo | Qué es |
|---------|--------|
| [`binguno.html`](binguno.html) | **Motor de sorteo** jugable. Un solo archivo, sin dependencias, offline. |
| [`REGLAS-BINGUNO.md`](REGLAS-BINGUNO.md) | Reglas canónicas (rescatadas del email original). |
| [`HISTORIA-Y-PRODUCTO-BINGUNO.md`](HISTORIA-Y-PRODUCTO-BINGUNO.md) | Historia, ficha de producto y caso «Somos Uno». |
| [`onepager-binguno-20260725.html`](onepager-binguno-20260725.html) · [PDF](onepager-binguno-20260725.pdf) | **One-pager / caso**: características técnicas, ventajas vs. bingo tradicional y modelo matemático. |

## Cómo funciona (mecánica)

Los boletos son números de **4 cifras** (`0000`–`9999`). Se sacan 4 bolas y se forma el primer número; a partir de ahí, **cada bola nueva expulsa a la más antigua**, generando una cadena continua de números hasta repartir los 10 premios.

```
Bolas:  1  5  6  2  9  4 ...
        [1 5 6 2]            → 1562
           [5 6 2 9]         → 5629
              [6 2 9 4]      → 6294  ...
```

## Desarrollo y despliegue

Es un archivo estático autocontenido. Para verlo en local:

```bash
python3 -m http.server 8756
```

Y abrir `http://localhost:8756/binguno.html`. Para desplegar, basta con servir el HTML tal cual (GitHub Pages, Cloudflare Pages o el servidor de Zoopa).

## Créditos

- **Autores**: Carlos Ortet · Juan Antonio Rodríguez · David Ortet
- **Modelo matemático y simulación**: bajo la supervisión del **Dr. J. A. Rodríguez**
- **Contacto**: hola@zoopa.es

## Licencia

© Zoopa (Elab Studio SL). Todos los derechos reservados.
