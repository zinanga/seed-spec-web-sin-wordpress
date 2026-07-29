# Changelog

## v0.8 — 2026-07-29
Todas las cifras verificadas y con fuente y fecha, más una tabla de fuentes al
final. La spec ya no incumple su propia regla 1. Añadido el matiz decisivo del
dato de Veracode: el 45% se mide cuando NO se dan requisitos de seguridad
explícitos, que es precisamente lo que este documento aporta.

## v0.7 — 2026-07-29
Corregido: sí hay panel y se entra con credenciales. Lo que no hay es un login
propio, porque la identidad la valida GitHub. El panel pasa a tener su propio
apartado: es público, aloja la llave de escritura mientras editas y tiene la
política de contenidos más laxa del sitio.

## v0.6 — 2026-07-29
Seguridad reescrita con modelo de amenaza. El objetivo de un ataque en esta
arquitectura no es la web, es el repositorio: token del CMS, cuenta, CI y
dependencias. Medidas concretas para cada uno, y qué hacer si pasa.

## v0.5 — 2026-07-29
El reparto de decisiones. Nueva sección 0 que separa lo que ya está decidido,
lo que se lee de DESIGN.md, lo que se pregunta y lo que nunca se decide solo.
Nuevo DESIGN.md como plantilla de la parte variable de cada proyecto.
Añadidos el árbol de archivos y el orden de arranque en diez pasos.

## v0.4 — 2026-07-29
Se nombra el stack. Antes la spec describía requisitos ("un generador estático");
ahora dice qué hay en producción, con versiones, y por qué está cada pieza.
Nuevo: contrato de comandos npm, las seis puertas de calidad, los cuatro agentes
con su límite duro, y seguridad y CI declarativas.

## v0.3 — 2026-07-29
Primera versión. Reglas con la cicatriz documentada detrás de cada una,
lo que se firma al entrar y cuándo no usar el método.
