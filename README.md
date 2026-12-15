# Contabilidad PGC · Libro Diario

App web de una sola página (`index.html`, sin dependencias) para llevar la contabilidad según el Plan General Contable español.

- Libro diario con estética de cuaderno, asiento libre y asistente de compra/venta con IVA (472/477)
- Libro Mayor (cuentas en T)
- Inventario PMP / FIFO / LIFO
- Balance, Pérdidas y Ganancias, impuesto sobre beneficios y memoria automática
- Anotaciones por asiento que pasan a la memoria
- Consultas contables con la API de Anthropic (opcional: pide tu API key; se guarda solo en tu navegador)

Los datos se guardan en el `localStorage` del navegador. Usa «Copia de seguridad» de vez en cuando.

## Publicar en GitHub Pages
1. Crea un repositorio y sube `index.html` y `README.md`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / root.
3. Tu app estará en `https://TU_USUARIO.github.io/NOMBRE_REPO/`.
