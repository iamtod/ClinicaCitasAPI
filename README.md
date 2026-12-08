# ClinicaCitasAPI - Grupo 8

**Institución:** Zegel - Escuela de Tecnología  
**Unidad Didáctica:** Desarrollo de Servicios Web  
**Evaluación:** Evaluación Parcial  
**Docente:** Contreras Martínez, Rafael Félix
**Fecha:** Diciembre 2026  

### Integrantes del equipo

| Integrante | Rol en el proyecto |
| :--- | :--- |
| Virrueta Diaz, Victor Joel | Modelado de clases (POO), DTOs con validaciones y configuración de repositorio |
| Alvarez Franco, Walter Santiago | Lógica de negocio, persistencia en memoria y middleware de excepciones |
| Salas Gonzales, Diego Alberto| Controladores REST, documentación técnica y pruebas funcionales en Postman |

---

Web API RESTful desarrollada en **C# / .NET Core** bajo una arquitectura por capas desacopladas (`Controllers`, `Services`, `Models`, `DTOs`, `Middlewares`, `Exceptions`), persistencia simulada en memoria mediante inyección de dependencias (`Singleton`), manejo global de errores con respuestas estandarizadas (`ApiResponse`) y documentación interactiva con **OpenAPI + Scalar**.

---

## 1. Arquitectura y Estructura del Proyecto

```text
ClinicaCitasAPI/
├── Controllers/
│   └── CitasController.cs          # Endpoints RESTful (GET, POST, PUT, DELETE)
├── DTOs/
│   ├── ApiResponse.cs              # Formato estandarizado de respuestas JSON
│   └── CrearCitaDto.cs             # DTO de entrada con validaciones (Data Annotations)
├── Exceptions/
│   └── BusinessException.cs        # Excepción tipada para reglas de negocio con código HTTP
├── Middlewares/
│   └── ExceptionMiddleware.cs      # Interceptor global de errores (400, 404, 409, 500)
├── Models/
│   ├── Persona.cs                  # Clase base abstracta (Herencia y encapsulamiento)
│   ├── Paciente.cs                 # Hereda de Persona con datos propios del paciente
│   ├── Medico.cs                   # Hereda de Persona con especialidad y colegiatura
│   └── Cita.cs                     # Entidad principal de gestión de citas médicas
├── Services/
│   ├── Interfaces/
│   │   └── ICitaService.cs         # Contrato del servicio (Abstracción)
│   └── CitaService.cs              # Lógica de negocio, reglas y lista en memoria
├── Properties/
│   └── launchSettings.json         # Configuración de ejecución local (Puerto 5059)
├── Program.cs                      # Configuración IoC (Singleton), pipeline HTTP y Scalar
└── README.md                       # Documentación técnica del proyecto
```

---

## 2. Requisitos Previos

* .NET SDK 9.0 o superior instalado.
* Visual Studio Code (recomendado con la extensión **C# Dev Kit**) o Visual Studio.
* Git (para clonar el repositorio).
* Postman (para ejecutar y evidenciar las pruebas funcionales).

---

## 3. Ejecución del Proyecto

### Opción A: Desde Terminal (.NET CLI)

Ubicado en la carpeta `ClinicaCitasAPI`, ejecuta los siguientes comandos:

```powershell
git clone <URL_DEL_REPOSITORIO>
cd ClinicaCitasAPI
dotnet restore
dotnet build
dotnet run
```

*(Usar `dotnet watch run` si deseas recarga automática al editar el código).*

### Acceso a la Documentación Interactiva

Una vez iniciado el servidor en el puerto `5059`:

* **Portal Interactivo Scalar:** `http://localhost:5059/scalar/v1`
* **Especificación OpenAPI (JSON):** `http://localhost:5059/openapi/v1.json`
* **Endpoint base de la API:** `http://localhost:5059/api/Citas`

---

## 4. Endpoints Principales y Semántica HTTP

El controlador `CitasController` implementa las operaciones estándar REST bajo la ruta base `/api/Citas`:

| Método | Ruta | Descripción | Códigos de Respuesta |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/Citas` | Lista todas las citas médicas almacenadas en memoria | `200 OK` |
| `GET` | `/api/Citas/{id}` | Obtiene el detalle de una cita específica por su ID | `200 OK`, `404 Not Found` |
| `POST` | `/api/Citas` | Registra una nueva cita validando DTO y reglas de negocio | `201 Created`, `400 Bad Request`, `409 Conflict` |
| `PUT` | `/api/Citas/{id}` | Actualiza los datos de una cita existente en memoria | `200 OK`, `400 Bad Request`, `404 Not Found` |
| `DELETE` | `/api/Citas/{id}` | Elimina una cita médica registrada por su ID | `204 No Content`, `404 Not Found` |

### Ejemplos de Uso

**1. Registrar una nueva cita (`POST /api/Citas`)**

Solicitud (JSON):
```json
{
  "pacienteId": 2,
  "medicoId": 1,
  "fechaHora": "2026-12-10T10:30:00",
  "motivo": "Control de cardiología"
}
```

Respuesta (`201 Created`):
```json
{
  "exito": true,
  "mensaje": "Cita registrada correctamente.",
  "datos": {
    "id": 2,
    "pacienteId": 2,
    "medicoId": 1,
    "fechaHora": "2026-12-10T10:30:00",
    "motivo": "Control de cardiología",
    "estado": "Programada"
  }
}
```

**2. Consulta de recurso inexistente (`GET /api/Citas/999`)**

Respuesta controlada por el middleware (`404 Not Found`):
```json
{
  "Exito": false,
  "Mensaje": "No se encontró la cita con ID 999.",
  "Datos": null
}
```

---

## 5. Reglas de Negocio y Manejo de Excepciones

El sistema implementa validaciones de formato en `CrearCitaDto` (Data Annotations) y reglas de negocio directamente en `CitaService`:

1. **RN01 — Integridad de Datos Obligatorios:** `PacienteId` y `MedicoId` deben ser enteros positivos (`[Range(1, int.MaxValue)]`), `FechaHora` es obligatoria y `Motivo` debe tener entre 5 y 200 caracteres (`[StringLength]`) -> `400 Bad Request`.
2. **RN02 — Vigencia de Fecha:** No se permite registrar citas con una fecha y hora igual o anterior al momento actual del servidor (`FechaHora <= DateTime.Now`) -> `400 Bad Request`.
3. **RN03 — Prevención de Cruces de Horario:** Un médico no puede tener dos citas activas (con estado distinto a `"Cancelada"`) programadas en la misma fecha y hora -> `409 Conflict`.
4. **RN04 — Existencia del Recurso:** Cualquier operación de consulta (`GET`), actualización (`PUT`) o eliminación (`DELETE`) sobre un identificador inexistente detiene el flujo -> `404 Not Found`.

### Middleware Global (`ExceptionMiddleware`)

Todas las excepciones de negocio (`BusinessException`) y errores no controlados del servidor (`500 Internal Server Error`) son interceptados de forma centralizada por `ExceptionMiddleware`. El middleware retorna siempre una respuesta JSON consistente con la estructura `ApiResponse<object>` (`Exito`, `Mensaje`, `Datos`) y el código HTTP correspondiente, ocultando cualquier *Stack Trace* interno al cliente.

---

## 6. Datos de Prueba Precargados (`CitaService`)

Al iniciar la aplicación, `CitaService` (registrado como `Singleton` en `Program.cs`) inicializa la colección en memoria `List<Cita>` con un registro semilla y un contador autoincremental (`_nextId`) para simular el comportamiento de una base de datos real:

| Entidad | Cantidad inicial | Rango de IDs | Observaciones |
| :--- | :--- | :--- | :--- |
| `Cita` | 1 | `1` | Cita precargada para el día siguiente (`DateTime.Now.AddDays(1)`), `PacienteId: 1`, `MedicoId: 1`, motivo `"Consulta general de control"`, estado `"Programada"`. |

---

## 7. Pruebas Funcionales

Las pruebas del sistema pueden ejecutarse desde **Scalar** (`http://localhost:5059/scalar/v1`) o mediante **Postman** (enviando el encabezado `Content-Type: application/json` en las peticiones `POST` y `PUT`).

Flujo de pruebas recomendado para evidenciar el funcionamiento completo:

1. `GET /api/Citas` -> Verifica la carga inicial en memoria (`200 OK`).
2. `POST /api/Citas` -> Registra una nueva cita con fecha futura y motivo válido (`201 Created`).
3. `GET /api/Citas/2` -> Consulta la cita recién creada por su ID (`200 OK`).
4. `PUT /api/Citas/2` -> Actualiza el horario o motivo de la cita (`200 OK`).
5. `POST /api/Citas` (caso de error) -> Envía una fecha pasada o un motivo menor a 5 caracteres (`400 Bad Request`) o un horario ya ocupado por el mismo médico (`409 Conflict`).
6. `GET /api/Citas/999` (caso de error) -> Comprueba la respuesta centralizada del `ExceptionMiddleware` (`404 Not Found`).
7. `DELETE /api/Citas/2` -> Elimina el registro de la lista en memoria (`204 No Content`).
