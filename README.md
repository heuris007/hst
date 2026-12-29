# HST Systems (versión web, demostración)

Versión web pública de HST Systems para probar el programa en el navegador:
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

## Caja cifrada (datos reales, solo con tu clave)

- El archivo `caja.json` guarda los datos reales de la empresa **cifrados**
  (AES-GCM con clave derivada por PBKDF2, 600.000 vueltas). En el
  repositorio solo hay texto cifrado: sin la clave de la caja no se puede
  leer ningún cliente, monto ni factura.
- Para entrar: en la pantalla de acceso (o en **Configuración → Caja
  cifrada**) escribe la clave de la caja y pulsa **«Abrir mi caja
  cifrada»**. Se descifra solo en tu navegador y nada queda guardado en
  claro. La clave nunca va en el repositorio ni en el código.
- **Si pierdes la clave, la caja no se puede abrir.** No hay recuperación:
  guárdala donde solo tú sepas.
- **Actualizar la caja** cuando haya facturas nuevas: entra a la caja,
  pulsa **«Descargar caja actualizada»** y sube ese archivo a GitHub
  reemplazando `caja.json`. Los cambios hechos dentro de la caja no se
  guardan solos: si sales sin descargar y subir, la caja sigue como estaba.
- El modo demo sigue separado, con datos de ejemplo.

## HST Systems (mejora máxima, 2026-12-28)

- Inicio con siguiente paso y dinero grande; semáforo pre-emisión en Nueva factura.
- Centro de cobros con promesas, buscador universal Ctrl+K, cierre mensual DGII guiado.
- Respaldo verificable SHA-256, roles/auditoría e inventario mínimo por sucursal.
- La caja cifrada sigue intacta y solo se abre con su clave.
