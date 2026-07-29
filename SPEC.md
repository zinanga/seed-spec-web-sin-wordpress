# Seed spec — Una web sin WordPress

**La IA resolvió el día 1. El día 2 es esto.**

`v0.8` · Un stack que funciona y la lógica operativa que lo gobierna, para que tú y tu agente montéis un sitio de contenido sin WordPress detrás y podáis mantenerlo el año que viene.

Cada regla lleva pegada la cicatriz que la puso. No es adorno. Una norma sin su historia es una norma que el siguiente borra porque le estorba, y entonces vuelve a pasar lo mismo.

Todo lo que hay aquí sale de construir y operar un sitio real, con sus fechas. La idea es que **tu proyecto solo tenga sus propias cicatrices, no las mías heredadas.**

---

## Cómo se usa

Copia este documento a la raíz de tu proyecto como `SPEC.md` y pásaselo a tu agente antes de pedirle nada.

```
Lee SPEC.md y DESIGN.md de este proyecto y respétalos en todo lo que hagas.
SPEC.md decide el cómo y no se discute. DESIGN.md decide el qué.
Antes de escribir nada, dime qué vas a hacer y qué archivos vas a tocar.
Si algo de lo que te pido contradice la spec, párate y dímelo en vez de decidir por tu cuenta.
```

---

## 0. Reparto de decisiones

Esta sección existe para que el agente no tenga que elegir nada, y para que no rellene huecos con lo primero que le venga. **Lo que no está decidido, se pregunta. Lo que no se pregunta, se inventa.**

**Ya está decidido aquí. No lo discutas, no lo sustituyas por algo mejor, no propongas alternativas.**
El generador y su versión. El formato del contenido. Que el esquema sea el contrato y rompa el build. El CMS y su versión exacta. Cómo se conectan las piezas. El contrato de comandos. Las puertas y su orden. Los límites de cada agente. Que publicar sea una herramienta separada. Que las cabeceras vivan en configuración.

**Está en `DESIGN.md`, y lo lees de ahí.**
Nombre, dominio y propósito del sitio. Los tipos de contenido y sus campos. La voz. Los colores, la tipografía y sus roles. Los terceros permitidos. Qué cuenta como listo para publicar en este proyecto.

**Se pregunta al humano, una vez y corto, sin sobre-explicar.**
Cualquier hueco de `DESIGN.md` que haga falta para el paso que toca ahora. Nada más: no preguntes por lo que no necesitas todavía.

**Nunca se decide solo.**
Añadir una dependencia. Cambiar una URL publicada. Tocar el esquema. Publicar. Reorganizar carpetas. Meter un tercero. Si crees que algo de esta lista hace falta, **enseña el conflicto y deja decidir**, sin arbitrar en silencio hacia ningún lado.

> **La cicatriz.** Cuando una configuración escrita en abstracto choca con la primera pieza real, la tentación es resolverlo por dentro y seguir. No lo hagas: enseña el choque, deja que se decida, y actualiza la configuración con lo decidido. Un arbitraje silencioso es una decisión sin dueño y sin fecha, que es la peor clase de decisión.

---

## 1. Qué estamos construyendo, y contra qué

Crear una web con IA ya es trivial. Lo que la IA dejó huérfano es el **día 2**: quién escribe sin romper nada, quién revisa antes de publicar, cómo sales del lock-in, quién lo mantiene. Y hay una trampa añadida: si tocas a mano el código que generó un builder de IA, el builder ya no puede seguir editándolo con fiabilidad. El sitio queda huérfano por los dos lados.

WordPress resolvió el día 2 hace veinte años, y el precio son dos cifras.

**Seguridad.** En 2025 se registraron **11.334 vulnerabilidades nuevas** en su ecosistema, un 42% más que las 7.966 de 2024. El 91% en plugins, y solo dos en el núcleo. Las altamente explotables subieron un 113%. Y el dato que de verdad rompe la rutina de mantenimiento: la mediana ponderada hasta la primera explotación fue de **cinco horas**, con un 45% de los casos explotados en las primeras veinticuatro. Actualizar los lunes ya no es una defensa. *(Patchstack, informe anual 2026)*

**Rendimiento.** Alrededor del **45% de los sitios WordPress aprueba Core Web Vitals**, el último entre las grandes plataformas medidas. Aquí conviene ser justo: su problema no es la capacidad de respuesta, que está en un 86%, sino la carga. Y la plataforma pone el suelo, no el techo: un WordPress bien montado, con tema ligero y disciplina de imágenes, pasa de sobra. *(Core Web Vitals Technology Report, CrUX y HTTP Archive; la cifra se mueve cada mes)*

**Esto construye el día 2 sin heredar esos costes.**

| Debilidad de la creación con IA | Cómo se resuelve aquí |
|---|---|
| Sin gestión del día 2 | Contenido separado del código, en Markdown y YAML |
| Sin roles ni flujos | Permisos de git y GitHub + token de alcance mínimo |
| Nada que un agente pueda operar | Scripts npm con contrato, el WP-CLI casero |
| Lock-in estructural | Markdown portable: cambiar de stack cuesta una tarde |
| Sin staging, copias ni auditoría | git + CI + auditoría semanal programada |

| Debilidad de WordPress | Cómo se evita |
|---|---|
| Mantenimiento activo obligatorio | HTML estático, sin plugins que parchear |
| Miles de vulnerabilidades del ecosistema al año | No hay ecosistema: 5 dependencias de producción |
| Contenido en una base de datos opaca | Contenido en git: diff, historial, revertir, ramas |
| El admin como superficie de ataque | Dashboard estático que habla con la API de GitHub |

---

## 2. La doctrina, en una línea

**La IA decide, el código ejecuta.**

El agente aporta juicio: qué hacer, cuándo, si algo huele mal. Toda acción se ejecuta por una interfaz determinista y verificable, un script, un esquema, una API. Nunca por generación libre en producción.

Un modelo es excelente decidiendo y pésimo garantizando. Si le pides que revise el SEO, improvisará una opinión distinta cada vez. Si le das `npm run seo:check`, obtienes el mismo veredicto siempre, con código de salida, y el agente aporta lo único que la máquina no tiene: interpretación y prioridad.

Cuatro corolarios que se aplican en todo el documento:

1. **Las cifras nunca las inventa la IA.** Salen de scripts o de APIs. Sin fuente, hueco explícito.
2. **Todo lo que hace un agente es auditable y reversible.** Informe en disco, commit, borrador, revertir.
3. **Frecuencia alta, herramienta ligera. Frecuencia baja, herramienta pesada con humano delante.** El coste y el riesgo se alinean solos.
4. **Publicar es siempre decisión humana.**

> **Por qué esto no es paranoia, con el dato y su matiz.** Veracode probó más de cien modelos sobre ochenta tareas reales de programación: en el **45% de los casos el código generado introducía vulnerabilidades de la lista OWASP Top 10**. Y no mejora con el tiempo ni con el tamaño del modelo. En su actualización de 2026, tras evaluar más de ciento cincuenta, la tasa seguía clavada donde estaba dos años antes, mientras la corrección de sintaxis superaba el 95%. Escriben código que compila y falla en seguridad casi la mitad de las veces. *(Veracode, GenAI Code Security Report 2025 y actualización 2026)*
>
> **Y aquí está el matiz que justifica este documento entero:** esa medición se hace **cuando no se le dan requisitos de seguridad explícitos**. El propio Veracode señala que el problema del vibe coding es precisamente que nadie los especifica, y que así las decisiones de seguridad se dejan al modelo. Un documento como este es exactamente eso que falta.
>
> Si quieres el caso concreto en vez de la estadística: en 2025 se divulgó una vulnerabilidad que afectó a **más de 170 aplicaciones en producción** creadas con un generador de IA, porque las tablas se creaban sin activar el control de acceso por filas. Cualquiera con la clave pública del cliente podía leer o modificar cualquier registro: correos, datos de pago, credenciales. No fue un fallo de código, fue un **valor por defecto heredado** por todo el que construyó ahí. *(CVE-2025-48757)*

---

## 3. El stack que funciona

Esto es lo que hay en producción, no una recomendación en abstracto. Las versiones son de julio de 2026: **verifica la compatibilidad hoy, no te fíes de esta lista dentro de seis meses.**

| Pieza | Qué es | Por qué está |
|---|---|---|
| **Astro `^7`**, salida estática, Node ≥22.12 | Generador | HTML puro, 0 KB de JS por defecto |
| **Markdown + YAML en git** | Base de datos editorial | Historial, autoría, revertir y ramas, gratis |
| **Zod** en `src/content.config.ts` | El contrato | El build **falla** si el contenido no cumple |
| **Sveltia CMS**, fijado en `0.170.5` | Dashboard sin servidor | Formularios en el navegador que hacen commits |
| **Fontsource**, fuentes autoalojadas | Tipografía | Soberanía y RGPD, sin fuentes remotas |
| **Vercel** con `vercel.json` | Hosting y cabeceras | Seguridad como configuración, no como plugin |
| **sitemap / RSS / JSON-LD / llms.txt** en build | SEO | Declarativo desde el frontmatter |
| **GitHub Actions** | CI y auditoría semanal | El sistema se vigila solo |
| **Dependabot** | Dependencias | Un PR agrupado por semana |
| **Analítica sin cookies** | Medición | Sin banner de consentimiento |

**Dependencias de producción: cinco.** `astro`, `@astrojs/rss`, `@astrojs/sitemap` y las fuentes. Ese número es lo que hace inofensivo un `npm audit`, y es el contraste directo con las miles de vulnerabilidades anuales de un ecosistema de plugins: **no hay ecosistema que vigilar.**

**El CMS se fija con versión exacta, sin `^`.** Es pre-1.0 y no quieres que se mueva solo.

> **La cicatriz que decide el CMS.** El CMS estaba elegido en el plan y resultó **incompatible con la versión del framework**, por sus dependencias declaradas. Se descartó con la evidencia delante, no con una opinión, y se cambió el mismo día. La regla: **verifica los peerDeps contra TU versión hoy.** La fama de una herramienta es de hace dos años.
>
> Y el consuelo estructural: como el contenido es portable, cambiar de CMS cuesta una tarde. **Elegir CMS deja de ser un matrimonio.**

> **La cicatriz del bundle.** Al añadir el CMS, la comprobación de tipos empezó a morir por falta de memoria. Su paquete, casi dos megas, vivía en la carpeta pública, que TypeScript escaneaba por defecto. **Al añadir cualquier bundle de terceros, mira en ese momento qué herramientas lo van a escanear y excluyelo explícitamente.**

### Dónde va cada cosa

No hay margen aquí. Esta es la disposición y no se reorganiza.

```
src/
  content.config.ts      ← el contrato. Fuente de verdad del modelo de contenido
  content/               ← el contenido. Lo único que el agente editor puede tocar
  styles/tokens.css      ← los tokens visuales. Fuente de verdad del aspecto
  components/
  layouts/
  pages/
public/
  admin/                 ← el CMS. Bundle de terceros: excluido de los escaneos
scripts/                 ← los comandos de la casa, uno por archivo
handoffs/                ← informes de los agentes, en JSON
.github/
  workflows/             ← CI y auditoría semanal
  dependabot.yml
astro.config.mjs
vercel.json              ← cabeceras y política de contenidos
tsconfig.json            ← excluye public/
SPEC.md · DESIGN.md · DECISIONES.md
```

Dos reglas sobre esta estructura, y las dos vienen de haberlas incumplido:

**El contenido y los tokens son las dos fuentes de verdad.** Todo lo demás se deriva o se reconstruye. Si algo duplica un valor que ya vive en uno de esos dos sitios, está mal: que lo lea en vivo.

**El agente editor solo escribe en `src/content/`.** Nunca código, nunca estilos, nunca configuración. Ese límite es del agente, no del humano.

### Orden de arranque

De vacío a sitio verificado. Sin saltarse pasos y sin adelantar los siguientes.

1. **Lee `DESIGN.md`.** Si falta algo que haga falta para el paso 2, pregúntalo ahora y de una vez.
2. **El contrato primero.** Escribe `content.config.ts` con los tipos de `DESIGN.md`, con la descripción en rango obligatorio, el borrador activado por defecto y el campo de medición. Antes que ninguna página.
3. **Una pieza de contenido real de cada tipo**, aunque sea de relleno, para que el contrato se pruebe contra algo. Un esquema que nunca ha visto contenido no está probado.
4. **Los tokens y los layouts.** El aspecto sale de `tokens.css`, y cada color declara su rol y su ratio medido.
5. **Las páginas.** Índices, detalle, y las URLs decididas de una vez y para siempre.
6. **Los comandos.** Los scripts de la sección 5, cada uno con su porqué escrito en la cabecera del archivo y su salida en JSON.
7. **Las puertas.** `validar` en verde, incluida la visual con los tamaños de pantalla enumerados.
8. **El CMS.** Configúralo como espejo del contrato, y ajusta la política de contenidos del panel. Aquí es donde vas a friccionar; es normal y se paga una vez.
9. **Cabeceras, CI y dependencias.** Y comprueba las cabeceras contra la URL viva, no contra el archivo.
10. **Publica una pieza de principio a fin**, con la firma humana, para saber que el circuito entero está cerrado.

> **Por qué el contrato va antes que todo.** Si escribes páginas primero, el esquema acaba describiendo lo que ya hiciste en vez de gobernarlo, y los campos que no pusiste al principio no se añaden nunca. El orden no es estético: es lo que hace que la medición y el SEO estén en el tipo y no encima.

---

## 4. El contenido

### El esquema es el contrato

Un solo archivo define cada tipo de contenido, y el build falla si algo no encaja. Es la inversión de la lógica clásica: allí el panel acepta cualquier cosa y los plugins parchean después; aquí **publicar contenido inválido es imposible**.

El panel de edición es un **espejo** del contrato, nunca su dueño.

### El modelo se decide por lo que produces de verdad

No "posts y páginas". La pregunta correcta es qué produces: lo contado, lo enumerado, las acciones con progreso, lo que crece sin narrativa. Cada uno es una colección con sus campos.

Tres campos con intención, que son los que marcan la diferencia:

- **`descripcion` con rango obligatorio de 70 a 160 caracteres**, porque hace doble uso como entradilla y como meta description. El SEO no es una capa añadida, está en el tipo.
- **`borrador: true` por defecto.** Nada nace publicado.
- **El campo de medición desde el día uno.** Si no está en el contrato antes de que exista el primer informe, la medición no llega nunca.

Y para imágenes densas, `alt` con mínimo de caracteres obligatorio. Si la pieza es densa, un alt de tres palabras es mentira.

> **La cicatriz de la medición.** El campo que conecta cada pieza con su origen entró el día uno, antes de que existiera un solo informe que lo usara. Fue la única razón de que meses después se pudiera medir algo. Los campos añadidos después solo describen el futuro: el pasado ya se perdió.

### Las URLs se deciden el día 1 y son para siempre

Y en cuanto cambies una, redirección, aunque la vieja haya vivido tres horas. La disciplina importa más que la opción concreta.

---

## 5. Las superficies: los comandos de la casa

Este es el WP-CLI casero, y es lo que convierte a un agente en operario en vez de en aprendiz de brujo. Cada comando devuelve un veredicto y un código de salida.

```
check           → comprobación de tipos
lint:contenido  → reglas editoriales más allá del esquema
seo:check       → auditoría SEO determinista sobre la salida del build
perf:audit      → rendimiento contra la URL viva, con presupuesto
sec:audit       → npm audit de producción + cabeceras contra la URL viva
validar         → check + build + lint:contenido + seo:check   ← la puerta completa
informe         → agrega los informes en disco + actividad de git
```

Dos reglas sobre estos comandos.

**Los agentes leen su salida, no revisan a ojo.** Cada script escribe JSON y sale con error si hay fallos.

**Si un comando no cubre algo, se amplía el comando.** No se improvisa una alternativa esa vez.

Y el de informes lleva escrita su propia honestidad: las cifras salen solo de los JSON, y si un dato no está, el informe dice *sin dato*. Nunca lo estima.

---

## 6. Las puertas: verificar ES el método

| # | Puerta | Qué garantiza |
|---|---|---|
| 1 | **Contenido** — el esquema en el build | Publicar contenido inválido es imposible |
| 2 | **Editorial** — `lint:contenido` | Slugs, referencias que existen, campos de medición |
| 3 | **Publicación** — `validar` | Sin verde no hay push |
| 4 | **Visual con los tamaños de pantalla ENUMERADOS** | 390px y escritorio, medidos: desbordes, zonas de toque, texto diminuto |
| 5 | **Seguridad** — cabeceras contra la URL viva + `npm audit` | Lo que declaraste llegó de verdad a producción |
| 6 | **Continua** — CI en cada push + auditoría semanal | El sistema se vigila solo y abre incidencia si algo regresa |

En cada push y cada propuesta de cambio: tipos, build, lint de contenido y SEO. El informe se guarda como artefacto **aunque el proceso falle**, que es justo cuando quieres leerlo.

Cinco de esas seis se diseñaron. La cuarta se aprendió.

> **La cicatriz, y es la más importante de todas.** El front se construyó, se desplegó y se dio por bueno revisando solo escritorio. Bastó abrirlo en un móvil para encontrar en minutos lo evidente: sin menú, un sello pisando el título, un botón echando la navegación fuera de pantalla.
>
> Lo que enseña no es "revisa el móvil". Es que el agente **podía** haber auditado eso, y de hecho montó la auditoría automática después en veinte minutos. No lo hizo porque nadie lo había puesto en la definición de terminado. **La capacidad del modelo no sustituye a la definición de la puerta.** Un agente verifica lo que su lista enumera, y lo que no está en la lista no existe.
>
> Ante un fallo básico que encuentra el usuario, la pregunta buena no es cómo se me pasó, sino **qué le falta a la puerta**, y añadirlo ese mismo día.

> **Corolario.** La primera vez que una puerta nueva falla, casi siempre tiene razón: es calibración, no un contratiempo. Mejor un falso positivo que enseña al script que una revisión a ojo que no caza nada.

---

## 7. El equipo: agentes con límites escritos

Cuatro roles, y lo importante de cada uno es el límite, no la capacidad.

| Agente | Qué es | Límite duro |
|---|---|---|
| **Editor** | Redactor con la voz de la casa | Solo escribe **dentro de la carpeta de contenido**. Jamás código, estilos ni configuración |
| **Auditor SEO** | Diagnóstico | Solo lectura, casado con `seo:check` |
| **Analista de rendimiento** | Diagnóstico | Solo lectura, casado con `perf:audit` |
| **Auditor de seguridad** | Diagnóstico | Solo lectura, casado con `sec:audit` |

**Cada auditor tiene exactamente un instrumento y su prompt le prohíbe estimar.** No pueden inventarse una métrica porque no tienen con qué. Los tres se lanzan en paralelo y su salida se sintetiza en semáforo.

### Las skills, y la que importa

```
/nuevo-post      → la pieza nace en borrador y validada
/publicar <slug> → la ÚNICA que puede quitar el borrador
/auditoria       → los tres auditores en paralelo + síntesis
/informe-semanal → cifras solo de scripts y APIs
```

**El detalle de diseño más importante de todo el sistema:** que crear y publicar sean **herramientas distintas** y no dos ramas de la misma. La que crea el borrador nunca toca ese campo. La de publicar es la única que puede, y solo con petición explícita, pieza por pieza.

> **Por qué importa tanto.** Así la barrera humana **no depende de que el agente recuerde pararse: está en la topología de las herramientas.** El sistema no puede auto-publicar por acumulación de pasos automáticos, porque el paso irreversible es una herramienta separada con su precondición en el propio nombre.
>
> Generalízalo a cualquier paso irreversible o visible hacia fuera: publicar, borrar, desplegar, enviar, cobrar. **Que no pueda es mejor que que se acuerde.**

---

## 8. Seguridad

### Primero, dónde está el peligro de verdad

Sí hay panel, y se entra con credenciales. Lo que no hay es **un login tuyo**.

Esa es la diferencia que lo cambia todo. En una instalación clásica, el formulario de acceso lo valida tu servidor contra tu base de datos: hay usuarios tuyos, contraseñas tuyas y sesiones tuyas, y eso se puede reventar por fuerza bruta, con credenciales filtradas de otro sitio o con un fallo de autenticación en cualquier plugin. Aquí la identidad la valida GitHub, con su doble factor y sus límites de intentos. **No tienes tabla de usuarios que robar ni contraseña que adivinar.**

Y como la web es HTML servido desde un CDN, sin base de datos y sin código ejecutándose en el servidor, el objetivo se mueve de sitio.

**A ti no te van a atacar la web. Te van a atacar la tubería que la construye.**

| Lo que de verdad está en riesgo | Por qué |
|---|---|
| **El token del CMS** | Es la llave de escritura al repositorio. Con él, alguien commitea y el sitio se reconstruye con su contenido |
| **Tu cuenta de GitHub** | Quien la tenga tiene el sitio, y todos tus demás repositorios |
| **La página del panel** | Es pública, y es donde vive el token mientras editas |
| **Los workflows de CI** | Ejecutan código con acceso a tus secretos |
| **Las dependencias** | Se instalan y ejecutan en el build, dentro de la CI, con esos secretos delante |
| **La cuenta del hosting y el DNS** | Se lleva el dominio sin tocar tu código |
| **Cualquier clave en el frontend** | En un sitio estático todo lo que envías al navegador es público. Todo |

Las cabeceras y la política de contenidos, que es de lo que todo el mundo habla, protegen a **tus visitantes**. Necesarias, pero no son lo que impide que te tomen el sitio.

### El panel merece párrafo aparte

Porque es la única parte del sistema donde conviven tres cosas incómodas: es una página pública que cualquiera puede cargar, es donde vive la llave de escritura mientras editas, y **es la página con la política de contenidos más laxa de todo el sitio**, porque el CMS necesita permisos que el sitio público no debe tener nunca.

De ahí salen tres reglas concretas:

**En el panel no entra ningún tercero.** Su política es más laxa por necesidad, no por comodidad. Cada script ajeno que metas ahí está en la misma página que tu llave.

**Prefiere autenticación delegada a un token pegado a mano.** Un token que pegas en el navegador se queda en el navegador. Con OAuth el permiso se concede y se revoca sin que la llave larga ande por ahí.

**Asume que el CMS es software joven.** Es pre-1.0 y un fallo de autenticación en él es posible. Esa es una de las razones de fijarlo con versión exacta y de que el token esté limitado a un solo repositorio: si algo falla ahí, el daño tiene techo.

Y marca el panel como no indexable, sin confundir "no está enlazado" con "no está accesible".

### Lo que hay que hacer, y no es negociable

**El token, con alcance mínimo y caducidad.** Token de grano fino limitado a **un solo repositorio** y con permiso de escritura de contenido, nada más. Nunca un token clásico, que es una llave maestra de toda tu cuenta. Con fecha de caducidad, y anotada para rotarlo.

**Si van a editar varias personas, no compartas el token.** Autenticación por OAuth con su propio servicio, que es lo que permite revocar a uno sin tocar a los demás. Un token compartido no se puede retirar a una sola persona.

**Doble factor en todo lo que sostiene el sitio:** GitHub, hosting y registrador del dominio. Con los códigos de recuperación guardados donde no sea el mismo sitio.

**Protección de la rama principal.** Sin escritura directa, con CI en verde obligatorio antes de fundir, y sin reescritura de historial. Esto convierte un token robado en un incordio en vez de en una toma del sitio.

**Endurece la CI.** Permisos de solo lectura por defecto en cada workflow, y solo se conceden los que hagan falta donde hagan falta. Las acciones de terceros fijadas por identificador exacto, no por etiqueta móvil. Y **jamás** un workflow que ejecute código de una propuesta externa con tus secretos disponibles: ese es el error clásico que regala el repositorio entero.

**Bloqueo de dependencias y `npm ci`**, no una instalación que resuelva versiones nuevas en cada build. La reproducibilidad es una medida de seguridad.

**Ni una clave en el frontend.** Si algo necesita un secreto, no cabe en un sitio estático: va en una función o en un servicio aparte. Cuando llegue esa tentación, la respuesta correcta es cambiar de arquitectura, no esconder la clave.

### Y para los visitantes, las cabeceras

Dos bloques separados, no uno:

- **Global**: HSTS con precarga, sin adivinar tipos MIME, sin poder enmarcar la página, política de referente restrictiva, y permisos de cámara, micrófono y ubicación desactivados. Más una **política de contenidos por lista blanca**: solo el propio origen, sin objetos incrustados, sin poder ser enmarcada, con la URL base y el destino de formularios fijados al propio sitio, y **solo los terceros que de verdad usas, nombrados por su host exacto**.
- **Para el panel**: su propia política, más laxa porque el CMS la necesita, y marcado como no indexable.

> **El porqué de separarlas.** Una sola política habría obligado a relajar todo el sitio al nivel del panel. Y el coste honesto: la lista blanca **fricciona al montar cada pieza nueva**. Tres ajustes el primer día para que el CMS funcionara. Se paga una vez y protege en silencio para siempre.

**Cada tercero de esa lista es un agujero que tú abres.** La lista corta no es minimalismo, es la medida de seguridad más barata que existe. Y las fuentes, autoalojadas: una fuente remota es un tercero que ve a todos tus visitantes.

### Comprobar, no confiar

**Las cabeceras se verifican contra la URL que sirve de verdad, no contra el archivo de configuración.** Declararlas y que no lleguen es un caso frecuente y silencioso, porque el archivo se ve perfecto.

> **La cicatriz.** Comprobar el despliegue contra la dirección equivocada hace que parezca caído lo que está en pie, y al revés: que parezca protegido lo que no lo está. Asegúrate de a qué URL estás preguntando.

Y lo que corre solo: un PR agrupado de dependencias por semana, porque revisar es un trago y no una gymkana. Una auditoría semanal programada **después** de ese PR, para medir el estado posterior a las actualizaciones y no el anterior, que si sale en rojo abre una incidencia sola. Y `npm audit` de producción dentro de la puerta, que con cinco dependencias es un trámite de segundos.

### Si aun así pasa

Aquí está la buena noticia, y es estructural: **en esta arquitectura la recuperación es trivial y completa.**

Revocas el token. Miras el historial, que tiene autor, fecha y diferencias exactas de cada cambio. Reviertes el commit. Se reconstruye. Y sabes con certeza qué se tocó, porque no hay nada que se pueda cambiar sin dejar un commit.

Compáralo con lo otro: cuando entran en una instalación con base de datos y plugins, la pregunta difícil no es cómo cerrarlo, es **saber qué cambiaron**. Muchas veces no se sabe nunca.

> No presumas de que no te van a entrar. Presume de que si entran, en veinte minutos estás como estabas y con la lista exacta de lo que tocaron.

---

## 9. Reglas para el agente

### No afirmes nada de memoria

Cuántas piezas hay, qué está publicado, qué versión está desplegada. Todo eso cambia. Se consulta antes de decirlo.

Y la extensión que cuesta más aprender: **las direcciones también**. Los sube, baja y es mayor.

> **La cicatriz.** Redactando una pieza, el agente afirmó que en los sitios más grandes la cuota de WordPress **baja**. Es falso: W3Techs la sitúa en el **49,2% del millón de sitios más visitados** frente a un **41,5% del total de la web**. Sube, no baja. El dato que se intuía era además conservador, y una afirmación inventada estuvo a punto de frenar un argumento bueno. **Una dirección inventada contamina igual que un número inventado, y encima suena a autoridad.** Cuando alguien dice "míralo", eso significa ir a la fuente antes de opinar, no razonar con más ganas.

### Nada que se cite existe hasta que está en disco

Si un documento nace en una conversación, se exporta a archivo en el momento, con el nombre con el que se va a citar después.

> **La cicatriz.** Un documento de contexto citado en la planificación **no existía en disco**. Y era la segunda vez esa semana. La memoria de trabajo cita cosas por nombres que el disco no respalda. La defensa es barata: inventariar antes de planificar, y lo que no aparezca pasa a una fila de pendientes con dueño.
>
> Relacionado, si trabajas con agentes que corren fuera de tu máquina: **a una sesión así no se le pasan enlaces, se le pasan archivos.** Un enlace a un recurso que necesita tu sesión de navegador les llega como texto opaco, y muchas veces ni te avisan de que no pueden abrirlo.

### Toda operación deja rastro

Informe en disco y commits descriptivos. Lo que un agente hace tiene que poder auditarse y revertirse.

### Si algo se rompe y lo arreglas, déjalo escrito

> **La cicatriz, y esta es de las buenas.** Un fallo apareció con el reloj encima y se encontró rápido **porque el propio test llevaba una nota al lado avisando de que ese comportamiento era una inconsistencia conocida.** La nota la había dejado yo semanas antes sin darle importancia. Documentar dentro del proyecto es dejarle un recado a tu yo futuro, y a veces llega justo a tiempo.

---

## 10. Sobre el diseño, si lo hay

**El CMS jamás toca estilos.** El aspecto es código, y es tu dominio vía git. Tokens y registros de uso, como una revista: la portada no se parece a las páginas interiores, pero nadie duda de que son la misma revista.

Y una que ahorra semanas: **la accesibilidad no es propiedad de un color, es propiedad de la terna color, tamaño y rol.** El mismo naranja cumple como fondo de un botón grande y no cumple como etiqueta pequeña.

> **La cicatriz.** Un texto blanco sobre crema, contraste prácticamente nulo, por una colisión de clases. Al auditar la página entera salió el modelo mental completo. Y el patrón que lo resuelve sin matar la marca: cuando un color no llega como texto **no se fuerza ni se diluye, se le da un hermano legible, y son dos tokens distintos** para que nadie los confunda por accidente. Forzar cada color de marca a cumplir como texto mata la identidad. La madurez no es eso, es repartir roles.

> **Y una regla de arquitectura que sale de aquí.** Un espejo diverge; una página que lee la fuente de verdad no puede mentir. Si publicas tu guía de estilo, que lea los tokens en vivo en vez de copiar los valores.

**Terceros que rastrean, fachada de dos clics.** Todo lo que planta cookies, miniatura local y carga bajo clic explícito. Resultado: contenido rico sin banner de consentimiento y bastante menos peso por página.

---

## 11. Lo que no se hace

- Cambiar el esquema sin decirlo
- Cambiar URLs ya publicadas sin redirección
- Publicar nada sin firma humana
- Añadir dependencias, analítica o scripts de terceros sin justificar
- Meter lógica de negocio en las plantillas
- Reorganizar carpetas para que quede mejor
- Improvisar un comando cuando el de la casa no llega

---

## 12. Terminado significa esto

- [ ] Alguien que no programa publica una pieza desde el navegador, solo y sin ayuda
- [ ] El contenido se saca del proyecto y sigue siendo legible sin nada más
- [ ] El sitio se reconstruye entero desde cero con un comando
- [ ] `validar` en verde, y la puerta visual **enumera** los tamaños de pantalla en vez de darlos por supuestos
- [ ] Las cabeceras declaradas se comprueban contra la URL viva, no contra el archivo de configuración
- [ ] El token del CMS es de grano fino, limitado a un repositorio, con caducidad y anotado para rotar
- [ ] Doble factor en GitHub, hosting y registrador, con códigos de recuperación guardados aparte
- [ ] La rama principal está protegida y la CI corre con permisos de solo lectura por defecto
- [ ] No hay ni una clave en nada que llegue al navegador
- [ ] En el panel no hay ningún tercero cargado, aunque su política sea más laxa
- [ ] Hay redirecciones para las URLs antiguas
- [ ] Las decisiones están escritas con fecha
- [ ] Nadie tiene que actualizar nada para que el sitio siga en pie el mes que viene

> **La cicatriz del cierre.** Al auditar un proyecto ya terminado, sin la prisa de construir, aparecieron tablas de copia olvidadas en producción con los permisos abiertos. Llevaban semanas ahí. **Se ve mucho mejor lo que dejaste mal cuando ya no estás construyendo nada**, así que reserva un rato al final. Y la lección de fondo, la más incómoda: **la deuda que no duele es la que más dura.** Todo lo que se arreglaba rápido era lo que daba síntomas.

---

## 13. Lo que firmas al entrar

Sin letra pequeña:

- **Una migración de versión mayor del framework al año**, aproximadamente. Medio día.
- **El CMS es pre-1.0.** Funcional, no bonito, y su configuración puede cambiar. Lo compensa que el contenido sea portable.
- **La política de contenidos fricciona al montar cada pieza nueva.** Se paga una vez.
- **El panel bonito no viene incluido. Viene el gobernado.** Un dashboard visual a medida es una capa posterior, no un requisito.
- **Alfabetización mínima.** Tienes que entender qué es un commit y qué es un borrador. Qué es un merge, no: eso queda para los agentes.
- **La seguridad se te mueve de sitio, no desaparece.** Dejas de parchear plugins y empiezas a cuidar tokens, cuentas y permisos de CI. Es bastante menos trabajo y bastante más aburrido, pero es trabajo.

Y los límites conocidos, con su ruta de salida el día que los necesites: comentarios con un servicio externo montado sobre GitHub, buscador estático generado en el build cuando tengas volumen, miembros y cursos delegados en una plataforma de terceros, y base de datos solo si de verdad hace falta, eligiendo entonces lo que esté vivo ese día.

---

## 14. Cuándo NO uses esto

Honestidad primero, porque el mejor método es el que su dueño usará de verdad.

- **Muchos editores no técnicos con permisos finos** por sección o por rol. Eso es exactamente WordPress, úsalo.
- **Aplicaciones**: cuentas, estado por visitante, tiempo real. El estático se queda corto por diseño.
- **Ecommerce real**: impuestos, envíos, inventario. WooCommerce o Shopify, sin vergüenza.
- **Dependencia fuerte del ecosistema de plugins**: reservas, formación, directorios. Reconstruirlo a mano es peor que WordPress con buena higiene.
- **Un cliente que exige el panel clásico** y no acepta aprender nada nuevo.

---

## Fuentes

Con fecha, para que envejezcan con honestidad. Si vas a usar estas cifras, **compruébalas el día que las publiques**: es la regla 1 de este documento aplicada a este documento.

| Dato | Fuente | Fecha |
|---|---|---|
| 11.334 vulnerabilidades en 2025, +42%, 91% en plugins, +113% altamente explotables, mediana de cinco horas hasta la primera explotación | Patchstack, *State of WordPress Security* | informe de 2026 |
| ~45% de sitios WordPress aprobando Core Web Vitals, último entre las grandes plataformas; capacidad de respuesta al 86% | Core Web Vitals Technology Report (CrUX + HTTP Archive) | dato mensual, medido en 2025 y 2026 |
| 45% del código generado por IA con vulnerabilidades OWASP Top 10, medido sin requisitos de seguridad explícitos; sin mejora en dos años | Veracode, *GenAI Code Security Report* | 2025, actualizado en 2026 |
| Más de 170 aplicaciones en producción con la base de datos accesible por un valor por defecto del generador | CVE-2025-48757 | divulgado en 2025 |
| WordPress en el 41,5% de la web y en el 49,2% del millón de sitios más visitados | W3Techs | julio de 2026 |

Dos avisos de honestidad sobre estas cifras. La cuota de WordPress **está bajando** por primera vez en veinte años, unos dos puntos en el último año, y lo que crece en su lugar es sobre todo "ningún gestor de contenidos". Y el informe de Patchstack de 2026 señala expresamente el problema de generar plugins con modelos de lenguaje y publicarlos sin poder auditar lo que escribió el modelo: el riesgo del que habla este documento **también entra por ahí**.

---

*Semilla v0.8. Está pensada para que la modifiques y, sobre todo, para que le añadas las tuyas. Si la usas y le cambias algo importante, abre una incidencia y cuéntalo. La siguiente versión será mejor.*
