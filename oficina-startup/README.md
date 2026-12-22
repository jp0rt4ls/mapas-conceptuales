# Oficina online para una startup — mapa conceptual

**Qué es:** una oficina online privada para los dos socios de una startup en formación. Reúne en un solo lugar:

- las ideas de negocio, con puntaje;
- los proyectos que salen de esas ideas y sus tareas;
- un chat, un buscador y un puente para trabajar con sus propias herramientas de IA.

El código es privado y está en desarrollo.

**Qué problema resuelve:** las ideas quedaban dispersas en notas y chats, sin forma de compararlas ni de seguir qué pasó con cada una. La oficina ordena el camino **idea → evaluación → proyecto → tareas**, con un historial de actividad.

## Mapa general

```mermaid
flowchart LR
  S[Socios] --> I[Ideas]
  I -->|cada socio puntúa| P[Puntaje combinado]
  I -->|aprobada| PR[Proyecto]
  PR --> T[Tareas con responsable<br/>y checklist]
  I --> N1[Comentarios y notas]
  PR --> N2[Notas del proyecto]
  S --> CH[Chat de socios]
  S --> B[Buscador<br/>ideas, proyectos, tareas y notas]
  S --> IA[Puente copiar/pegar<br/>con sus propias IAs]
  IA --> N1
  IA --> N2
  I & PR & T --> A[Actividad<br/>historial de cambios]
  S --> AJ[Ajustes<br/>apariencia, fondo, usuarios]
```

## Cómo se evalúa una idea

```mermaid
flowchart TD
  A[Nueva idea] --> B[Cada socio puntúa del 1 al 5:<br/>ganancia, esfuerzo, riesgo y ganas]
  B --> C[Puntaje del socio =<br/>promedio de ganancia, 6 − esfuerzo,<br/>6 − riesgo y ganas]
  C --> D{¿Puntuaron los dos?}
  D -- Sí --> E[Puntaje combinado = promedio]
  D -- No --> F[Se muestra el que hay<br/>con aviso de que falta el otro]
  E & F --> G{Estado de la idea}
  G -->|Aprobada| H[Se convierte en proyecto<br/>una idea = un proyecto como máximo]
  G -->|Descartada| I[Queda en el historial]
```

## Decisiones de diseño

- **Acceso sin mails ni registro público:**
  - cada socio entra con un código de un solo uso que va en un PDF generado en la compu del administrador;
  - el código vence a los 7 días y se bloquea tras 5 intentos;
  - un reseteo anula el código y cierra las sesiones abiertas.
- **Sin IA adentro:** el "puente" arma el contexto para pegarlo en la IA que cada uno ya usa, y la respuesta se guarda como nota. Así no hay costos de IA ni datos del negocio enviados a terceros desde la app.
- **Nada se borra a la ligera:** las ideas y los proyectos no se borran, se descartan o se terminan. Solo se borran tareas y comentarios propios, con confirmación.
- **Chat simple y seguro:**
  - consulta cada pocos segundos solo con la pestaña a la vista;
  - el texto se valida y se muestra siempre como texto plano;
  - tiene límite de mensajes por minuto.
- **Diseño desde un solo archivo de tokens:** dos estilos, uno claro y uno oscuro con agua animada. Un test avisa si quedó algún color escrito a mano.

## Tecnología

- **App:** Next.js con TypeScript y Tailwind.
- **Sesiones:** Better Auth.
- **Base:** Drizzle ORM sobre Postgres (Neon), con ramas separadas para desarrollo y pruebas.
- **PDF de acceso:** PDFKit.
- **Pruebas:**
  - unitarias y de integración con Vitest;
  - de punta a punta con Playwright, en compu y en celular.

## Estado y próximos pasos

- **Funcionando:** ideas con puntaje, proyectos, tareas, chat, buscador, actividad, apariencia y acceso por código.
- **Pendiente:** aplicar la marca definitiva de la startup, que los socios todavía están eligiendo.
- **Más adelante en el chat:** editar y borrar mensajes, y mandar archivos. Las tablas ya están pensadas para sumar canales sin migrar los mensajes.
- **Código privado:** porque es la herramienta de trabajo interna de la startup.
