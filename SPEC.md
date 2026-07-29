# Seed spec — Una web sin WordPress

**v0.3** · Un contrato de trabajo para que tú y tu agente construyáis un sitio de contenido sin WordPress detrás, y podáis mantenerlo el año que viene.

Cada regla lleva pegada la cicatriz que la puso. No es adorno. Una norma sin su historia es una norma que el siguiente borra porque le estorba, y entonces vuelve a pasar lo mismo.

Todas las cicatrices de este documento salen de construir y operar un sitio real, con sus fechas. La idea es que **tu proyecto solo tenga las suyas, no las mías heredadas.**

---

## Cómo se usa

Copia este documento a la raíz de tu proyecto como `SPEC.md` y pásaselo a tu agente antes de pedirle nada.

> Lee SPEC.md y respétalo en todo lo que hagas.
> Antes de escribir nada, dime qué vas a hacer y qué archivos vas a tocar.
> Si algo de lo que te pido contradice la spec, párate y dímelo en vez de decidir por tu cuenta.

---

## 1. Qué estamos construyendo, y contra qué

Crear una web con IA es hoy trivial. Lo que la IA dejó huérfano es **el día 2**: quién escribe sin romper nada, quién revisa antes de publicar, cómo sale del lock-in, quién lo mantiene.

WordPress resolvió eso hace veinte años, y a cambio pide mantenimiento activo, un ecosistema con miles de vulnerabilidades al año y unas métricas de rendimiento mediocres.

**Esto construye el día 2 sin heredar esos costes.** Editar sin romper, publicación con revisión, SEO y seguridad declarativos, medición desde el principio y una superficie que un agente puede operar. Todo sobre un sitio estático, sin servidor, sin base de datos y sin nada que parchear los domingos.

Encaja con sitios de contenido, documentación, marca personal, blogs y webs de servicios.

---

## 2. La doctrina, en una línea

**La IA decide, el código ejecuta.**

El agente aporta juicio: qué hacer, cuándo, si algo huele mal. Toda acción se ejecuta por una interfaz determinista y verificable, un script, una API, un esquema. Nunca por generación libre en producción.

Un modelo es excelente decidiendo y pésimo garantizando. Si le pides que revise el SEO, improvisará una opinión distinta cada vez. Si le das un comando que lo comprueba, obtienes el mismo veredicto siempre, y el agente aporta lo único que la máquina no tiene, que es interpretación y prioridad.

> **Por qué esto no es paranoia.** Los estudios de 2025 y 2026 sitúan alrededor del 45% el código generado por IA con vulnerabilidades de la lista OWASP. Si eso es así, no puedes dejar que la IA escriba libremente en producción. Pero sí puedes dejar que decida qué hacer y lo ejecute a través de interfaces que verifican.

---

## 3. El contenido

### El contenido son datos versionados

Markdown y YAML dentro de git. Git es la base de datos editorial: historial, autoría, revertir, ramas. Y si mañana cualquier pieza del stack muere, el contenido se lee con un editor de texto.

### El esquema es el contrato, y el build falla si no se cumple

Define los tipos de contenido en un esquema validado, y que la construcción del sitio **falle** cuando algo no encaja. Es la inversión de la lógica clásica: allí el panel acepta cualquier cosa y luego se parchea; aquí publicar contenido inválido es imposible.

El panel de edición es un **espejo** del contrato, nunca su dueño.

### Las URLs se deciden el día 1 y son para siempre

Y en cuanto cambies una, redirección, aunque la vieja haya vivido tres horas. La disciplina importa más que la opción concreta que elijas.

### La medición va en el esquema desde el primer día

Si el campo que conecta cada pieza con su origen no está en el contrato desde el principio, la medición no llega nunca.

> **La cicatriz.** Este campo entró en el esquema el día uno, antes de que existiera un solo informe que lo usara. Fue la única razón de que meses después se pudiera medir algo. Los campos de medición añadidos después solo describen el futuro; el pasado ya se perdió.

### El modelo de contenido se decide por lo que produces de verdad

No "posts y páginas". La pregunta correcta es qué produces: lo contado, lo enumerado, las acciones con progreso, lo que crece sin narrativa. Cada uno es un tipo, con sus campos.

---

## 4. El stack

Requisitos, no marcas:

- **Generador de sitios estáticos.** El HTML se construye antes, no en cada visita.
- **CMS basado en git.** Alguien que no programa entra por el navegador, escribe, publica, y por debajo eso es un commit. Sin esta pieza no tienes una web, tienes un repositorio.
- **Despliegue automático al hacer push**, con vista previa.
- **Cero base de datos.** Si aparece una, algo se ha torcido.
- **Pocas dependencias de producción.** Cada una es mantenimiento que alguien pagará.

> **La cicatriz que decide el CMS.** El CMS estaba elegido en el plan y resultó **incompatible con la versión del framework** que usábamos, por sus dependencias declaradas. Se descartó con la evidencia delante, no con una opinión, y se cambió por otro el mismo día. La regla que salió: **verifica la compatibilidad con TU versión hoy, no la fama de la herramienta.** La fama es de hace dos años.
>
> Y el consuelo estructural: como el contenido es portable, cambiar de CMS cuesta una tarde. **Elegir CMS deja de ser un matrimonio.**

> **La cicatriz del bundle.** Añadimos el CMS y de golpe la comprobación de tipos empezó a morir por falta de memoria. La causa era que su paquete, casi dos megas, vivía en una carpeta que las herramientas de análisis escanean por defecto. **Al añadir cualquier bundle de terceros, mira en ese momento qué herramientas lo van a escanear y excluyelo.**

---

## 5. Las puertas: verificar ES el método

Define comandos que comprueban y devuelven un veredicto, y que el agente los ejecute como parte del trabajo, no como un favor. Enlaces roto, SEO mínimo, esquema, accesibilidad, lo que aplique.

Y sobre todo: **la lista de "terminado" enumera lo que hay que verificar.** Lo que no está en la lista, no existe.

> **La cicatriz, y es la más importante de todas.** El front se construyó y se desplegó verificando solo escritorio. Bastó abrirlo en un móvil para encontrar en minutos lo evidente: sin menú, un sello pisando el título, un botón echando la navegación fuera de pantalla. El agente era perfectamente capaz de auditar eso, y de hecho montó la auditoría automática después en veinte minutos. No lo hizo porque **nadie lo había puesto en la definición de terminado.**
>
> La lección no es "revisa el móvil". Es que **la capacidad del modelo no sustituye a la definición de la puerta.** Un agente verifica lo que su lista enumera. Y ante un fallo básico que encuentra el usuario, la pregunta correcta no es cómo se me pasó, sino **qué le falta a la puerta**, y añadirlo ese mismo día.

> **Corolario.** La primera vez que una puerta nueva falla, casi siempre tiene razón y es calibración, no un contratiempo. Mejor un falso positivo que enseña al script que una revisión a ojo que no caza nada.

---

## 6. Reglas para el agente

### Opera con los comandos de la casa, nunca ad-hoc

Si un comando no cubre algo, se **amplía el comando**. No se improvisa una alternativa esa vez.

### Las cifras solo salen de una fuente, y las direcciones también

Nunca estimar ni redondear de memoria. Sin fuente, hueco explícito.

> **La cicatriz.** Redactando una pieza, el agente afirmó que en los sitios más grandes la cuota de WordPress **bajaba**. Falso: es más alta que la global. El dato bueno que se intuía era además conservador, y una afirmación inventada estuvo a punto de frenarlo. **Una dirección inventada contamina igual que un número inventado, y encima suena a autoridad.** Cuando alguien te dice "míralo", eso significa ir a la fuente antes de opinar, no razonar mejor.

### Nada que se cite existe hasta que está en disco

Si un documento nace en una conversación, se exporta a archivo en el momento, con el nombre con el que se va a citar después.

> **La cicatriz.** Un documento de contexto citado en la planificación **no existía en disco**. Y era la segunda vez que pasaba en una semana. La memoria de trabajo cita cosas por nombres que el disco no respalda. La defensa es barata: inventariar antes de planificar, y lo que no aparezca pasa a una fila de pendientes con dueño.
>
> Relacionado, si trabajas con agentes que corren fuera de tu máquina: **a una sesión así no se le pasan enlaces, se le pasan archivos.** Un enlace a un recurso que necesita tu sesión de navegador les llega como texto opaco, y muchas veces ni te avisan de que no pueden abrirlo. Si un contexto importa, va commiteado.

### Toda operación deja rastro

Informe de lo hecho y commits descriptivos. Lo que un agente hace tiene que ser auditable y reversible.

### El paso irreversible es una herramienta distinta, no una opción

Publicar, borrar, desplegar. Ese paso vive en su propio comando, con su precondición en el nombre, separado del comando que prepara. El que crea un borrador **no puede** publicarlo, ni pidiéndoselo.

> **La cicatriz, o más bien el acierto.** Así la barrera humana **no depende de que el agente se acuerde de pararse: está en la topología de las herramientas.** Es la diferencia entre confiar en la memoria de un modelo y hacer que la equivocación sea imposible.

### Publicar es siempre decisión humana

El sistema produce borradores. La firma es tuya.

---

## 7. Sobre el diseño, si lo hay

**El CMS jamás toca estilos.** El aspecto es código, y es tu dominio.

Y una que ahorra semanas: **la accesibilidad no es propiedad de un color, es propiedad de la terna color, tamaño y rol.** El mismo naranja cumple como fondo de un botón grande y no cumple como etiqueta pequeña.

> **La cicatriz.** Un texto blanco sobre crema, contraste prácticamente nulo, por una colisión de clases. Al auditar la página entera salió el modelo mental completo. Y el patrón que lo resuelve sin matar la marca: cuando un color no llega como texto **no se fuerza ni se diluye, se le da un hermano legible, y son dos tokens distintos** para que nadie los confunda por accidente. Forzar cada color de marca a cumplir como texto mata la identidad. La madurez no es eso, es el reparto de roles.

> **Y una regla de arquitectura que sale de aquí.** Un espejo diverge; una página que lee la fuente de verdad no puede mentir. Si publicas tu guía de estilo, que lea los tokens en vivo en vez de copiar los valores.

---

## 8. Lo que no se hace

- Cambiar el esquema sin decirlo
- Cambiar URLs ya publicadas sin redirección
- Publicar nada sin firma humana
- Añadir dependencias, analítica o scripts de terceros sin justificar
- Reorganizar carpetas para que quede mejor
- Improvisar un comando cuando el de la casa no llega

---

## 9. Terminado significa esto

- [ ] Alguien que no programa publica un post desde el navegador, solo y sin ayuda
- [ ] El contenido se saca del proyecto y sigue siendo legible sin nada más
- [ ] El sitio se reconstruye entero desde cero con un comando
- [ ] Las puertas pasan, y la lista de puertas incluye los tamaños de pantalla, no los da por supuestos
- [ ] Hay redirecciones para las URLs antiguas
- [ ] Las decisiones están escritas con fecha
- [ ] Nadie tiene que actualizar nada para que el sitio siga en pie el mes que viene

---

## 10. Lo que firmas al entrar

Sin letra pequeña:

- **Una migración de versión mayor del framework al año**, aproximadamente. Medio día.
- **Puede que tu CMS sea pre-1.0.** Funcional, no bonito, y la configuración puede cambiar. Lo compensa que el contenido sea portable.
- **La política de seguridad fricciona al montar cada pieza nueva.** Tres ajustes el primer día, y luego protege en silencio para siempre.
- **El panel bonito no viene incluido. Viene el gobernado.** Un dashboard visual a medida es una capa posterior, no un requisito.
- **Alfabetización mínima.** Tienes que entender qué es un commit y qué es un borrador. Qué es un merge, no: eso queda para los agentes.

---

## 11. Cuándo NO uses esto

Honestidad primero, porque el mejor método es el que su dueño usará de verdad.

- **Muchos editores no técnicos con permisos finos** por sección o por rol. Eso es exactamente WordPress, úsalo.
- **Aplicaciones**: cuentas, estado por visitante, tiempo real. El estático se queda corto por diseño.
- **Ecommerce real**: impuestos, envíos, inventario. WooCommerce o Shopify, sin vergüenza.
- **Dependencia fuerte del ecosistema de plugins**: reservas, formación, directorios. Reconstruirlo a mano es peor que WordPress con buena higiene.
- **Un cliente que exige el panel clásico** y no acepta aprender nada nuevo.

---

*Semilla v0.3. Está pensada para que la modifiques y, sobre todo, para que le añadas las tuyas. Si la usas y le cambias algo importante, cuéntamelo y la siguiente versión será mejor.*
