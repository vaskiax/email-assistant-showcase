# Asistente de correo

[English](README.md) | Español

**Cuatro agentes que convierten el correo en borradores listos para revisar.**

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/email-es-dark.svg"><img src="assets/email-es-light.svg" width="100%" alt="Cuatro agentes que convierten el correo en borradores listos para revisar"></picture>

> El código es privado. Esta página explica el proyecto sin datos de clientes ni detalles de infraestructura.

El asistente lee el correo entrante de Gmail, Outlook, iCloud o GoDaddy, decide qué merece respuesta, busca el contexto del negocio y escribe una contestación. La persona puede revisar cada borrador o permitir el envío automático, que solo ocurre por encima del nivel de confianza que elija.

## Cómo funciona

```mermaid
flowchart LR
    M["Buzones"] --> GW["Gateway en Go"]
    GW -->|encola| J["Trabajo en segundo plano"]
    subgraph Agentes
      G["Filtrar"] --> R["Investigar"] --> W["Escribir"] --> F["Formato"]
    end
    J --> G
    R <--> KB[("Base de conocimiento")]
    F --> D["Borrador"]
    D --> H{"Aprobar, rehacer o rechazar"}
```

## Qué lo hace interesante

- **Una tarea por agente.** Filtrar, investigar, escribir y dar formato se despliegan por separado, así que cada parte se evalúa y se cambia sola.
- **La interfaz nunca espera.** El proceso tarda entre 10 y 30 segundos; la petición vuelve al instante y el trabajo sigue en segundo plano.
- **Dos muros entre usuarios.** Toda lectura y escritura pasa por una capa de datos ligada al usuario verificado, y las reglas de la base de datos vuelven a exigir el mismo límite.
- **Respuestas con contexto del negocio.** El agente de investigación busca por significado en la base de conocimiento antes de que se escriba nada.
- **Controles en el pipeline.** Los workflows cubren búsqueda de secretos, auditoría de dependencias y contenedores, compilación y una evaluación contra un conjunto de correos de referencia.

## Stack

Go, Python, Gemini en Vertex AI, Vertex AI Vector Search, Firestore, Firebase Auth, Cloud Run y Cloud Run Jobs, Terraform, GitHub Actions.

[Más proyectos de Andrey Gonzalez](https://github.com/vaskiax)
