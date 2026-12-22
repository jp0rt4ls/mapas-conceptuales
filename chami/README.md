# Chami — mapa conceptual

**Qué es:** una sala de chat y una terminal de mercado para una mesa chica de trading de criptomonedas, con un asistente de IA ("Chami") que participa en el chat. Es un proyecto propio de uso interno. El código es privado y está en desarrollo.

**Qué problema resuelve:** la mesa seguía el mercado en varias pantallas y conversaba por WhatsApp. Chami junta en un solo lugar:

- la conversación;
- los datos de mercado en vivo;
- las noticias;
- un asistente que contesta preguntas con esos datos.

Todo cuidando el costo de la IA.

## Mapa general

```mermaid
flowchart TB
  M[Integrantes de la mesa]

  subgraph Fuentes["Fuentes externas, solo lectura"]
    MK[API pública de mercado]
    RSS[Titulares RSS de medios cripto]
    CAL[Calendario económico público]
  end

  subgraph Terminal["Terminal de mercado"]
    GR[Gráfico con indicadores]
    DM[Interés abierto, funding,<br/>liquidaciones y libro]
    TK[Ticket de riesgo]
    FL[Noticias flash traducidas]
  end

  subgraph Sala["Sala de chat"]
    CH[Mensajes que no se borran<br/>adjuntos, fijados, sonidos]
    RAD[Radar: avisos de subas<br/>y caídas bruscas]
  end

  subgraph IA["Asistente Chami"]
    PR[Responde @chami en la sala]
    MEM[Memoria corta de la sala<br/>y de cada persona]
  end

  DB[(Base Postgres)]

  M --> CH
  M --> Terminal
  MK --> Terminal
  MK --> RAD
  RSS --> FL
  RAD --> CH
  CH --> PR
  RSS --> PR
  CAL --> PR
  PR --> MEM
  Sala --> DB
  MEM --> DB
```

## Cómo responde el asistente

```mermaid
flowchart TD
  A[Mensaje en la sala] --> B{¿Es charla corta?<br/>gracias, ok, emoji}
  B -- Sí --> C[Responde 👍 sin llamar a la IA]
  B -- No --> D{¿Menciona @chami<br/>o hay algo para corregir?}
  D -- No --> E[No hace nada]
  D -- Sí --> F{¿Quedan cupos del día y del mes?}
  F -- No --> G[Avisa que llegó al tope]
  F -- Sí --> H[Arma el contexto]
  H --> H1[Lectura técnica del par]
  H --> H2[Titulares recientes]
  H --> H3[Calendario económico]
  H --> H4[Notas de memoria]
  H1 & H2 & H3 & H4 --> I[Pregunta a Claude]
  I --> J[Respuesta en la sala]
  J --> K[Cada ~20 mensajes actualiza la memoria]
```

## Decisiones de diseño

- **Costo de la IA bajo control:**
  - topes de preguntas por persona por día y de respuestas por mes;
  - la charla corta no pasa por la IA;
  - la iniciativa propia tiene un máximo por hora y por día.
- **Contenido externo como dato, nunca como instrucción:** los titulares y noticias se le pasan a la IA marcados como datos. Las fuentes son una lista cerrada, con tiempo máximo de espera, tamaño máximo y caché.
- **Privacidad:** cualquiera puede pedir "@chami olvidame" y se borran sus notas de memoria.
- **No da órdenes de compra o venta:** el asistente explica los datos y describe escenarios (entrada, stop y objetivo), y cada uno decide.
- **Actualización sin recargar:** las pantallas abiertas se actualizan solas cuando se publica una versión nueva.

## Tecnología

- **Front:** HTML, CSS y JavaScript, con gráficos de Lightweight Charts.
- **Servidor:** funciones de Vercel en Node.
- **Base:** Postgres.
- **IA:** Claude (Anthropic), con un modelo liviano por defecto y uno más fino opcional.

## Estado y próximos pasos

- **Funcionando en uso interno:** sala, terminal, asistente con memoria, noticias, calendario económico y radar.
- **En desarrollo:** voy sumando funciones a medida que la mesa las pide.
- **Código privado:** porque guarda las conversaciones reales de la mesa.
