# Datos y fuentes

La wiki se exporta desde documentos y catálogos estructurados; no carga estos datos automáticamente en el juego.

- Documentación remota de juegos: [d4b3eee](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/tree/d4b3eeeb1b4ce61e495a8d975e52505787d5deec), rama `claude/supermarket-mania-minigame-xn2it8`.
- Show: [ab7d01a](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/tree/ab7d01a9ff836b529526b33a54c06e7b50bf14ab), rama `trabajo/show`, pendiente de integración.
- Biblia Astra: [`docs/narrativa`](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/tree/d4b3eeeb1b4ce61e495a8d975e52505787d5deec/docs/narrativa), incorporada a la revisión del juego; base parcial de regiones, presencia, expedientes y reproducción de escenas integrada.
- Base Astra, cuadernos K07 y armas: código integrado en la revisión `d4b3eee`; el motor completo y los efectos especializados de premios siguen en desarrollo; Campaña incorpora 36 contratos principales.

Para actualizar se usa `docs/wiki/generar.py` desde el repositorio del juego, con una revisión remota explícita y un checkout separado de la wiki. El exportador no hace commits ni pushes. Los NPC usan IDs estables y cada misión enlaza la recompensa de su catálogo.

Los recuerdos privados, las conversaciones personales y los datos de salud no se trasladan a estas páginas.

## Catálogos descargables

- [audio/lineas-mundo.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/audio/lineas-mundo.json)
- [audio/lineas.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/audio/lineas.json)
- [audio/reparto-voces.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/audio/reparto-voces.json)
- [audio/resumen.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/audio/resumen.json)
- [audio/tomas.csv](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/audio/tomas.csv)
- [datos/campana.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/campana.json)
- [datos/elementales.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/elementales.json)
- [datos/encuentros.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/encuentros.json)
- [datos/figuras.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/figuras.json)
- [datos/recompensas.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/recompensas.json)
- [datos/regiones-recursos.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/regiones-recursos.json)
- [datos/relaciones.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/relaciones.json)
- [datos/reparto.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/reparto.json)
- [datos/secretos.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/secretos.json)
- [datos/vidas.json](https://raw.githubusercontent.com/wiki/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/datos/vidas.json)


## Instaladores verificados

La versión [219](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/releases/tag/apk-219) compila `d4b3eeeb1b4ce61e495a8d975e52505787d5deec` e incluye este bloque del motor. Los cuatro trabajos terminaron correctamente y sus descargas respondieron HTTP 200. [Detalles y alcance](Granja-Fluidez). Esta verificación corresponde a esa versión; los avances posteriores de otras ramas requieren su propia compilación.
