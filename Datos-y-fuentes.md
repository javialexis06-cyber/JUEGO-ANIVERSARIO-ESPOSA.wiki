# Datos y fuentes

La wiki se exporta desde documentos y catálogos estructurados; no carga estos datos automáticamente en el juego.

- Documentación remota de juegos: [ef8c414](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/tree/ef8c414aa43907ceb7fe3630f41d2b17260ed6d3), rama `claude/supermarket-mania-minigame-xn2it8`.
- Show: [ab7d01a](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/tree/ab7d01a9ff836b529526b33a54c06e7b50bf14ab), rama `trabajo/show`, pendiente de integración.
- Biblia Astra: [`docs/narrativa`](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/tree/ef8c414aa43907ceb7fe3630f41d2b17260ed6d3/docs/narrativa), incorporada a la revisión del juego; base parcial de regiones, presencia, expedientes y reproducción de escenas integrada.
- Base Astra, cuadernos K07 y armas: código integrado en la revisión `ef8c414`; el motor completo y los efectos especializados de premios siguen en desarrollo; Campaña incorpora 36 contratos principales.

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


## Publicación y compilación

El motor de pastoreo está publicado en `ef8c414a`; [alcance, comprobaciones y descargas](Granja-Pastoreo). La entrega [220](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/releases/tag/apk-220) corresponde exactamente a `ef8c414aa43907ceb7fe3630f41d2b17260ed6d3`: los cuatro trabajos terminaron correctamente y sus cuatro descargas respondieron HTTP 200. La ejecución manual resolvió el rechazo HTTP 422 de la credencial de automatización. La entrega [219](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/releases/tag/apk-219), commit `d4b3eeeb`, queda como referencia histórica del bloque anterior y no incluye el pastoreo posterior.
