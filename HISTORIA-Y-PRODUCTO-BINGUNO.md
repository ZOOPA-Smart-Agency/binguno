# BINGUNO · Historia y producto

> Ficha canónica del juego: su historia real, la mecánica, una ficha de producto para
> reeditarlo y el revival digital. Última edición: 2026-07-25.

---

## 1. Origen y estreno — Gala «Somos Uno», 2019

BINGUNO se estrenó como **mecánica de recaudación en la gala benéfica «Somos Uno»**, celebrada en **2019** en el **estadio del RCD Espanyol** (RCDE Stadium, Cornellà-El Prat, Barcelona).

- **1.000 jugadores** participaron en directo.
- **Récord histórico de recaudación** de la gala: **triplicó (x3)** la del año anterior.
- **Beneficiarios**: causas benéficas vinculadas a la fundación **Invest for Children** y al **Hospital Sant Joan de Déu** (hospital infantil, Barcelona).
- **Rol del juego**: fue el formato de sorteo/recaudación con el que se movilizó a la sala.

> **Por qué importa**: no es un juego de fiesta, es un **formato de recaudación probado a gran escala**. Un estadio, 1.000 jugadores y el récord histórico de recaudación de la gala (x3 vs. el año anterior) para infancia y salud. Un activo reutilizable de Zoopa para galas benéficas, sorteos corporativos y activaciones de fundraising.

## 2. Autoría y propiedad

- **Autores**: **Carlos Ortet**, **Juan Antonio Rodríguez** y **David Ortet**.
- **Modelo matemático y simulación**: desarrollados bajo la supervisión del **Dr. J. A. Rodríguez**.
- **Propiedad**: © **Zoopa (Elab Studio SL)**. Todos los derechos reservados.
- **Naturaleza**: juego **original de Zoopa**, parte de una línea de juegos propios de la casa junto a *Extralife* (catalogado así en la documentación interna de empresa).

## 3. La mecánica

Rifa/bingo de **ventana deslizante** de 4 cifras, 10 premios. Detalle completo en [`REGLAS-BINGUNO.md`](REGLAS-BINGUNO.md).

- Boletos = números de **4 cifras** (`0000`–`9999`).
- Se sacan 4 bolas → primer número. Cada bola nueva **expulsa a la más antigua** → nuevo número, en cadena continua.
- Se juega hasta cantar y validar los **10 números ganadores**.

## 4. El nombre

**BING + UNO.** Guiño evidente: la gala se llamaba **«Somos Uno»** y el juego **BING·UNO** comparten el **«UNO»**. Además, cada tirada avanza sacando **una sola bola** nueva.

## 5. Ficha de producto (para reeditar)

Formato de **recaudación benéfica en directo** (gala, cena, evento corporativo).

| Componente | Descripción | Notas |
|------------|-------------|-------|
| **Urna** | Tómbola/urna transparente | Reutilizable; branding BINGUNO |
| **Bolas** | Dígitos 0–9, varias por dígito | Nº de bolas por dígito a definir |
| **Boletos** | Número de 4 cifras + serie | Talonario troquelado; generables desde el motor digital |
| **Panel de premios** | 10 huecos visibles | Físico (pizarra) o proyectado con el motor digital |
| **Presentador/a** | Conduce el sorteo y canta números | En 2019, en directo sobre el escenario |
| **Motor digital** | `binguno.html` proyectado | Sorteo, historial y premios en pantalla grande |

### Cómo se corre un evento

1. **Venta de boletos** (papel o generados/impresos desde el motor) — aquí se recauda.
2. **Arranque**: sacar 4 bolas → primer número. Proyectar con el motor digital.
3. **Deslizar** bola a bola; el público comprueba su boleto en cada número.
4. **«¡BINGUNO!»** → validar boleto contra el número en pantalla → registrar premio.
5. Repetir hasta **10 premios**. Cierre y entrega.

## 6. Revival digital (2026)

- **`binguno.html`** — motor de sorteo autocontenido (un solo archivo, sin dependencias, desplegable en cualquier hosting).
- Incluye: urna simulada, deslizamiento animado con arrastre de color por bola, historial de números, panel de 10 premios, momento «¡BINGUNO!» con confetti, generador e impresión de boletos, reglas integradas, atajos de teclado (Espacio / B), sonido, y branding Zoopa + créditos.
- **En vivo**: _(pendiente de publicar el enlace de GitHub Pages)_

## 7. Preguntas abiertas (menores)

- [ ] **¿Cómo se articuló la recaudación**: venta de boletos, pujas, aportación por número?
- [ ] **Ediciones posteriores**: ¿se usó en más ocasiones además de «Somos Uno» 2019?
- [ ] **Producción física**: ¿se conservan urna, boletos, artes, fotos o vídeo de la gala?
- [ ] **Reglas de urna**: nº de bolas por dígito en la versión física.

---

### Fuentes
- Gala «Somos Uno» 2019, autoría y datos de recaudación: **Carlos Ortet** (relato directo, 2026-07-25).
- Reglas: email original rescatado (2026).
