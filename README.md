# HST · Sistema de Facturación (versión web, demostración)

Versión web pública de HST para probar el programa en el navegador:
**https://heuris007.github.io/hst/**

## Cómo entrar

- **Primera vez:** al abrir la página se crea el **administrador único**
  (nombre, usuario y clave). Ese administrador es quien crea los demás
  perfiles, les asigna una **clave provisional**, y puede activarlos,
  desactivarlos o eliminarlos.
- **Perfiles creados por el administrador:** entran con su usuario y su
  clave provisional, y el programa les pide cambiarla por una suya antes
  de usarlo.

## Límites honestos de esta versión

- Es una **demostración** en ambiente de pruebas: **no envía nada a la
  DGII** («DGII Pruebas · Sin envío») y todos los datos sembrados son de
  ejemplo.
- GitHub Pages es estático: el acceso es una **puerta en la página** y los
  datos (perfiles y registros) viven en el **almacenamiento local de tu
  navegador**. No es seguridad de servidor: quien tenga acceso a ese
  navegador puede llegar a los datos locales, y si se borra el
  almacenamiento del navegador, se pierde lo guardado. No uses aquí
  claves que uses en otros lugares.
- Cada navegador/equipo tiene su propio administrador y sus propios
  datos; no se sincronizan entre equipos.
