# alertcitizen

## Nombre

**alertcitizen**

Repositorio: https://github.com/InnethicAI/alertcitizen/tree/main

---

# Descripción

**alertcitizen** es una plataforma de respuesta ciudadana ante catástrofes e incidencias en una ciudad.

La plataforma estará compuesta inicialmente por:

- Aplicación móvil
- Aplicación web
- Backend

El objetivo es conectar ciudadanos, familiares, rescatistas y entidades de respuesta mediante información sobre:

- Personas desaparecidas o en peligro
- Personas que están bien
- Incidencias y zonas afectadas
- Necesidades de ayuda
- Recursos y puntos seguros
- Información geográfica de una emergencia

Las preguntas principales que busca resolver el sistema son:

> ¿Dónde está mi familiar?

> ¿Qué está pasando en determinado lugar?

> ¿Dónde se necesita ayuda?

---

# Stack definido

## Lenguajes y frameworks

- React Native
- Preact
- NestJS

## Backend y arquitectura

- Microservicios
- Middleware
- RBAC
- JWT
- Typia

## Persistencia

- PostgreSQL
- Prisma

## Cache

- Redis
- Cache multinivel L1/L2

## Frontend

- Tailwind CSS
- Tokens personalizados mediante CSS

## Infraestructura inicial

- Supabase

La implementación con Supabase debe mantenerse **desacoplada**, permitiendo posteriormente migrar o complementar la infraestructura con **AWS**.

La arquitectura debe prepararse desde el inicio para trabajar posteriormente con:

- Fotografías
- Videos
- Embeddings
- Inteligencia Artificial

---

# Arquitectura general

```text
                           ┌─────────────────────────┐
                           │       alertcitizen      │
                           └────────────┬────────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    │                   │                   │
                    ▼                   ▼                   ▼
             ┌─────────────┐     ┌─────────────┐    ┌─────────────┐
             │ React Native│     │   Preact    │    │   Clientes  │
             │    Mobile   │     │     Web     │    │   externos  │
             └──────┬──────┘     └──────┬──────┘    └──────┬──────┘
                    │                   │                   │
                    └───────────────────┼───────────────────┘
                                        ▼
                              ┌───────────────────┐
                              │    API Gateway    │
                              │     / BFF         │
                              └─────────┬─────────┘
                                        │
              ┌─────────────────────────┼─────────────────────────┐
              │                         │                         │
              ▼                         ▼                         ▼
      ┌───────────────┐         ┌───────────────┐        ┌───────────────┐
      │ Auth / Users  │         │  Incidencias  │        │   Personas    │
      │   Service     │         │    Service    │        │    Service    │
      └───────┬───────┘         └───────┬───────┘        └───────┬───────┘
              │                         │                         │
              └─────────────────────────┼─────────────────────────┘
                                        │
              ┌─────────────────────────┼─────────────────────────┐
              │                         │                         │
              ▼                         ▼                         ▼
      ┌───────────────┐         ┌───────────────┐        ┌───────────────┐
      │    Reports    │         │    Alerts     │        │    Rescue     │
      │    Service    │         │    Service    │        │    Service    │
      └───────┬───────┘         └───────┬───────┘        └───────┬───────┘
              │                         │                         │
              └─────────────────────────┼─────────────────────────┘
                                        │
                              ┌─────────┴─────────┐
                              │                   │
                              ▼                   ▼
                       ┌─────────────┐     ┌─────────────┐
                       │    Redis    │     │ PostgreSQL  │
                       │    L1/L2    │     │   Prisma    │
                       └─────────────┘     └──────┬──────┘
                                                   │
                                                   ▼
                                           ┌───────────────┐
                                           │    Supabase   │
                                           │ Inicialmente  │
                                           └───────────────┘
```

---

# Arquitectura de microservicios

La plataforma se dividirá por dominios de negocio.

La intención no es crear microservicios únicamente por separar código, sino separar responsabilidades que puedan evolucionar independientemente.

## Auth / Identity Service

Responsable de:

- Registro
- Login
- JWT
- Refresh tokens
- Gestión de sesiones
- Identidad de usuarios
- Roles
- Permisos
- RBAC
- Relaciones familiares
- Identidad y verificación

---

## People Service

Responsable de la información relacionada con personas.

Incluye:

- Perfil de usuario
- Personas vinculadas
- Familiares
- Contactos de emergencia
- Estado "Estoy bien"
- Personas desaparecidas
- Personas en riesgo
- Historial de estados
- Información de identificación

---

## Incidents Service

Responsable de las incidencias.

Ejemplos:

- Incendios
- Terremotos
- Huracanes
- Inundaciones
- Deslizamientos
- Cultivos en llamas
- Derrumbes
- Accidentes
- Otras emergencias

Una incidencia puede contener:

- Ubicación
- Tipo
- Nivel de gravedad
- Estado
- Fotografías
- Videos
- Reportes asociados
- Fecha y hora
- Última actualización
- Nivel de confianza
- Historial de cambios

---

## Reports Service

Responsable de los reportes ciudadanos.

Tipos de reporte:

- Persona desaparecida
- Persona en peligro
- Persona atrapada
- Estoy bien
- Incendio
- Zona afectada
- Vía bloqueada
- Puente afectado
- Necesidad de ayuda
- Recurso disponible
- Información adicional

Este servicio debe manejar:

- Reportes duplicados
- Coincidencia de reportes
- Nivel de confianza
- Evidencias
- Fuente del reporte
- Historial
- Moderación
- Verificación

---

## Alerts Service

Responsable de alertas y notificaciones.

Puede notificar a:

- Familiares
- Personas cercanas
- Ciudadanos de una zona
- Rescatistas
- Moderadores
- Autoridades

Tipos:

- Persona posiblemente en riesgo
- Persona encontrada
- Incidencia cercana
- Zona peligrosa
- Solicitud de ayuda
- Cambio de estado
- Nueva información relevante

---

## Rescue Service

Responsable de la operación de rescate.

Incluye:

- Equipos de rescate
- Rescatistas
- Incidencias asignadas
- Solicitudes de rescate
- Prioridades
- Estados de operación
- Necesidades de equipos
- Recursos
- Seguimiento de operaciones

Estados posibles:

```text
PENDIENTE
    ↓
ASIGNADO
    ↓
EN CAMINO
    ↓
EN OPERACIÓN
    ↓
RESUELTO
```

---

# Arquitectura de datos

La base de datos principal será:

**PostgreSQL**

El acceso se realizará mediante:

**Prisma**

Supabase será inicialmente el proveedor de PostgreSQL, pero el dominio de negocio no debe depender directamente de Supabase.

```text
Application
     │
     ▼
Repository / Data Access Layer
     │
     ▼
Prisma
     │
     ▼
PostgreSQL
     │
     ▼
Supabase
```

Posteriormente:

```text
Application
     │
     ▼
Repository / Data Access Layer
     │
     ▼
Prisma
     │
     ▼
PostgreSQL
     │
     ▼
AWS
```

La aplicación no debe depender de APIs específicas de Supabase para las operaciones de dominio.

Prisma soporta PostgreSQL y también proveedores como Supabase, por lo que esta separación permite mantener el acceso a datos desacoplado del proveedor de infraestructura. citeturn0search0turn0search3

---

# Cache

Se utilizará:

**Redis con arquitectura de cache multinivel L1/L2.**

## L1

Cache local en memoria del servicio.

```text
Request
   │
   ▼
L1 Memory Cache
   │
   ├── HIT ──► Response
   │
   └── MISS
          │
          ▼
         L2
```

## L2

Redis compartido.

```text
L1
 │
 └── MISS
       │
       ▼
     Redis
       │
       ├── HIT ──► Response
       │
       └── MISS
              │
              ▼
           PostgreSQL
```

Esto permitirá reducir lecturas frecuentes sobre PostgreSQL y mantener información de alta consulta disponible rápidamente.

Redis podrá utilizarse posteriormente también para:

- Eventos
- Pub/Sub
- Rate limiting
- Sesiones
- Locks distribuidos
- Colas o procesamiento asíncrono según necesidad

---

# Seguridad

## JWT

La autenticación utilizará JWT.

El token deberá transportar únicamente la información necesaria para identificar y autorizar al usuario.

La autorización se realizará mediante:

**RBAC — Role Based Access Control**

Ejemplos de roles:

```text
CITIZEN
FAMILY
VOLUNTEER
RESCUER
MODERATOR
COORDINATOR
ADMIN
```

Los permisos estarán separados de los roles cuando sea necesario.

Ejemplo:

```text
ROLE: RESCUER

PERMISSIONS:
- incident.read
- incident.update
- rescue.read
- rescue.update
- person.read.restricted
- report.verify
```

---

# Middleware

NestJS permite implementar middleware para intervenir en el ciclo request/response antes de llegar al handler. citeturn0search6

Se utilizará middleware para responsabilidades transversales como:

- Request ID
- Logging
- Auditoría
- Identificación de cliente
- Rate limiting
- Contexto de request
- Seguridad
- Observabilidad

La autorización específica deberá mantenerse principalmente en Guards/Policies, evitando utilizar middleware como sustituto de RBAC.

---

# Typia

**Typia** será utilizada para validación y generación de tipos/runtime validation.

La intención es mantener una validación estricta de:

- Requests
- DTOs
- Responses
- Eventos
- Datos provenientes de clientes
- Datos sincronizados desde dispositivos offline

Los datos provenientes de dispositivos móviles deben considerarse no confiables hasta pasar por validación.

---

# Aplicación móvil

La aplicación móvil será desarrollada con:

**React Native**

Su objetivo principal será permitir que los ciudadanos puedan actuar durante una emergencia.

Funciones principales:

- Reportar incidencia
- Reportar persona desaparecida
- Reportar persona en peligro
- Marcar "Estoy bien"
- Solicitar ayuda
- Subir fotografías
- Subir videos
- Consultar mapa
- Recibir alertas
- Consultar familiares
- Consultar incidencias
- Funcionar offline

---

# Aplicación web

La aplicación web será desarrollada con:

**Preact**

Tendrá diferentes experiencias dependiendo del tipo de usuario.

## Ciudadano

- Mapa
- Incidencias
- Reportes
- Personas
- Alertas
- Ayuda

## Familiar

- Buscar personas
- Personas vinculadas
- Estado de familiares
- Alertas

## Rescatista

- Emergencias
- Mapa operativo
- Personas en riesgo
- Incidencias
- Prioridades
- Operaciones

## Coordinador

- Gestión de emergencias
- Equipos
- Recursos
- Incidencias
- Estadísticas
- Verificación

---

# Offline First

Una característica fundamental será:

**El sistema debe funcionar sin conexión.**

Una persona puede encontrarse en una zona afectada sin Internet.

Por eso la aplicación móvil debe poder:

```text
Usuario
   │
   ▼
Crear reporte
   │
   ▼
Guardar localmente
   │
   ├── Sin conexión
   │       │
   │       ▼
   │   Cola local
   │
   └── Con conexión
           │
           ▼
       Sincronización
           │
           ▼
         Backend
```

Cuando vuelva la conexión:

- Se sincronizan los reportes
- Se suben fotografías
- Se suben videos
- Se procesan eventos pendientes
- Se actualizan estados

Cada operación offline debe tener un identificador único para evitar duplicados durante la sincronización.

---

# Sistema de reportes

Los reportes tendrán un ciclo de vida.

```text
PENDIENTE
    ↓
EN INVESTIGACIÓN
    ↓
VERIFICADO
    ↓
RESUELTO
```

También podrán ser:

```text
RECHAZADO
DUPLICADO
FALSO
```

---

# Sistema de confianza

El sistema debe considerar la confiabilidad de los reportes.

Factores:

- Cantidad de personas que reportan
- Relación con la persona afectada
- Evidencia fotográfica
- Evidencia de video
- Ubicación
- Hora
- Reportes anteriores
- Confirmación por familiares
- Confirmación por rescatistas
- Historial del reportante

La cantidad de reportes por sí sola no debería determinar automáticamente que una información sea verdadera.

Ejemplo:

```text
                 REPORTE
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
     Fuente      Evidencia    Ubicación
        │           │           │
        └───────────┼───────────┘
                    ▼
            Nivel de confianza
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
       Bajo       Medio        Alto
```

---

# Reputación de reportantes

Cada persona podrá tener un nivel de confiabilidad.

Ejemplo:

```text
Reportante
    │
    ├── Reportes correctos
    ├── Reportes verificados
    ├── Reportes falsos
    ├── Reportes rechazados
    └── Reportes duplicados
             │
             ▼
       Credibilidad
```

Si una persona realiza repetidamente reportes falsos, su credibilidad disminuirá.

Esto no significa que sus reportes futuros sean ignorados automáticamente.

La reputación será un factor más dentro del sistema de evaluación.

---

# Personas desaparecidas

Una persona puede ser reportada por:

- Familiar
- Vecino
- Amigo
- Ciudadano
- Rescatista

El sistema deberá distinguir la fuente.

Ejemplo:

```text
PERSONA: Carlos Pérez

Reportado por:

👨‍👩‍👧 Familiar       → Alta relevancia
🏠 Vecino            → Relevancia contextual
👤 Ciudadano         → Reporte ciudadano
👨‍🚒 Rescatista       → Verificación operativa
```

La coincidencia de múltiples reportes puede aumentar la prioridad y confianza.

La persona no debe ser marcada automáticamente como víctima solamente por superar un número de reportes.

---

# Sistema "Estoy bien"

Una persona registrada podrá marcar:

```text
🟢 ESTOY BIEN
```

El sistema podrá notificar a:

- Familiares
- Contactos de emergencia
- Personas vinculadas

También deberá registrar:

- Hora
- Ubicación aproximada
- Estado
- Última actualización

---

# Personas en peligro

Un ciudadano podrá reportar:

```text
🔴 PERSONA EN PELIGRO
```

Podrá indicar:

- Persona
- Ubicación
- Cantidad de personas
- Tipo de peligro
- Piso
- Apartamento
- Fotografía
- Video
- Descripción
- Nivel de urgencia

---

# Edificios y pisos

La plataforma podrá representar estructuras físicas.

```text
🏢 EDIFICIO
│
├── Piso 1
│   ├── Apto 101 → 🟢
│   ├── Apto 102 → ❓
│   └── Apto 103 → 🔴
│
├── Piso 2
│   ├── Apto 201 → 🟢
│   ├── Apto 202 → 🔴
│   └── Apto 203 → ❓
│
└── Piso 3
    ├── Apto 301 → ❓
    └── Apto 302 → 🟢
```

Esta información debe tener controles estrictos de privacidad.

---

# Incidencias geográficas

Cada incidencia tendrá información geográfica.

Ejemplos:

- Punto
- Área afectada
- Zona
- Barrio
- Comuna
- Ciudad
- Coordenadas
- Radio aproximado

El mapa permitirá filtros por:

- Tipo de incidencia
- Gravedad
- Estado
- Zona
- Comuna
- Fecha
- Nivel de confianza
- Necesidad

---

# Fotografías y videos

El sistema deberá soportar:

- Fotografías
- Videos
- Evidencias multimedia

Inicialmente se utilizará infraestructura de Supabase para almacenamiento.

La capa de almacenamiento deberá estar desacoplada mediante una abstracción.

```text
Application
     │
     ▼
Media Service
     │
     ▼
Storage Provider
     │
     ├── Supabase Storage
     │
     └── AWS S3
```

Esto permitirá posteriormente migrar a AWS sin modificar la lógica de negocio.

---

# Inteligencia Artificial

La arquitectura deberá quedar preparada para incorporar posteriormente:

- Embeddings
- Búsqueda semántica
- Clasificación de imágenes
- Análisis de fotografías
- Detección de duplicados
- Agrupación de reportes
- Detección de patrones
- Priorización de incidencias
- Análisis de texto
- Asistencia para rescatistas

La IA no debe ser una autoridad final sobre información crítica.

Las decisiones de alto impacto deberán mantener mecanismos de validación y supervisión humana.

---

# Ayuda y recursos

Los ciudadanos podrán solicitar:

- Agua
- Comida
- Medicamentos
- Herramientas
- Insumos médicos
- Transporte
- Refugio
- Rescate

También podrán ofrecer:

- Alimentos
- Herramientas
- Vehículos
- Transporte
- Voluntariado
- Insumos

La plataforma podrá integrarse posteriormente con plataformas externas de transporte y logística.

---

# Rescatistas

Los rescatistas tendrán una vista especializada.

Podrán consultar:

- Emergencias
- Personas atrapadas
- Personas desaparecidas
- Incidencias
- Prioridades
- Ubicaciones
- Rutas afectadas
- Recursos
- Solicitudes

Y podrán actualizar:

```text
PENDIENTE
    ↓
ASIGNADO
    ↓
EN CAMINO
    ↓
EN OPERACIÓN
    ↓
RESUELTO
```

---

# Privacidad

La plataforma manejará información altamente sensible.

Los perfiles podrán contener:

- CC
- Nombre
- Fotografía
- Documento de identidad
- Residencia
- Ubicación
- Información familiar
- Información de emergencia

Sin embargo:

**La información sensible no debe ser pública.**

La ubicación exacta deberá estar disponible únicamente para usuarios o roles autorizados.

La información pública deberá utilizar ubicación aproximada cuando sea suficiente.

---

# Identificación

La plataforma podrá contemplar mecanismos de identificación para ayudar a reconocer personas.

Ejemplos:

- Fotografía
- QR de emergencia
- Información de identidad
- Datos de contacto
- Vinculación familiar

Cualquier mecanismo biométrico o de reconocimiento facial deberá tratarse como una capacidad sensible y requerirá controles específicos de privacidad, seguridad, consentimiento y cumplimiento normativo.

---

# QR de emergencia

Cada persona podrá generar un:

**QR de emergencia**

El QR podrá permitir acceder a información mínima de emergencia.

Por ejemplo:

```text
PERSONA

Nombre: Carlos Pérez

🟢 Estado: Estoy bien

Contacto de emergencia:
Disponible

Información médica:
Disponible para personal autorizado
```

El QR no debe exponer información privada innecesaria.

---

# Historial y auditoría

Todas las acciones importantes deberán poder rastrearse.

Ejemplo:

```text
13:02
Juan reporta persona desaparecida

13:07
María agrega fotografía

13:15
Pedro realiza reporte coincidente

13:20
Sistema agrupa reportes

13:31
Familiar confirma identidad

13:45
Rescatista verifica ubicación

14:10
Persona encontrada

14:11
Incidencia resuelta
```

Esto será fundamental para:

- Seguridad
- Auditoría
- Calidad
- Investigación de incidentes
- Corrección de información

---

# Moderación

La plataforma deberá permitir reportar:

- Información falsa
- Fotografías falsas
- Personas reportadas incorrectamente
- Spam
- Información manipulada
- Reportes duplicados

Los moderadores podrán:

- Revisar
- Confirmar
- Rechazar
- Fusionar
- Marcar como falso
- Solicitar información adicional

---

# Arquitectura preparada para AWS

La infraestructura inicial será:

```text
                 alertcitizen
                      │
                      ▼
                  Supabase
                ┌─────┴─────┐
                │           │
             Postgres     Storage
```

La arquitectura futura podrá evolucionar hacia:

```text
                       AWS
                        │
       ┌────────────────┼─────────────────┐
       │                │                 │
       ▼                ▼                 ▼
   Compute           PostgreSQL       Object Storage
       │                │                 │
       │                │                 │
       │                │                 ▼
       │                │            Fotografías
       │                │            Videos
       │                │            Evidencias
       │                │
       ▼                ▼
 Microservices      Database
       │
       ▼
    Redis
       │
       ▼
 Cache / Events
```

El objetivo es que el cambio de proveedor sea principalmente una decisión de infraestructura y no un cambio de dominio.

---

# Principios arquitectónicos

## 1. Desacoplamiento

El dominio no debe depender directamente de Supabase.

## 2. Offline First

La aplicación móvil debe asumir que puede no existir conexión.

## 3. Security First

Los datos de personas y ubicaciones deben protegerse desde el diseño.

## 4. Human Verification

La información crítica no debe considerarse verdadera únicamente por algoritmos o cantidad de reportes.

## 5. Event Driven

La arquitectura debe estar preparada para eventos como:

```text
PersonReported
IncidentCreated
IncidentUpdated
PersonFound
PersonMarkedSafe
ReportVerified
ReportRejected
HelpRequested
RescueAssigned
```

## 6. Observabilidad

Las operaciones críticas deben poder rastrearse.

## 7. Auditabilidad

Los cambios importantes deben mantener historial.

## 8. Provider Agnostic

Supabase será el punto de partida, AWS será una posible evolución.

## 9. AI Ready

La arquitectura debe permitir incorporar embeddings, multimedia e inteligencia artificial sin modificar el núcleo del sistema.

## 10. Quality First

El sistema será diseñado desde el inicio pensando en:

- Testabilidad
- Validación
- Seguridad
- Trazabilidad
- Resiliencia
- Rendimiento
- Disponibilidad
- Recuperación ante fallos

---

# Diagrama conceptual final

```text
                              ┌─────────────────────┐
                              │     alertcitizen     │
                              └──────────┬──────────┘
                                         │
                         ┌───────────────┼───────────────┐
                         │               │               │
                         ▼               ▼               ▼
                  React Native        Preact         External
                     Mobile            Web           Integrations
                         │               │
                         └───────┬───────┘
                                 ▼
                         ┌───────────────┐
                         │  API Gateway  │
                         │     / BFF     │
                         └───────┬───────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
        Auth / Identity      People             Incidents
              │                  │                  │
              └──────────────────┼──────────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
           Reports            Alerts             Rescue
              │                  │                  │
              └──────────────────┼──────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │                         │
                    ▼                         ▼
               Redis L1/L2              PostgreSQL
                    │                         │
                    │                       Prisma
                    │                         │
                    └────────────┬────────────┘
                                 ▼
                              Supabase
                                 │
                    ┌────────────┼────────────┐
                    │            │            │
                    ▼            ▼            ▼
                 Storage      Database      Auth*
                    │
                    ▼
              Fotos / Videos
                    │
                    ▼
              Future AWS Layer
                    │
          ┌─────────┼──────────┐
          ▼         ▼          ▼
         S3      AI/ML     Embeddings
```

\* La autenticación debe mantenerse detrás de una capa de abstracción para evitar acoplar el dominio a un proveedor concreto.

---

# Referencias técnicas

La arquitectura propuesta aprovecha capacidades nativas de NestJS para microservicios y sus mecanismos de middleware, guards, interceptors, eventos y diferentes transportes. citeturn0search2turn0search6turn0search4

Prisma soporta PostgreSQL y proveedores compatibles como Supabase, lo que encaja con la estrategia inicial de infraestructura desacoplada. citeturn0search0turn0search3
