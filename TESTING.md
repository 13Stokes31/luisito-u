# TESTING — luisito-u

Comprobaciones manuales: cosas ya hechas que falta verificar a mano. Se marcan al
comprobarlas.

## Instalación para las pruebas

Sigue la [instalación local del README](README.md#empezar-un-proyecto). Puedes
usar una carpeta de paquetes temporal con `--package-path` si quieres aislar
las pruebas de los paquetes habituales.

## 0.1.0

- [x] **Instalación local.** `typst init @local/luisito-u:0.1.0 prueba` y
      `typst compile main.typ` desde la carpeta del proyecto generan el ejemplo
      de 20 páginas con Typst 0.15.1.
- [x] **Impresión a doble cara.** Con `doble-cara: true`, los números quedan
      a la izquierda en las páginas físicas pares y a la derecha en las
      impares, también al pasar de romanos a arábigos. Con `doble-cara: false`,
      todos quedan a la derecha.
- [ ] **Portada fiel al proyecto original.** Comparar con el PDF del alumno (carpeta
      «Plantilla Universidad San Luis» en Descargas): título grande en mayúsculas,
      Autores/Tutor/Centro abajo a la izquierda, convocatoria y logo al pie.
- [ ] **Texto** con sangría de primera línea y títulos de capítulo
      en verde; páginas iniciales con el título centrado en versalitas.
- [ ] **Anexos.** «Anexo I. Tablas de medidas», «Tabla I.1», y en el Capítulo 3 las
      citas «Anexo I» y «Anexo II» enlazan a su anexo.
- [x] **Contador de palabras.** Con `contar-palabras: true` sale «Extensión del
      trabajo: 1653 palabras» debajo del índice del ejemplo actual.
- [ ] **Intercambio con visillos-excelencia.** El `main.typ` de visillos compila con
      luisito-u cambiando solo el import, y al revés.
- [ ] **Fuentes.** Por defecto todo sale en Libertinus Serif y sin avisos. Al
      descomentar `fuente: "Times New Roman"` y `fuente-portada: "Calibri"` en el
      `main.typ`, el texto sale en Times y la portada en Calibri.
- [ ] **Proyecto real.** Pasar el proyecto original del alumno (sus capítulos y su
      `referencias.yaml`) a esta plantilla en una carpeta aparte, y comprobar que
      sale como su PDF y que el recuento de palabras es razonable.
- [ ] **Trabajo de ejemplo.** Leer el PDF de la plantilla de principio a fin: que no
      haya «??» ni citas rotas, que las gráficas usen el mismo color para los puntos
      y su curva, y que los números del texto (k, tiempos, 10.3 °C) coincidan con
      las tablas.
- [ ] **Datos desde el CSV.** Cambiar un valor en `Archivos/Datos/enfriamiento.csv`:
      cambian a la vez la tabla del Anexo I y las dos gráficas.
- [ ] **figura con borde y nota.** En la Figura 3.1 (montaje), borde negro completo
      y debajo «*Nota.* Elaboración propia.» en letra pequeña; la Figura 4.1 y la
      Tabla 4.2 también llevan nota. Con `borde: false` o sin `nota:`, desaparecen
      sin romper nada, y `@fig-montaje` sigue citando la figura.
