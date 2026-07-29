# Seed spec — Una web sin WordPress

**La IA resolvió el día 1. El día 2 es esto.**

Un stack que funciona y la lógica operativa que lo gobierna, para que tú y tu agente montéis un sitio de contenido sin WordPress detrás y podáis mantenerlo el año que viene.

**No es un boilerplate ni un tutorial.** Es el stack con nombres y versiones, el contrato de comandos, las puertas de calidad y los límites de cada agente. Y cada regla lleva pegada la cicatriz que la puso, porque una norma sin su historia es una norma que el siguiente borra porque le estorba.

Todo lo que hay aquí sale de construir y operar un sitio real, con sus fechas.

## Qué lleva dentro

- **El stack**, con versiones: Astro estático, contenido en Markdown y git, esquema Zod como contrato, Sveltia CMS como dashboard sin servidor, cabeceras y CSP declarativas, CI y auditoría semanal
- **Cinco dependencias de producción.** Ese número es el argumento entero
- **El contrato de comandos**: la puerta completa en un `npm run validar`
- **Seis puertas de calidad**, y por qué una de ellas se aprendió en vez de diseñarse
- **Cuatro agentes con límite duro escrito**, cada auditor casado con un solo script y prohibido de estimar
- **El árbol de archivos y el orden de arranque**, para que el agente no improvise la estructura
- **Seguridad con modelo de amenaza real**: aquí no atacan la web, atacan la tubería que la construye. Token de alcance mínimo, rama protegida, CI endurecida y recuperación en veinte minutos
- **Lo que firmas al entrar** y **cuándo NO usar esto**
- **Todas las cifras con fuente y fecha**, porque la regla 1 del documento se aplica al documento

---

## Empezar

1. Pulsa **Use this template** arriba, o copia los tres archivos a la raíz de tu proyecto.
2. **Rellena [`DESIGN.md`](DESIGN.md)**, que es lo único variable de un proyecto a otro: qué es el sitio, qué se publica, la voz, los colores y sus roles, y los terceros permitidos.
3. Abre tu agente en la carpeta del proyecto y pégale esto:

```
Lee SPEC.md y DESIGN.md de este proyecto y respétalos en todo lo que hagas.
SPEC.md decide el cómo y no se discute. DESIGN.md decide el qué.
Antes de escribir nada, dime qué vas a hacer y qué archivos vas a tocar.
Si algo de lo que te pido contradice la spec, párate y dímelo en vez de decidir por tu cuenta.
```

4. Apunta tu primera decisión en [`DECISIONES.md`](DECISIONES.md).

## Los tres archivos

| Archivo | Quién lo decide | Qué contiene |
|---|---|---|
| `SPEC.md` | Ya está decidido | El stack, cómo se conectan las piezas, los comandos, las puertas, los límites de cada agente |
| `DESIGN.md` | **Tú, antes de empezar** | Qué es el sitio, qué se publica, la voz, la identidad, los terceros |
| `DECISIONES.md` | Se va llenando | Cada decisión con su fecha, y las lecciones cuando algo se rompe |

El reparto es el punto entero: **el agente no elige stack, no inventa cómo se conectan las piezas y no rellena huecos**. Lo que no está decidido lo pregunta, una vez y corto.

---

## Qué resuelve

Crear una web con IA ya es trivial. Lo que la IA dejó huérfano es **el día 2**: quién escribe sin romper nada, quién revisa antes de publicar, cómo sales del lock-in, quién lo mantiene.

WordPress resolvió eso hace veinte años y a cambio pide mantenimiento activo, un ecosistema con miles de vulnerabilidades al año y un rendimiento mediocre.

Esta spec construye el día 2 sin heredar esos costes.

## Cuándo NO usarla

Está en la propia spec, sección 11, y va en serio. Si tienes muchos editores con permisos finos, una aplicación con estado, ecommerce de verdad o dependencia fuerte de plugins, **WordPress es la respuesta correcta**. El mejor método es el que su dueño va a usar de verdad.

---

## Contribuir

Es una v0.8 y está pensada para modificarse. Si la usas y le cambias algo importante, abre un issue y cuéntalo. La siguiente versión será mejor.

En el [CHANGELOG](CHANGELOG.md) está lo que ha cambiado en cada versión y por qué.

Lo que más ayuda: **cicatrices propias**. Si una regla te falló o te faltó una, eso es exactamente el material que hace útil este documento.

## Licencia

[CC BY 4.0](LICENSE). Úsala, cámbiala y publícala citando el origen.
