# Tablas de la IA de Pylos

Todas las posiciones de Pylos, ya resueltas. Las usa la IA de [pylos-ia-kit](https://github.com/gabriel-klettur/pylos-ia-kit), que lee solo los trozos que necesita en cada jugada. **No hay que descargar ni subir nada a mano.**

| Carpeta | Reglas | Con juego perfecto | Tamaño |
|---|---|---|---|
| `estandar` | Cuadrados y líneas, obligatorio recuperar 1 o 2 bolas | empate | 322 MB |
| `opcional` | Cuadrados y líneas, opcional recuperar | pierde quien empieza, en 46 jugadas | 298 MB |
| `solo-cuadrados` | Solo cuadrados, obligatorio recuperar 1 o 2 bolas | pierde quien empieza, en 40 jugadas | 107 MB |
| `solo-cuadrados-opcional` | Solo cuadrados, opcional recuperar | pierde quien empieza, en 40 jugadas | 106 MB |

En todas, pierde quien tiene que mover sin bolas en la reserva.

Cada carpeta contiene `index.json` (reglas y reparto en archivos), `lengths.bin` (tamaño de cada bloque), `part*.bin` (bloques comprimidos) y `SHA256SUMS`. El formato está explicado en el [apartado 2.4 del kit](https://github.com/gabriel-klettur/pylos-ia-kit/blob/main/docs/kit-ia-invencible/2-COMO-FUNCIONA-LA-IA.md).

El repositorio se publica con GitHub Pages, que admite 1 GB por sitio. Las cuatro tablas ocupan 834 MB: si hace falta otra, va en un repositorio aparte.
