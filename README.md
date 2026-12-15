# rastro-demo

Repositorio de demostración de la action de [rastro](https://github.com/alesobDPL/rastro) (Privacy CI). Todo su contenido es sintético: no hay datos reales.

El PR de demostración añade una migración `.sql` con una columna de datos de salud sin clasificar en `rastro.yml`; la action debe comentar el PR y hacer fallar el check (`fail-on: sensitive`).