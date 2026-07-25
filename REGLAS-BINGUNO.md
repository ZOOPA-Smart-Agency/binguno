# BINGUNO · Reglas del juego

> Juego original de Zoopa. Rifa con mecánica de **ventana deslizante** de 4 cifras.
> Reglas rescatadas del email original (2026) y fijadas como versión canónica.

---

## En una frase

Un número de **4 cifras que se desliza**: cada bola nueva que sale de la urna empuja a la más antigua fuera, generando una cadena continua de números. Se juega hasta repartir **10 premios**.

## Material

- **1 urna transparente** grande con bolas numeradas (dígitos 0–9).
- **Boletos** con un número de **4 cifras** cada uno.
- **10 premios** para repartir.

## Cómo se juega

1. **Participas** comprando como mínimo **1 boleto** BINGUNO (un número de 4 cifras).

2. **Arranque** — se sacan **4 bolas iniciales** de la urna, formando el primer número ganador posible:

   > p. ej. `1 – 5 – 6 – 2`

   - Si tienes ese número, gritas **«¡¡BINGUNO!!»**.
   - Si no aparece ningún ganador, continúa el juego.

3. **Deslizamiento** — la **primera bola se elimina**, las **3 restantes se mantienen en el mismo orden** y se saca **una bola nueva**, formando un nuevo número:

   > p. ej. ~~1~~ `5 – 6 – 2 – 9`  →  **5629**

   - Si tienes ese número, gritas **«¡¡BINGUNO!!»**.
   - Si no, se continúa.

4. **Y así sucesivamente**, bola a bola, hasta encontrar los **10 números ganadores** del BINGUNO.

## La mecánica, visualmente

```
Bolas que van saliendo:  1  5  6  2  9  4  ...

Ventana (número en juego), 4 cifras:
  [1 5 6 2]                → 1562   (nº 1, sale al sacar las 4 primeras)
     [5 6 2 9]             → 5629   (nº 2, cae la 1, entra el 9)
        [6 2 9 4]          → 6294   (nº 3, cae el 5, entra el 4)
           ...
```

Cada bola nueva **mata un número y crea otro**. Tu boleto puede aparecer en cualquier deslizamiento: ahí está la tensión del juego.

## Notas de diseño del juego

- **Sin reposición aparente**: en la mesa la bola eliminada se aparta a la vista, pero para que cualquier combinación de 4 cifras sea posible (incl. cifras repetidas, p. ej. `7788`), la urna debe contener **muchas bolas de cada dígito**. En la versión digital cada bola es un **dígito 0–9 equiprobable**, que es el modelo justo.
- **Espacio de números**: `0000`–`9999` → 10.000 combinaciones posibles.
- **Fin de partida**: cuando se han cantado y validado los **10 números ganadores**.

---

*Versión canónica · rescatada 2026-07-25. Ver la versión jugable en `binguno.html` (motor de sorteo) → botón «?» incluye estas mismas reglas y un diagrama animado.*
