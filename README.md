# Muscaria Legal Intelligence · Demo

Prototipo navegable creado para la **Hackathon 30X, reto Mycelium «Comienza con tu segundo cerebro»**.

**Demo en vivo:** https://muscaria-legal-intelligence.vercel.app/

> Repositorio solo documental: el código fuente del prototipo está en un repositorio privado.
> Todos los datos de la demo son ficticios: la empresa, las personas, las causas y los identificadores
> judiciales (RIT, RUC, Rol) no corresponden a casos reales.

---

## Problema

El área legal de una pyme suele ser una sola persona o un abogado externo. La información de cada asunto está
dispersa en correos, chats, carpetas compartidas, reuniones y planillas:

- Los plazos se controlan a mano.
- Los expedientes se arman tarde e incompletos.
- Los cambios normativos llegan por noticias sueltas.

Al mismo tiempo, esa información es especialmente sensible: hay datos personales de trabajadores, comunicaciones
con abogados y estrategia de defensa.

## Solución

**Muscaria** es el agente jurídico de la colonia de agentes de Mycelium y funciona como el «segundo cerebro» del
área legal. Hace tres cosas:

1. Vincula cada asunto con los correos, reuniones y documentos donde aparece.
2. Arma el expediente y avisa qué falta.
3. Vigila plazos, contratos y normativa, y explica por qué cada alerta importa a la empresa.

**Amanita**, el agente de seguridad y gobierno, funciona como una capa transversal. Decide quién ve cada asunto,
enmascara datos personales y registra cada acceso.

## Usuario objetivo

- **Usuaria principal:** la encargada jurídica de una pyme. En la demo, Valentina Rojas (ficticia) en Andina
  Alimentos, una empresa de alimentos de 28 personas.
- **Usuarios secundarios:** gerencia, RR.HH., finanzas y abogados externos. Cada uno tiene permisos distintos,
  que la demo permite simular con el selector «Ver como».

## Onboarding jurídico

Ruta: `/colonia/muscaria/onboarding`. Es una entrevista conversacional y adaptativa guiada por Muscaria, con siete
etapas:

1. **Empresa:** nombre, industria y país, con un escenario precargado y editable.
2. **Entrevista:** cargo, responsabilidades, áreas del derecho y cómo se trabaja hoy. Las preguntas cambian según
   las respuestas.
3. **Fuentes:** mapa de fuentes simuladas (correo, Drive, calendario, WhatsApp, Poder Judicial, RR.HH.), en tres
   categorías: trabajo en curso, bases de conocimiento y propuestas.
4. **Criterios:** frecuencia de revisión, anticipación de los avisos y responsables.
5. **Seguridad con Amanita:** controles fundamentales que no se pueden desactivar y controles opcionales.
6. **Límites de Muscaria:** no envía nada sin aprobación, no presenta escritos y no reemplaza la opinión de un
   abogado.
7. **Primer diagnóstico:** hallazgos priorizados según las respuestas y filtrados por los permisos del rol.

El progreso se guarda en el navegador, se puede retomar y la demo se puede reiniciar.

## Tres casos de uso

### 1. Legal Case Intelligence
Ruta: `/colonia/muscaria/causas`.
- **Lista de asuntos:** filtros por estado (en recopilación, judicializada, terminada, archivada…).
- **Ficha procesal adaptable al tipo de asunto:**
  - Caratulado, calidad de parte, contraparte, identificadores judiciales, tribunal u organismo, materia y
    procedimiento.
  - Instancia y etapa, solo en las causas judiciales.
  - Último trámite.
- **Línea de tiempo:** hitos y avisos generados por Muscaria a partir de ellos.
- **Piezas vinculadas:** correos, reuniones y documentos.
- **Vínculos sugeridos:** se proponen por hechos (período, ruta, lote), nunca por personas, y Legal los confirma o
  descarta, con registro de la decisión.
- **Acciones sugeridas:** cada una abre su borrador.

### 2. Smart Legal Dossier
Ruta: `/colonia/muscaria/expedientes`.
- **Expediente por asunto:** completitud, piezas faltantes o sin firma, y borradores de solicitudes documentales.
- **Desvinculaciones:**
  - Checklist que cambia según la causal (arts. 159, 160 y 161 del Código del Trabajo).
  - Ciclo de estados de una desvinculación.
  - Cartera con cifras agregadas, sin listas de personas.
  - Vínculo entre la desvinculación D-2026-007 y la causa laboral que originó.

### 3. Legal Risk Radar
Ruta: `/colonia/muscaria/monitoreo`.
- **Alertas en tres grupos:** plazos, contratos y normativa.
- **Cada alerta muestra:** «por qué te afecta», nivel de riesgo y fuente normativa. Si es un ejemplo inventado,
  lleva la marca «Ejemplo ficticio».
- **Filtro por asunto** y navegación cruzada con la causa y su expediente.

Además, **Pregúntale** (`/preguntale`) responde consultas con los datos del prototipo. Cita las piezas de origen,
muestra el aviso «No es asesoría legal» y respeta los permisos del rol.

## Amanita y confidencialidad

Las reglas de acceso están centralizadas y se aplican a todas las vistas: Inicio, actividad, radar, listas,
diagnóstico y Pregúntale.

| Rol simulado | Qué ve |
|---|---|
| Legal | Todo, incluido el registro de auditoría |
| Gerencia | Asuntos en lectura, incluidas las comunicaciones con abogados |
| RR.HH. | Puede **subir** documentos a la causa laboral, pero no ver su estado ni sus piezas |
| Finanzas | Solo los asuntos de su área (p. ej., el cobro de facturas) |
| Equipo | Solo información interna; los asuntos confidenciales aparecen como «1 actividad confidencial» |

Otros controles:
- **Niveles de confidencialidad** (confidencial, restringido, interno), con enmascaramiento de RUT y
  remuneraciones.
- **Secreto profesional:** las comunicaciones abogado-cliente nunca aparecen en vistas generales ni en otros
  agentes.
- **Retención legal:** las piezas de los asuntos activos no se borran aunque se desconecte la fuente.
- **Envíos externos** solo a destinatarios autorizados (p. ej., el estudio jurídico externo).
- **Ficha de tratamiento de datos personales:** base de licitud, finalidad y conservación.
- **Registro de accesos**, con los intentos bloqueados.

## Arquitectura y tecnologías

```
Navegador ──► TanStack Start (SSR, React 19, rutas por archivo)
               ├─ Rutas: Inicio · Muscaria (onboarding, asuntos, expedientes, radar) · Pregúntale · Seguridad
               ├─ Componentes compartidos (UI Mycelium, tablas, fichas, alertas, borradores)
               ├─ Lógica pura y testeada:
               │    indicadores y conteos · fechas · reglas de acceso de Amanita
               │    diagnóstico del onboarding · respuestas de Pregúntale · vínculos sugeridos
               └─ Datos de demostración (archivos TypeScript locales, sin backend)
Build: Nitro → Vercel (Node.js 22)
```

- **Stack:** TanStack Start y TanStack Router · React 19 · Vite · Tailwind CSS v4 · shadcn/ui · Vitest y Testing
  Library · Bun · Vercel.
- **Sin backend ni servicios externos:** datos ficticios locales, sin autenticación real ni llamadas a modelos de
  IA. El onboarding y el rol simulado se guardan en el `localStorage` del navegador.
- **El contenido jurídico es dato, no interfaz:** asuntos, alertas, checklists y textos viven en archivos de datos.
  Los componentes no contienen texto legal fijo.
- **Una sola fuente para los indicadores:** Inicio, portada, menú y radar muestran siempre los mismos números.
- **Fechas:** en formato ISO internamente y en formato chileno en pantalla. La fecha del escenario está fijada en
  el 28-11-2026.
- **Identidad visual:** respeta el Brand Kit de Mycelium (colores, tipografías e ilustraciones de los agentes).

## Resultados de QA

| Verificación | Resultado |
|---|---|
| ESLint | 0 errores |
| TypeScript (`tsc --noEmit`) | Sin errores |
| Tests automatizados (Vitest) | 125 tests aprobados |
| Build de producción | Correcto |
| Rutas y redirecciones (HTTP) | Correctas: 200, 307 para los códigos antiguos y 404 para los asuntos inexistentes |
| Navegador (Chrome headless) | Recorridos de Legal, RR.HH. y un rol sin acceso: Inicio, diagnóstico, URLs directas, radar, Pregúntale y Seguridad, sin fugas de información confidencial |
| Despliegue | Vercel, verificado en producción |

Los tests cubren tres áreas:
- **Coherencia jurídica:** terminología, procedimientos, fechas y tribunales.
- **Reglas de acceso:** Inicio, diagnóstico y Pregúntale filtrados por rol, y secreto profesional.
- **Comportamiento:** indicadores, filtros, desvinculaciones, vínculos sugeridos y el cálculo de días hábiles.

El contenido jurídico se revisó con una **auditoría de Legal & Compliance**. Sus correcciones se aplicaron, y cada
afirmación normativa queda marcada como «Pendiente de validación» hasta contrastarla con el texto oficial (BCN).

## Limitaciones del prototipo

- Datos 100 % ficticios, sin backend, sin autenticación real y sin conexión con correo, Drive, el Poder Judicial
  ni otras fuentes.
- **Respuestas simuladas:** Muscaria y Pregúntale no usan un modelo de IA real.
- **Validación jurídica pendiente:** las afirmaciones normativas no están confirmadas. Nada en la demo es asesoría
  legal.
- **Plazos:** el cálculo de días hábiles es **solo demostrativo** y cubre un único escenario. No es una calculadora
  de plazos.
- **Roles y seguridad simulados:** los roles se eligen con un selector y los controles de seguridad son una
  demostración, no controles de producción.
- **Módulos fuera del alcance:** los módulos de Mycelium ajenos al área legal (Reuniones, Objetivos, Cerebro,
  Documentos, Conexiones) aparecen como «Pronto».
- **Hoja de ruta:** calendario de audiencias, historial de resoluciones, medios de prueba, recursos y sus plazos,
  exportación de expedientes y bitácora de secreto profesional.

## Cómo recorrer la demo

1. **Inicio:** resumen del día.
2. **Colonia → Muscaria:** portada del agente jurídico y acceso al onboarding.
3. **Asuntos → `C-2026-014`:** causa laboral con ficha procesal, línea de tiempo, vínculos sugeridos y cálculo
   demostrativo.
4. **Expedientes → Desvinculaciones → `D-2026-007`:** checklist por causal y vínculo con la causa.
5. **Radar:** alertas con fuente.
6. **Pregúntale:** prueba «Resume la causa C-2026-009».
7. **Menú de usuario → «Ver como» → RR.HH.:** vuelve a Inicio y a la causa laboral para ver la capa de Amanita.

## Créditos

- **Equipo:**
  - [@katolanding](https://github.com/katolanding): producto, diseño y desarrollo.
  - Legal & Compliance Lead del equipo: auditoría jurídica y validación del contenido.
- **Mycelium:** sponsor del reto, con el concepto de colonia de agentes y el Brand Kit (agentes Muscaria y Amanita).
  Las marcas y recursos de Mycelium pertenecen a sus titulares y no se incluyen en este repositorio.
- **Herramientas:** prototipo iniciado con [Lovable](https://lovable.dev) y desarrollado con asistencia de
  Claude Code.
- **Fuentes tipográficas:** Inter, Inter Tight y JetBrains Mono (licencia SIL Open Font License).

---

*Hackathon 30X · Reto Mycelium · 2026*
