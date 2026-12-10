# Design system (tomado del sitio actual)

## Colores

| Token | Valor | Uso en el sitio actual |
|---|---|---|
| `--color-primary` | `#007BFF` | Botones, enlaces, títulos destacados |
| `--color-primary-strong` | `#1775FF` | Hover y fondos de sección |
| `--color-accent` | `#AA9DF5` | Detalles en lavanda (logo) |
| `--color-warm` | `#F58220` | Llamados a la acción secundarios |
| `--color-surface` | `#F0F2F1` | Fondos claros |
| `--color-border` | `#CACCCB` | Bordes |
| `--color-text-muted` | `#575757` | Texto secundario |

Antes de usar un color para texto, revisa el contraste con un verificador WCAG (mínimo 4.5:1 para texto normal).

## Tipografía

- Títulos: **Roboto**
- Texto: **Open Sans**
- Escala sugerida: 14 / 16 / 20 / 24 / 32 / 40 px

## Componentes

- Botón primario y secundario
- Tarjeta de servicio (ícono, título, texto)
- Tarjeta de arriendo (imagen, nombre, lista, botón "Solicitar")
- Acordeón de preguntas frecuentes
- Formulario de contacto
- Contadores (350 pacientes, 1.800 procedimientos)
- Encabezado con menú móvil y pie de página

## Contraste (revisado dic. 2026)

| Combinación | Contraste | WCAG AA (4,5:1) |
|---|---|---|
| Blanco sobre lavanda #AA9DF5 | 2,37:1 | No cumple |
| Lavanda sobre gris #F0F2F1 | 2,11:1 | No cumple |
| Blanco sobre azul #1775FF | 4,18:1 | Solo texto grande |
| Azul #007BFF sobre gris #F0F2F1 | 3,54:1 | Solo texto grande |
