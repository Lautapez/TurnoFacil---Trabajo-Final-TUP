# 🗓️ TurnoFácil - Sistema de Gestión de Turnos

> **Trabajo Final Integrador (TFI)**
> 🎓 **Carrera:** Tecnicatura Universitaria en Programación (TUP) — UTN
> 👥 **Equipo:** Cristian Paolucci, Lautaro Pez, Gabriel Carbajal,
> 👩‍🏫 **Tutora:** Sofía Raia

---

📋 Índice

1. 👥 [Integrantes y Enfoque de Trabajo](#-integrantes-y-enfoque-de-trabajo)
2. 🎯 [Descripción y Visión de Negocio](#-descripción-y-visi%C3%B3n-de-negocio)
3. ⚠️ [Problemática y Justificación](#️-problemática-y-justificación)
4. 🎯 [Objetivos](#-objetivos)
5. 📋 [Reglas de Negocio del Sistema](#-reglas-de-negocio-del-sistema)
6. 👤 [Actores del Sistema](#-actores-del-sistema)
7. 📦 [Alcance y Módulos del MVP](#-alcance-y-módulos-del-mvp)
8. 📝 [Historias de Usuario](#-historias-de-usuario)
9. ⚠️ [Riesgos, Supuestos y Restricciones](#️-riesgos-supuestos-y-restricciones)
10. 🗄️ [Modelo de Base de Datos](#️-modelo-de-base-de-datos)
11. 🏗️️ [Arquitectura y Stack Tecnológico](#️-arquitectura-y-stack-tecnológico)
12. 🛠️ [Instalación y Ejecución](#️-instalación-y-ejecución)
13. 🔌 [Contratos de API REST](#-contratos-de-api-rest)
14. 🚀 [Roadmap de Escalabilidad](#-roadmap-de-escalabilidad)
15. 📦 [Entrega Final y Limitaciones](#-entrega-final-y-limitaciones)

---

## 👥 Integrantes y Enfoque de Trabajo

El equipo de desarrollo está conformado por:

* **Lautaro Pez**
* **Cristian Paolucci**
* **Gabriel Carbajal**


**Tutora:** Sofía Raia

Para la ejecución del proyecto se adopta un enfoque de ingeniería basado en **buenas prácticas de la industria** y **metodologías ágiles**.

Las responsabilidades técnicas y funcionales se gestionan de manera transversal, promoviendo la colaboración integral en todas las capas del software:

* 💻 Frontend
* ⚙️ Backend
* 🗄️ Base de Datos
* 🔀 Control de versiones con Git
* 🌿 Estrategias de ramificación
* 👀 Revisiones de código mediante Pull Requests

---

## 🎯 Descripción y Visión de Negocio

**TurnoFácil** es una solución web centralizada diseñada para **optimizar, agilizar y automatizar la gestión de agendas de profesionales independientes**.

Está orientada a profesionales como:

* 🩺 Médicos
* 🧠 Psicólogos
* 🥗 Nutricionistas
* 🦵 Kinesiólogos
* 📚 Profesores particulares
* 👨‍⚕️ Otros profesionales independientes

El sistema busca superar la simple digitalización de una agenda, proporcionando un entorno **robusto, seguro y escalable** que permita equilibrar:

> **La eficiencia operativa del profesional + una experiencia de usuario simple y fluida para el cliente.**

---

## ⚠️ Problemática y Justificación

### 🧪 Validación del Problema (Encuesta Exploratoria y Casos Documentados)

En el informe final se documentó una validación exploratoria mediante una encuesta de 3 respuestas (con el alcance y limitación muestral correspondientes), complementada con **casos reales observados de solicitud y gestión de turnos** y en el contraste directo con el comportamiento del sistema **TurnoFácil**:

- **Caso 1 — Consulta de disponibilidad y coordinación manual de turnos médicos:** Al solicitar un turno médico por canales informales o de coordinación manual, la disponibilidad real no siempre es visible de forma inmediata y requiere ida y vuelta para verificar días y horarios libres. En **TurnoFácil**, este punto se aborda mediante la configuración previa de días y franjas horarias del profesional (`HU03` y `RN-01`) y la reserva sobre espacios disponibles (`HU02`).
- **Caso 2 — Riesgo de superposición y falta de control de horarios ocupados:** Cuando la agenda se gestiona de manera manual o descentralizada, existe el riesgo de asignar dos citas en el mismo horario o no reflejar a tiempo un turno ya tomado. En **TurnoFácil**, esto se controla mediante la validación de rangos horarios y la restricción de exclusión `no_solapamiento_turnos` en PostgreSQL (`RN-02`).
- **Caso 3 — Cancelaciones, reprogramaciones y trazabilidad de estados:** Al cancelar o cambiar un turno fuera de tiempo o de forma informal, se pierde claridad sobre si el horario volvió a estar libre o qué ocurrió con la cita anterior. En **TurnoFácil**, la cancelación y reprogramación se acotan a estados `PENDIENTE` o `CONFIRMADO` hasta 2 horas antes del inicio, liberando el bloque horario (`RN-03`) y conservando el historial mediante estado `CANCELADO` sin borrado físico (`RN-04`).

### 📌 Situación Actual

Actualmente, muchos profesionales independientes gestionan sus turnos mediante herramientas informales como:

* 📱 WhatsApp
* 📒 Agendas físicas
* 💬 Mensajería instantánea
* 📑 Registros manuales

Esta modalidad genera diferentes problemas administrativos y operativos.

### 🔴 Principales problemas detectados

| Problema                          | Descripción                                                                                    |
| --------------------------------- | ---------------------------------------------------------------------------------------------- |
| ⏰ **Superposición de horarios**   | Errores humanos en el control manual de disponibilidad que pueden generar conflictos de citas. |
| 📥 **Falta de trazabilidad**      | Pérdida de solicitudes y mensajes importantes dentro de bandejas de entrada saturadas.         |
| 🔄 **Fricción operativa**         | Procesos lentos y manuales para reprogramar o cancelar turnos.                                 |
| 🗂️ **Inexistencia de historial** | Falta de un registro centralizado y seguro de las interacciones con los clientes.              |

### 💡 Solución propuesta

Implementar una plataforma digital que permita:

* Centralizar la gestión de turnos.
* Automatizar la disponibilidad.
* Reducir errores humanos.
* Evitar superposición de horarios.
* Facilitar cancelaciones y reprogramaciones.
* Mantener un historial organizado.
* Liberar tiempo administrativo del profesional.

---

## 🎯 Objetivos

### 🏆 Objetivo General

Desarrollar, desplegar y documentar un **Producto Mínimo Viable (MVP)** funcional de software web durante el ciclo del TFI.

El sistema contará con una arquitectura **desacoplada y robusta**, orientada a resolver la problemática de gestión de turnos de profesionales independientes.

### 📌 Objetivos Específicos

#### 🔐 Seguridad y Autenticación

Implementar un sistema de autenticación basado en:

* Roles de usuario.
* Tokens seguros.
* Spring Security.
* Protección de rutas del backend.

#### 🗄️ Consistencia de Datos

Diseñar y normalizar una base de datos relacional utilizando **PostgreSQL**, garantizando:

* Integridad referencial.
* Consistencia de datos.
* Validaciones transaccionales.
* Prevención de cruces de agendas.

#### 🎨 Experiencia de Usuario

Construir una interfaz web:

* Interactiva.
* Responsiva.
* Adaptada a dispositivos móviles.
* Adaptada a dispositivos de escritorio.

Tecnologías principales:

**React + Vite + Tailwind CSS**

---

## 👤 Actores del Sistema

### 👨‍💻 Cliente / Paciente

Es el usuario final de la plataforma.

Puede:

* Registrarse.
* Iniciar sesión.
* Buscar profesionales por especialidad.
* Consultar disponibilidad.
* Solicitar turnos.
* Reprogramar turnos.
* Cancelar turnos.
* Consultar su historial.

### 🩺 Profesional / Administrador

Es el prestador del servicio.

Puede:

* Gestionar su perfil.
* Configurar sus días de atención.
* Definir franjas horarias.
* Visualizar su agenda.
* Administrar el estado de los turnos.
* Consultar información mediante un Dashboard.

---

## 📦 Alcance y Módulos del MVP

### 👤 Módulo de Usuarios

* Registro de nuevos usuarios.
* Inicio de sesión seguro.
* Recuperación de contraseña *(opcional)*.
* Gestión de roles.

### 🩺 Módulo de Profesionales

* Alta de profesionales.
* Baja de profesionales.
* Configuración de días disponibles.
* Configuración de horarios de atención.

### 📅 Módulo de Turnos

* Solicitud de turnos.
* Consulta de disponibilidad.
* Reprogramación de citas.
* Cancelación de turnos.
* Gestión del estado del turno.

### 📊 Módulo Administrativo

* Dashboard general.
* Visualización de turnos.
* Gestión general de usuarios.
* Estadísticas básicas de utilización de la agenda.

---

## 🚧 Exclusiones del MVP

Para evitar el crecimiento descontrolado del alcance (*Scope Creep*), las siguientes funcionalidades quedan fuera de la primera versión:

* 💳 Integración con Mercado Pago o Stripe.
* 🧾 Facturación electrónica automatizada.
* 🏛️ Sincronización con organismos fiscales como AFIP.
* 📱 Envío masivo de SMS.
* 💬 Integración con APIs de WhatsApp de pago.

> Estas funcionalidades quedan contempladas para **futuras etapas de escalabilidad**.

---

## ⚙️ Requerimientos No Funcionales

### 🔐 Seguridad

* Contraseñas protegidas mediante algoritmos de hashing seguros.
* Utilización de **BCrypt**.
* Protección de rutas de la API REST.

### ⚡ Rendimiento

El sistema apunta a obtener:

> **Objetivo orientativo de rendimiento** (sujeto a benchmark formal; en verificación con `curl` se observó `HTTP 502` en `0.33s`, sin validar latencia funcional ni *cold start* del plan gratuito de Render).

### 🧹 Mantenibilidad

El código debe aplicar:

* Diseño modular.
* Separación de responsabilidades.
* Clean Code.
* Arquitectura por capas.
* Buenas prácticas de desarrollo en Java/Spring Boot.

---

### 📋 Reglas de Negocio del Sistema

El sistema implementa de forma lógica y transaccional las siguientes reglas de negocio para garantizar la consistencia operativa y respaldar las validaciones del backend:

* **RN-01: Disponibilidad horaria obligatoria**  
  Un cliente no puede reservar un turno fuera de la franja horaria y los días de la semana configurados previamente por el profesional en su agenda.
* **RN-02: Prevención de superposición de agendas**
  Un profesional no puede tener dos turnos no cancelados (`PENDIENTE`, `CONFIRMADO` o `FINALIZADO`) cuyos intervalos horarios se superpongan parcial o totalmente en una misma fecha. El backend lo valida por rango (inicio y duración) antes de guardar y devuelve un mensaje claro; la restricción de exclusión `no_solapamiento_turnos` de la base de datos actúa como última barrera ante reservas concurrentes y excluye únicamente los registros en estado `CANCELADO`.
* **RN-03: Liberación automática de horarios**  
  Un turno que adquiere el estado `CANCELADO` libera de forma automática el bloque horario correspondiente, permitiendo que el espacio vuelva a estar disponible para nuevas reservas de cualquier cliente.
* **RN-04: Restricciones de cancelación y reprogramación**

  Un turno puede ser cancelado o reprogramado únicamente cuando se encuentre en estado `PENDIENTE` o `CONFIRMADO`.

  Además, la operación sólo estará permitida hasta 2 horas antes de la hora de inicio del turno. Una vez superado ese límite, el sistema rechazará cualquier solicitud de cancelación o reprogramación.

  La cancelación no elimina físicamente el registro del turno, sino que actualiza su estado a `CANCELADO`, preservando el historial y la trazabilidad de la información.
* **RN-05: Restricción de acceso por roles**  
  Un usuario con rol `CLIENTE` no puede modificar ni configurar agendas profesionales, así como tampoco acceder a los paneles de control administrativos del sistema.

  ---

## 📝 Historias de Usuario

### HU01 — Registro de Nuevos Usuarios

> **Como** cliente,
> **quiero** registrarme en la plataforma con mi correo electrónico y contraseña,
> **para** acceder a las funcionalidades del sistema.

#### ✅ Criterio de Aceptación — Given / When / Then

**Given:** el usuario se encuentra en el formulario de registro.

**When:** ingresa credenciales válidas y que no existen previamente en el sistema.

**Then:** la base de datos almacena la información de forma segura y permite posteriormente iniciar sesión.

---

### HU02 — Solicitud de Turno

> **Como** cliente autenticado,
> **quiero** seleccionar un profesional y un espacio horario disponible,
> **para** reservar una cita de manera autónoma.

#### ✅ Criterio de Aceptación — Given / When / Then

**Given:** el usuario visualiza la agenda libre de un profesional en una fecha determinada.

**When:** selecciona un horario disponible y confirma la operación.

**Then:** el sistema genera un registro de turno en estado **Pendiente/Confirmado** y bloquea inmediatamente el horario para evitar solapamientos.

---

### HU03 — Configuración de Disponibilidad Horaria

> **Como** profesional autenticado,
> **quiero** configurar mis días y franjas horarias de atención,
> **para** que los clientes puedan solicitar citas únicamente dentro de mi disponibilidad real.

#### ✅ Criterio de Aceptación — Given / When / Then

**Given:** el profesional accede a su panel de gestión de agenda.

**When:** define los días de la semana y los rangos horarios de atención.

**Then:** el sistema actualiza la base de datos y habilita esos bloques horarios para los clientes.

---

### HU04 — Visualización del Dashboard

> **Como** administrador o profesional,
> **quiero** visualizar un panel de control con el estado general de los turnos,
> **para** realizar un seguimiento operativo de la jornada.

#### ✅ Criterio de Aceptación — Given / When / Then

**Given:** el profesional inicia sesión con rol administrativo.

**When:** accede a la sección de Dashboard.

**Then:** el sistema muestra de forma estructurada los turnos:

* 🟡 Pendientes
* 🟢 Confirmados
* 🔴 Cancelados

correspondientes al día actual.

---

## ⚠️ Riesgos, Supuestos y Restricciones

### 💭 Supuestos

Se considera que:

* El equipo mantendrá una dedicación horaria constante.
* Existirán canales de comunicación fluidos durante el desarrollo.
* Las plataformas cloud seleccionadas mantendrán estabilidad operativa durante las pruebas y la entrega final.

Plataformas consideradas:

**Render · Vercel · Supabase**

### 🚨 Riesgos y Mitigación

| Riesgo                                           | Mitigación                                                                                    |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| 🔄 **Desfasaje entre Backend y Frontend**        | Definición temprana de los contratos de API y utilización de Pull Requests.                   |
| ☁️ **Curva de aprendizaje del despliegue cloud** | Realización de despliegues incrementales y pruebas de conectividad desde las primeras etapas. |

### ⛔ Restricciones

**Temporal**

Plazos académicos establecidos por el cronograma de la cátedra universitaria.

**Tecnológica**

Uso obligatorio de:

* Control de versiones.
* Arquitectura por capas.
* Patrones arquitectónicos.
* Java/Spring Boot.

---

## 🗄️ Modelo de Base de Datos

El sistema utiliza un **modelo relacional normalizado** para garantizar la integridad y consistencia de la información.

### ✅ Justificación de Normalización

El modelo de datos fue diseñado siguiendo los principios de la **Tercera Forma Normal (3FN)**, con el objetivo de reducir redundancias y evitar anomalías de inserción, actualización y eliminación.

Como ejemplo, las especialidades fueron separadas en una entidad propia (`especialidades`) en lugar de almacenarse como texto dentro de la tabla `profesionales`. Esta decisión permite reutilizar registros de especialidades, mantener la consistencia de los datos y evitar duplicidades o errores de escritura.

Asimismo, cada entidad almacena únicamente atributos propios de su dominio, eliminando dependencias transitivas y favoreciendo la integridad referencial mediante claves primarias y foráneas.

### 📊 Tablas principales

#### 👤 Usuarios

| Campo        | Descripción                           |
| ------------ | ------------------------------------- |
| `id`         | Clave primaria                        |
| `nombre`     | Nombre del usuario                    |
| `apellido`   | Apellido del usuario                  |
| `email`      | Correo electrónico                    |
| `password`   | Contraseña almacenada de forma segura |
| `rol`        | Rol dentro del sistema                |
| `activo`     | Estado lógico del usuario             |
| `created_at` | Fecha y hora de creación del usuario  |

#### 🧩 Especialidades

| Campo    | Descripción                     |
|----------|---------------------------------|
| `id`     | Clave primaria                  |
| `nombre` | Nombre único de la especialidad |

#### 🩺 Profesionales

| Campo             | Descripción                   |
| ----------------  | ------------------------------|
| `id`              | Clave primaria                |
| `usuario_id`      | FK → usuarios                 |
| `especialidad_id` | FK → especialidades           |
| `telefono`        | Teléfono de contacto          |
| `activo`          | Estado lógico del profesional |

#### 🕐 Horarios

| Campo            | Descripción        |
| ---------------- | ------------------ |
| `id`             | Clave primaria     |
| `profesional_id` | FK → profesionales |
| `dia_semana`     | Día de la semana   |
| `hora_inicio`    | Inicio de atención |
| `hora_fin`       | Fin de atención    |

#### 📅 Turnos

| Campo              | Descripción                                     |
| ------------------ | ----------------------------------------------- |
| `id`               | Clave primaria                                  |
| `usuario_id`       | FK → usuarios                                   |
| `profesional_id`   | FK → profesionales                              |
| `fecha`            | Fecha del turno                                 |
| `hora`             | Hora del turno                                  |
| `duracion_minutos` | Duración del turno en minutos                   |
| `estado`           | Pendiente / Confirmado / Cancelado / Finalizado |

### 🔗 Modelo Entidad-Relación

```mermaid
erDiagram
    USUARIOS {
        int id PK
        string nombre
        string apellido
        string email UK
        string password
        string rol
        boolean activo
        timestamp created_at
    }

    ESPECIALIDADES {
        int id PK
        string nombre UK
    }

    PROFESIONALES {
        int id PK
        int usuario_id FK, UK
        int especialidad_id FK
        string telefono
        boolean activo
    }

    HORARIOS {
        int id PK
        int profesional_id FK
        int dia_semana
        time hora_inicio
        time hora_fin
    }

    TURNOS {
        int id PK
        int usuario_id FK
        int profesional_id FK
        date fecha
        time hora
        int duracion_minutos
        string estado
        timestamp created_at
    }

    ESPECIALIDADES ||--o{ PROFESIONALES : "clasifica"
    USUARIOS ||--o{ PROFESIONALES : "es perfil de"
    PROFESIONALES ||--o{ HORARIOS : "configura"
    PROFESIONALES ||--o{ TURNOS : "atiende"
    USUARIOS ||--o{ TURNOS : "reserva"
```

---

## 🏗️ Arquitectura y Stack Tecnológico

El proyecto adopta una **arquitectura desacoplada de tres capas lógicas**:

```text
┌─────────────────────────────┐
│       🎨 PRESENTACIÓN       │
│   React + Vite + Tailwind   │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│     ⚙️ LÓGICA DE NEGOCIO    │
│ Java + Spring Boot + JPA    │
│      + Spring Security      │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│       🗄️ PERSISTENCIA       │
│          PostgreSQL         │
└─────────────────────────────┘
```

### 💻 Frontend

* **React**
* **Vite**
* **Tailwind CSS**
* **JavaScript (JSX)**

☁️ **Hosting:** Vercel

### ⚙️ Backend

* **Java**
* **Spring Boot**
* **Spring Data JPA**
* **Hibernate**
* **Spring Security**

☁️ **Hosting:** Render

### 🗄️ Base de Datos

* **PostgreSQL**

☁️ **Hosting:** Supabase

### 🔀 Control de Versiones

* **Git**
* **GitHub**
* Flujo basado en ramas.
* Code Review.
* Pull Requests.
* Control de entregas.

---

## 🛠️ Instalación y Ejecución

### Requisitos

* **Java 17**
* **Node.js 18 o superior** (incluye `npm`)
* **PostgreSQL 14 o superior** (la extensión `btree_gist` viene en el paquete estándar `contrib`)
* **Git**

Maven no hace falta instalarlo: el proyecto incluye el *wrapper* (`mvnw`).

### 1. Clonar el repositorio

```bash
git clone https://github.com/Lautapez/TurnoFacil---Trabajo-Final-TUP.git
cd TurnoFacil---Trabajo-Final-TUP
```

### 2. Base de datos

```bash
createdb -U postgres turnofacil
psql -U postgres -d turnofacil -f database/schema.sql
```

Hibernate corre en modo `validate`: **no crea tablas**, por eso hay que cargar `database/schema.sql` antes de arrancar el backend.

### 3. Variables de entorno del backend

Credenciales del administrador inicial: las que definas en `ADMIN_EMAIL` y `ADMIN_PASSWORD` (por ejemplo `admin@ejemplo.com` / `<tu-clave-de-admin>`). No se publican claves reales en el repositorio.

Copiar `backend/.env.example` a `backend/.env` y completarlo (la tabla de variables está en [Contratos de API REST](#-contratos-de-api-rest)). Como mínimo hay que definir `JWT_SECRET` (32+ caracteres; se puede generar con `openssl rand -base64 48`), la contraseña de la base y `ADMIN_EMAIL` / `ADMIN_PASSWORD` para el primer administrador.

Spring Boot **no lee** archivos `.env` por sí solo. Hay que cargarlas en la terminal donde se arranca el backend:

```bash
# Linux / Mac
cd backend
set -a; source .env; set +a

# PowerShell
cd backend
Get-Content .env | Where-Object { $_ -match '^[^#].*=' } | ForEach-Object { $k,$v = $_ -split '=',2; Set-Item "env:$k" $v }
```

O definirlas en la configuración de ejecución del IDE (IntelliJ / VS Code). El archivo `.env` está ignorado por Git: no se sube al repositorio.

#### Ejecución del backend desde IntelliJ IDEA
1. Abrí el proyecto en **IntelliJ IDEA** y aceptá cargar Maven (`backend/pom.xml`).
2. Abrí `backend/src/main/java/com/turnofacil/backend/TurnofacilBackendApplication.java`.
3. Hacé clic derecho sobre la clase → **More Run/Debug** → **Modify Run Configuration...**.
4. Activá **Environment variables** y cargá las variables separadas por `;` (ejemplo):

DB_URL=jdbc:postgresql://localhost:5432/turnofacil;DB_USERNAME=postgres;DB_PASSWORD=TU_CONTRASEÑA;JWT_SECRET=TU_CLAVE_SECRETA_DE_32_CARACTERES_MINIMO;ADMIN_EMAIL=admin@ejemplo.com;ADMIN_PASSWORD=<tu-clave-de-admin>;CORS_ALLOWED_ORIGINS=http://localhost:5173

5. Guardá con **Apply** y **OK**, y ejecutá **`TurnofacilBackendApplication`** con **Run** (`▶`) hasta ver que levanta en el puerto `8080`.

### 4. Backend

```bash
cd backend
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

Queda disponible en `http://localhost:8080`. Si falta `JWT_SECRET` la aplicación no arranca (es intencional).

### 5. Primer administrador

Al arrancar, si `ADMIN_EMAIL` y `ADMIN_PASSWORD` están definidas y ese email no existe, el backend crea un usuario con rol `ADMINISTRADOR`. El registro público **siempre crea clientes**: el rol `PROFESIONAL` solo lo asigna un administrador.

### 6. Frontend

```bash
cd frontend
npm install
npm run dev
```

Abrir `http://localhost:5173`. En desarrollo, Vite redirige `/api` al backend (puerto 8080), por lo que no hace falta configurar nada más.

#### Ejecución local del frontend y CORS en desarrollo
1. Abrí una terminal en la carpeta `frontend` y ejecutá:

```bash
cd frontend
npm install
npm run dev
```
2. Abrí en el navegador `http://localhost:5173/`.
3. Si accedés directamente al backend (`http://localhost:8080`) desde el origen del frontend (`http://localhost:5173`) y ves un aviso de CORS (`Invalid CORS request`), agregá `CORS_ALLOWED_ORIGINS=http://localhost:5173` en las variables de entorno de la ejecución del backend y reiniciá el servidor.

### 7. Primer uso (flujo completo)

1. Iniciar sesión con el administrador y crear una **especialidad** (pestaña *Especialidades*).
2. Cerrar sesión y **registrar** un usuario nuevo (será `CLIENTE`).
3. Como administrador, en *Usuarios* asignarle el rol `PROFESIONAL` y en *Profesionales* crear su **perfil** (especialidad y teléfono).
4. Entrar como ese profesional y cargar sus franjas en *Mi agenda semanal*.
5. Registrar un cliente y **reservar** un turno dentro de una franja cargada.
6. Como profesional, **confirmar** y **finalizar** el turno desde el panel.

> Si a un usuario se le cambió el rol mientras tenía la sesión abierta, debe cerrar sesión y volver a entrar para ver su nueva pantalla.

### Tests

```bash
cd backend
./mvnw test        # Windows: .\mvnw.cmd test
```

Los tests **no requieren configuración ni base de datos**: cubren las reglas de negocio (RN-01 a RN-04, reprogramación, propiedad de los turnos) y la seguridad por rol. Además hay un test opcional de la restricción `EXCLUDE` y de la concurrencia contra un PostgreSQL real; se omite solo si no se define `TEST_DB_URL` (ver [`docs/PRUEBA_CONCURRENCIA.md`](docs/PRUEBA_CONCURRENCIA.md), que también incluye la demostración manual).

#### Ejecución de tests desde IntelliJ IDEA
Podés ejecutar cualquiera de las clases de prueba de `backend/src/test/java` directamente desde **IntelliJ IDEA** haciendo clic derecho sobre la clase o paquete y eligiendo **Run** (`▶`), o bien correr toda la suite con `./mvnw test` desde la terminal.
---

## 🔌 Contratos de API REST

Todos los endpoints, salvo `/api/auth/**`, exigen el header `Authorization: Bearer <token>`. Sin token la API responde `401`; con un rol insuficiente o sobre un recurso ajeno responde `403`.

El registro público **siempre crea un `CLIENTE`**. Los roles `PROFESIONAL` y `ADMINISTRADOR` los asigna un administrador desde el módulo administrativo. El primer administrador se crea al arrancar el backend con las variables de entorno `ADMIN_EMAIL` y `ADMIN_PASSWORD`.

### ⚙️ Variables de entorno del backend

| Variable | Obligatoria | Descripción |
| :--- | :---: | :--- |
| `JWT_SECRET` | Sí | Secreto de firma de los tokens (mínimo 32 caracteres). Sin ella la aplicación no arranca. |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | No | Conexión a PostgreSQL (hay valores por defecto para desarrollo local). |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | No | Crean el primer usuario `ADMINISTRADOR` si no existe. |
| `JWT_EXPIRATION` | No | Vigencia del token en milisegundos (por defecto 24 h). |
| `CORS_ALLOWED_ORIGINS` | No | Solo para despliegue: URL(s) del frontend permitidas por CORS, separadas por coma. |
| `PORT` | No | Puerto HTTP (por defecto 8080; las plataformas de hosting lo definen solas). |

### 🔐 Autenticación

| Método | Endpoint | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| POST | `/api/auth/register` | Público | Registro de un `CLIENTE` (el body no lleva rol). |
| POST | `/api/auth/login` | Público | Devuelve los datos del usuario y el token **JWT**. |

### 🩺 Profesionales, especialidades y agendas

| Método | Endpoint | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| GET | `/api/professionals` | Autenticado | Profesionales activos (DTO, sin datos sensibles). Filtro opcional `?especialidadId=`. |
| GET | `/api/professionals/me` | `PROFESIONAL` | Perfil profesional del usuario autenticado. |
| POST | `/api/professionals` | `ADMINISTRADOR` | Crea el perfil de un usuario que ya tiene rol `PROFESIONAL`. |
| PUT | `/api/professionals/{id}/deactivate` | `ADMINISTRADOR` | Baja lógica. |
| PUT | `/api/professionals/{id}/activate` | `ADMINISTRADOR` | Reactivación. |
| GET | `/api/professionals/{id}/availability` | Autenticado | Franjas horarias semanales del profesional. |
| POST | `/api/professionals/availability` | `PROFESIONAL` | Carga una franja en la agenda **del profesional autenticado** (se toma del token). |
| DELETE | `/api/professionals/availability/{id}` | `PROFESIONAL` | Elimina una franja **propia** de la agenda (los turnos ya reservados no se tocan). |
| GET | `/api/specialties` | Autenticado | Lista de especialidades. |
| POST | `/api/specialties` | `ADMINISTRADOR` | Crea una especialidad. |

### 📅 Gestión de Turnos

| Método | Endpoint | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| POST | `/api/appointments` | `CLIENTE` | Reserva para el cliente del token (RN-01, RN-02, RN-03, profesional activo). |
| GET | `/api/appointments/user/{id}` | El propio usuario o `ADMINISTRADOR` | Historial de turnos de un cliente. |
| GET | `/api/appointments/professional/{id}` | El propio profesional o `ADMINISTRADOR` | Agenda del profesional (HU04). |
| PUT | `/api/appointments/{id}/cancel` | Cliente dueño, profesional del turno o `ADMINISTRADOR` | Cancelación lógica (RN-04). |
| PUT | `/api/appointments/{id}/reschedule` | Cliente dueño, profesional del turno o `ADMINISTRADOR` | Reprogramación (RN-04); el turno vuelve a `PENDIENTE`. |
| PUT | `/api/appointments/{id}/confirm` | Profesional del turno o `ADMINISTRADOR` | `PENDIENTE` → `CONFIRMADO`. |
| PUT | `/api/appointments/{id}/finish` | Profesional del turno o `ADMINISTRADOR` | `CONFIRMADO` → `FINALIZADO`. |

### 🛠️ Módulo administrativo (`ADMINISTRADOR`)

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| GET | `/api/admin/dashboard` | Métricas: usuarios por rol, profesionales activos y turnos por estado. |
| GET | `/api/admin/users` | Lista de usuarios. |
| PUT | `/api/admin/users/{id}/role` | Asigna un rol (`CLIENTE`, `PROFESIONAL`, `ADMINISTRADOR`). |
| PUT | `/api/admin/users/{id}/status` | Activa o desactiva una cuenta. |
| GET | `/api/admin/professionals` | Todos los profesionales, activos e inactivos. |
| GET | `/api/admin/appointments` | Todos los turnos; filtro opcional `?fecha=yyyy-MM-dd`. |

---

## 🚀 Roadmap de Escalabilidad

La evolución del sistema se plantea mediante diferentes etapas.

### 🟢 Fase 1 — MVP

**Versión inicial funcional**

Incluye:

* 🔐 Autenticación con Spring Security.
* 👤 Gestión de perfiles.
* 🩺 Gestión de profesionales.
* 🕐 Configuración de agendas.
* 📅 Selección de turnos.
* 📊 Panel de control.
* 🗄️ PostgreSQL.

---

### 🔵 Fase 2 — Notificaciones Automatizadas

Incorporación de:

* 📧 Alertas por correo electrónico.
* 📱 APIs oficiales de mensajería.
* ⏰ Recordatorios automáticos.
* 🔔 Avisos de turnos próximos.

Ejemplo:

> Recordatorio automático **24 horas antes** del turno.

---

### 🟣 Fase 3 — Monetización

Incorporación de:

* 💳 Pasarelas de pago.
* 💰 Pago de señas.
* 🧾 Abonado previo de consultas.
* 🔒 Procesamiento seguro de pagos.

---

### 🟠 Fase 4 — Analítica Avanzada

Implementación de:

* 📊 Reportes estadísticos.
* 📈 Rendimiento (objetivo orientativo, sin benchmark formal versionado).
* 📅 Análisis de utilización de agendas.
* 👥 Estadísticas sobre clientes.
* 📋 Indicadores para profesionales.

---


## 📦 Entrega Final y Limitaciones

### 🔗 Enlaces de la entrega

| Entregable | Enlace |
| :--- | :--- |
| Sistema desplegado online | Backend (Render): https://turnofacil-backend-iqvd.onrender.com · Base de datos: PostgreSQL en Supabase · Frontend (Vercel): https://turno-facil-trabajo-final-tup.vercel.app · Desarrollo local: localhost:5173 (ver docs/DESPLIEGUE.md) |
| 📄 Informe final (PDF) | [`docs/Informe_TurnoFacil_Pez-Paolucci-Carbajal_final.pdf`](docs/Informe_TurnoFacil_Pez-Paolucci-Carbajal_final.pdf) |
| Video explicativo | https://drive.google.com/drive/u/0/folders/1go5ic2O9LuuTNVT9esAjr_dJryZARf4p |
| 🧪 Prueba de concurrencia (restricción `EXCLUDE`) | [`docs/PRUEBA_CONCURRENCIA.md`](docs/PRUEBA_CONCURRENCIA.md) |

### ⚠️ Limitaciones conocidas

Lo que **no está resuelto** en esta versión:

* **El token JWT se guarda en `localStorage`.** Un ataque XSS podría robarlo. La alternativa más segura es una cookie `HttpOnly` (con su protección CSRF) y un token de acceso de vida corta con *refresh token*.
* **No hay revocación de tokens ni cierre de sesión en el servidor:** un token es válido hasta que vence. Lo que sí se controla en cada pedido es que el usuario siga existiendo y activo, y su rol se lee de la base, no del token.
* **No hay recuperación de contraseña.** Las contraseñas se guardan con BCrypt y no pueden consultarse; hoy un olvido se resuelve creando otra cuenta o cambiando el hash en la base.
* **No hay protección contra fuerza bruta en el login** (límite de intentos).
* **El frontend conserva el rol de la sesión** hasta el próximo inicio de sesión: si un administrador cambia el rol de alguien, esa persona debe volver a entrar para ver su nueva pantalla (el backend ya aplica el cambio de inmediato).
* **La prueba de concurrencia contra PostgreSQL real es opcional** (se omite si no se configura una base de prueba) y no hay pruebas de integración HTTP de punta a punta ni pruebas automatizadas del frontend.
* **Sin notificaciones ni recordatorios,** sin manejo de feriados o excepciones de agenda, y un solo negocio por instalación (ver *Exclusiones del MVP* y *Roadmap*).
* **Despliegue en planes gratuitos:** el backend en Render puede tardar en responder tras un período de inactividad.

---

## 🎓 Trabajo Final Integrador

**TurnoFácil** integra conocimientos de diferentes áreas de la **Tecnicatura Universitaria en Programación de la UTN**, combinando:

> **Gestión de Desarrollo de Software + Metodología de Sistemas + Programación + Bases de Datos**

El objetivo es desarrollar una solución tecnológica que combine **arquitectura, programación, persistencia de datos y gestión de proyectos** dentro de un producto de software funcional y escalable.
