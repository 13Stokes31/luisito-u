# ROADMAP — luisito-u

Lo que está por hacer o por decidir. Lo ya hecho pero sin comprobar está en
`TESTING.md`.

## Pendiente

### Mantener a la par con visillos-excelencia
Estado: **abierto**. Las dos plantillas comparten la configuración del `main.typ`
(basta con cambiar el import). Cualquier parámetro nuevo o arreglo de numeración,
anexos o contador hay que llevarlo a las dos. Las diferencias a propósito son la
portada, las fuentes, los tamaños de los títulos, la sangría y que luisito-u no
lleva cabecera con el capítulo.

### ¿Capítulos sin salto de página?
Estado: **propuesta**. El proyecto original tenía `salto-de-pagina-en-capitulo:
false` para que un capítulo siguiera en la misma página que el anterior. Ahora cada
capítulo empieza en página nueva (igual que en visillos-excelencia). Si se añade,
añadirlo en las dos plantillas.

## Decisiones registradas

- **Distribución local.** El [PR de Typst Universe](https://github.com/typst/packages/pull/6141)
  se cerró por el límite de paquetes por autor. El README documenta la
  instalación desde GitHub como paquete local.
- **Compatibilidad.** El ejemplo compila con Typst 0.13.0, el mínimo declarado.
  Esa versión muestra avisos de la dependencia transitiva Elembic 1.1.1.
