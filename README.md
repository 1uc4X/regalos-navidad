# Regalos de Navidad 2026

Lista de deseos familiar: cada adulto agrega ideas de regalo (tope $30.000) y los demás eligen en secreto qué comprar, sin repetir.

- Página estática (`index.html`) publicada con GitHub Pages.
- Datos y login en Supabase (proyecto `regalos-navidad`, región São Paulo).
- Solo entran los 4 correos de la tabla `participants`. Cualquier otro correo puede pedir un link, pero la base de datos no le muestra nada.
- La base de datos impide que el dueño de una lista vea qué le eligieron, y nadie puede ver quién eligió cada regalo.

La llave que aparece en `index.html` es la llave pública (publishable) de Supabase: está hecha para ir en el navegador. La protección está en las reglas de `supabase/schema.sql`.
