# Plan de Pruebas de Seguridad del Software

## 1. Objetivo y Alcance

**Propósito:** El objetivo de este documento es definir y detallar el plan de pruebas de seguridad para el sistema **ss-ingenius-inventory**. Este plan establece el alcance, las metodologías, las herramientas y los criterios de aceptación para identificar, evaluar y mitigar las vulnerabilidades de seguridad antes del despliegue en producción, asegurando la confidencialidad, integridad y disponibilidad de los datos manejados por la aplicación.

**Alcance:** El plan cubre la totalidad del sistema, abarcando sus dos componentes principales:

*   **Backend (`ss-ingenius-inventory-backend`):**
    *   **Capa de API:** Todos los endpoints expuestos, incluyendo su lógica de negocio.
    *   **Autenticación y Autorización:** Mecanismos de login, gestión de tokens JWT y control de acceso basado en roles (RBAC).
    *   **Lógica de Negocio:** Procesos internos y flujos de datos.
    *   **Persistencia de Datos:** Interacción con la base de datos PostgreSQL, enfocándose en prevenir ataques de inyección SQL.
    *   **Entorno:** Configuraciones del servicio, variables de entorno y dependencias (Rust).

*   **Frontend (`ss-ingenius-inventory-frontend`):**
    *   **Capa de Cliente:** Lógica de la aplicación ejecutada en el navegador.
    *   **Autenticación:** Proceso de login, almacenamiento seguro de tokens (Local Storage / Session Storage) y gestión de la sesión del usuario.
    *   **Validación de Formularios:** Sanitización y validación de todas las entradas del usuario para prevenir ataques de Cross-Site Scripting (XSS).
    *   **Comunicación con API:** Interacción segura con el backend, incluyendo la protección contra ataques como Cross-Site Request Forgery (CSRF).
    *   **Entorno:** Configuraciones de despliegue (HTTPS), gestión de dependencias (NPM) y seguridad de la configuración de Vite.

## 2. Tipos de Pruebas a Realizar

Para garantizar una cobertura completa, se ejecutarán los siguientes tipos de pruebas de seguridad, combinando análisis estático y dinámico:

1.  **Análisis Estático de Código Fuente (SAST - Static Application Security Testing):**
    *   **Descripción:** Inspección automatizada del código fuente para identificar vulnerabilidades conocidas y malas prácticas de codificación sin ejecutar la aplicación.
    *   **Herramientas:** `cargo-audit` para dependencias de Rust, `npm audit` para dependencias de JavaScript y linters de seguridad como `eslint-plugin-security`.

2.  **Análisis Dinámico de la Aplicación (DAST - Dynamic Application Security Testing):**
    *   **Descripción:** Pruebas automatizadas sobre la aplicación en ejecución para detectar vulnerabilidades a nivel de HTTP, como las incluidas en el OWASP Top 10.
    *   **Herramientas:** OWASP ZAP (Zed Attack Proxy), Burp Suite (Community Edition).

3.  **Pruebas de Penetración (Simuladas):**
    *   **Descripción:** Intentos controlados de explotar vulnerabilidades de la aplicación para evaluar el impacto real de un ataque. Se centrará en la lógica de negocio, el control de acceso y la gestión de sesiones.
    *   **Metodología:** Basada en la guía de pruebas de OWASP (WSTG).

4.  **Pruebas de Componentes y Dependencias:**
    *   **Descripción:** Verificación de que todas las librerías y dependencias de terceros, tanto en el backend como en el frontend, estén actualizadas y libres de vulnerabilidades conocidas (CVEs).
    *   **Herramientas:** `cargo-audit`, `npm audit`, Snyk.

5.  **Pruebas de Configuración de Seguridad:**
    *   **Descripción:** Revisión de las configuraciones de seguridad del servidor, la base de datos y la aplicación web (encabezados HTTP, políticas de CORS, configuración de cookies, etc.).
    *   **Metodología:** Revisión manual y uso de herramientas como `nmap` y escáneres de seguridad online.

## 3. Casos de Prueba

A continuación, se detallan los casos de prueba por funcionalidad de seguridad.

### 3.1. Autenticación

| ID | Funcionalidad | Caso de Prueba | Descripción | Resultado Esperado | Estado |
|----|----------------|----------------|--------------|--------------------|--------|
| **AUT-001** | Autenticación | **Login exitoso con credenciales válidas** | Un usuario registrado intenta iniciar sesión con su email y contraseña correctos. | El sistema autentica al usuario, genera un token JWT y redirige al dashboard. | Pendiente |
| **AUT-002** | Autenticación | **Login fallido con contraseña incorrecta** | Un usuario intenta iniciar sesión con un email válido y una contraseña incorrecta. | El sistema rechaza la autenticación y muestra un mensaje de error genérico. | Pendiente |
| **AUT-003** | Autenticación | **Login fallido con usuario inexistente** | Un usuario intenta iniciar sesión con un email no registrado en el sistema. | El sistema rechaza la autenticación y muestra un mensaje de error genérico. | Pendiente |
| **AUT-004** | Autenticación | **Login con campos vacíos** | El usuario intenta enviar el formulario de login sin rellenar los campos. | El frontend muestra errores de validación y no se realiza ninguna petición a la API. | Pendiente |
| **AUT-005** | Autenticación | **Intento de inyección SQL en login** | Se introduce una carga útil de inyección SQL (ej. `' OR '1'='1`) en el campo de email y/o contraseña. | La API rechaza la petición, no se produce ninguna inyección y la base de datos no se ve comprometida. | Pendiente |
| **AUT-006** | Autenticación | **Intento de XSS en login** | Se introduce una carga útil de XSS (ej. `<script>alert(1)</script>`) en los campos del formulario. | La entrada es sanitizada. Si se refleja en la UI, se muestra como texto plano y el script no se ejecuta. | Pendiente |
| **AUT-007** | Autenticación | **Verificación de hashing de contraseñas** | Se verifica en la base de datos que las contraseñas de los usuarios están almacenadas usando un algoritmo de hashing fuerte (Argon2). | Las contraseñas en la base de datos no son legibles en texto plano y están hasheadas. | Pendiente |
| **AUT-008** | Autenticación | **Bloqueo de cuenta por fuerza bruta (simulado)** | Se realizan múltiples intentos de login fallidos consecutivos para un mismo usuario. | El sistema bloquea temporalmente la cuenta o introduce un retardo de tiempo creciente entre intentos. | Pendiente |
| **AUT-009** | Autenticación | **Sensibilidad a mayúsculas/minúsculas** | Se prueba si el campo de email es sensible a mayúsculas y minúsculas durante el login. | El comportamiento debe ser consistente. Generalmente, el email no es sensible a mayúsculas/minúsculas. | Pendiente |
| **AUT-010** | Autenticación | **Autocompletado de contraseñas en formulario** | Se verifica que el campo de contraseña tiene el atributo `autocomplete="current-password"` para ser gestionado por los navegadores. | El atributo está presente para mejorar la usabilidad y seguridad. | Pendiente |

### 3.2. Autorización y Control de Acceso

| ID | Funcionalidad | Caso de Prueba | Descripción | Resultado Esperado | Estado |
|----|----------------|----------------|--------------|--------------------|--------|
| **AUTZ-001** | Autorización | **Acceso a recurso protegido sin autenticación** | Un usuario no autenticado intenta acceder a un endpoint de la API que requiere un token. | La API responde con un código de error 401 (Unauthorized) o 403 (Forbidden). | Pendiente |
| **AUTZ-002** | Autorización | **Acceso de rol de usuario a recurso de admin** | Un usuario con rol "Estudiante" intenta acceder a un endpoint reservado para "Administradores". | La API deniega el acceso con un código de error 403 (Forbidden). | Pendiente |
| **AUTZ-003** | Autorización | **Acceso de rol de admin a recurso de admin** | Un usuario con rol "Administrador" accede a un endpoint reservado para administradores. | La API permite el acceso y devuelve los datos solicitados. | Pendiente |
| **AUTZ-004** | Autorización | **Ocultar elementos de UI basados en rol** | Se verifica que los elementos de navegación o botones para funciones de administrador no son visibles para un usuario "Estudiante". | La UI se renderiza de forma condicional y oculta los elementos no autorizados. | Pendiente |
| **AUTZ-005** | Autorización | **Acceso directo a rutas de admin en frontend** | Un usuario "Estudiante" intenta navegar directamente a una URL del frontend reservada para administradores (ej. `/admin/users`). | El sistema de enrutamiento del frontend lo redirige o le muestra una página de acceso denegado. | Pendiente |
| **AUTZ-006** | Autorización | **Insecure Direct Object Reference (IDOR)** | Un usuario autenticado intenta acceder o modificar un recurso (ej. un item de inventario) cambiando el ID en la URL o petición API a uno que no le pertenece. | La API verifica que el usuario tiene permisos sobre el recurso solicitado antes de procesar la petición. El acceso es denegado. | Pendiente |
| **AUTZ-007** | Autorización | **Modificación de método HTTP** | Se intenta acceder a un endpoint con un método no permitido (ej. `DELETE` en un endpoint de solo lectura). | La API rechaza la petición con un código de error 405 (Method Not Allowed). | Pendiente |
| **AUTZ-008** | Autorización | **Acceso a API con token de otro usuario** | Se obtiene un token válido de Usuario A y se utiliza para intentar acceder a los recursos privados del Usuario B. | El acceso a los recursos del Usuario B es denegado. | Pendiente |
| **AUTZ-009** | Autorización | **Validación de permisos de negocio** | Un usuario intenta realizar una acción que, aunque permitida por su rol, viola una regla de negocio (ej. solicitar un item sin stock). | La API deniega la acción y devuelve un mensaje de error apropiado. | Pendiente |
| **AUTZ-010** | Autorización | **Exposición de Endpoints no públicos** | Se escanean los endpoints de la API para asegurar que solo los endpoints públicos están expuestos sin autenticación. | Solo los endpoints de login, registro (si existe) y quizás documentación son públicos. El resto requiere autenticación. | Pendiente |

### 3.3. Gestión de Sesión

| ID | Funcionalidad | Caso de Prueba | Descripción | Resultado Esperado | Estado |
|----|----------------|----------------|--------------|--------------------|--------|
| **SES-001** | Gestión de Sesión | **Expiración del token JWT** | Se intenta usar un token JWT después de que su tiempo de expiración (claim `exp`) haya pasado. | La API rechaza el token y devuelve un error 401, solicitando una nueva autenticación. | Pendiente |
| **SES-002** | Gestión de Sesión | **Uso de token inválido o manipulado** | Se intenta acceder a un recurso protegido con un token JWT cuya firma ha sido alterada. | La API no puede verificar la firma del token y deniega el acceso con un error 401. | Pendiente |
| **SES-003** | Gestión de Sesión | **Cierre de sesión (Logout)** | Un usuario hace clic en el botón de "Cerrar Sesión". | El frontend elimina el token JWT del almacenamiento (Local/Session Storage) y redirige al usuario a la página de login. | Pendiente |
| **SES-004** | Gestión de Sesión | **Reutilización de token después de logout** | Se copia un token antes de cerrar sesión y se intenta usar para acceder a un recurso protegido después del logout. | Si el token no está en una lista negra, la API lo aceptará. El cliente no debería permitirlo. Se evalúa la estrategia de invalidación. | Pendiente |
| **SES-005** | Gestión de Sesión | **Almacenamiento seguro del token en cliente** | Se inspecciona cómo y dónde el frontend almacena el token JWT. | El token no debe almacenarse en lugares vulnerables a XSS. Se prefieren cookies HttpOnly si es posible, aunque Local Storage es común en SPAs. | Pendiente |
| **SES-006** | Gestión de Sesión | **Contenido del payload del JWT** | Se decodifica el payload de un token JWT para verificar que no contiene información sensible (ej. contraseñas, PII detallada). | El payload contiene solo la información necesaria para la sesión, como el ID de usuario, rol y fecha de expiración. | Pendiente |
| **SES-007** | Gestión de Sesión | **Uso del token en las cabeceras** | Se verifica que el frontend envía el token en la cabecera `Authorization` con el esquema `Bearer`. | Todas las peticiones a endpoints protegidos incluyen la cabecera `Authorization: Bearer <token>`. | Pendiente |
| **SES-008** | Gestión de Sesión | **Revocación de sesión del lado del servidor** | Se simula un escenario donde un administrador necesita revocar la sesión de un usuario (ej. por compromiso de cuenta). | El sistema debe tener un mecanismo para invalidar tokens activos antes de su expiración (ej. lista negra de tokens). | Pendiente |
| **SES-009** | Gestión de Sesión | **Persistencia de sesión entre recargas** | Un usuario autenticado recarga la página. | La sesión del usuario persiste y no se le solicita volver a iniciar sesión. | Pendiente |
| **SES-010** | Gestión de Sesión | **Manejo de múltiples sesiones** | Un usuario inicia sesión en dos dispositivos o navegadores diferentes. | El sistema debe manejar ambas sesiones de forma independiente y segura. Las acciones en una no deben afectar negativamente a la otra. | Pendiente |

### 3.4. Validación de Entradas y Sanitización

| ID | Funcionalidad | Caso de Prueba | Descripción | Resultado Esperado | Estado |
|----|----------------|----------------|--------------|--------------------|--------|
| **VAL-001** | Validación | **Inyección de XSS Reflejado** | Se introduce un script (ej. `<script>alert('XSS')</script>`) en un campo de un formulario de creación/edición. | El backend sanitiza la entrada y la devuelve como texto plano. El script no se ejecuta en el navegador. | Pendiente |
| **VAL-002** | Validación | **Inyección de XSS Almacenado** | Se guarda un payload XSS en la base de datos a través de un campo de texto. Luego se visita la página que muestra ese dato. | La aplicación codifica la salida correctamente (Output Encoding) para que el navegador renderice el script como texto y no lo ejecute. | Pendiente |
| **VAL-003** | Validación | **Intento de Inyección SQL** | En un campo que se usa para filtrar datos, se introduce una carga de inyección SQL. | El backend utiliza consultas parametrizadas (preparadas), lo que neutraliza el ataque. La consulta falla o no devuelve resultados inesperados. | Pendiente |
| **VAL-004** | Validación | **Validación de tipo de dato** | Se introduce texto en un campo que espera un número, o viceversa. | El frontend (con Zod) y el backend (con `validator`) rechazan la entrada y devuelven un error de validación claro. | Pendiente |
| **VAL-005** | Validación | **Validación de longitud de campo** | Se introduce un texto demasiado largo en un campo con una longitud máxima definida. | La API rechaza la entrada con un error 400 (Bad Request) indicando el fallo de validación. | Pendiente |
| **VAL-006** | Validación | **Validación de campos obligatorios** | Se envía una petición a la API omitiendo un campo que es obligatorio. | La API responde con un error 400 y un mensaje que indica qué campo falta. | Pendiente |
| **VAL-007** | Validación | **Manipulación de parámetros en la URL** | Se modifican los parámetros de una URL de filtrado para incluir caracteres maliciosos o cargas de inyección. | El backend valida y sanitiza todos los parámetros de la URL antes de usarlos. | Pendiente |
| **VAL-008** | Validación | **Inyección de comandos del sistema operativo** | Se introducen payloads como `; ls -la` en los campos de entrada para intentar ejecutar comandos en el servidor. | La aplicación no es vulnerable; los datos de entrada nunca se pasan directamente a una shell del sistema. | Pendiente |
| **VAL-009** | Validación | **Carga de archivos maliciosos (si aplica)** | Si existe una función de subida de archivos, se intenta subir un archivo con una extensión peligrosa (ej. `.php`, `.exe`) o un "file-like shell". | El sistema valida la extensión del archivo, su tipo MIME y, preferiblemente, lo almacena en una ubicación no ejecutable y lo sirve con las cabeceras correctas. | Pendiente |
| **VAL-010** | Validación | **Errores de validación detallados** | Se envían datos incorrectos a la API. | La API devuelve mensajes de error claros en formato JSON que indican qué campos fallaron la validación y por qué, pero sin exponer información interna del sistema. | Pendiente |

## 4. Resultados de Pruebas

En esta sección se describen los resultados esperados y los criterios de aceptación para cada tipo de prueba definido. El objetivo es establecer un estándar claro para considerar la aplicación como "apta" desde una perspectiva de seguridad.

### 4.1. Pruebas Unitarias de Seguridad
*   **Resultados Esperados:** Todas las pruebas unitarias que validan la lógica de seguridad (ej. funciones de hashing de contraseñas, validadores de datos) deben pasar exitosamente. Se espera una cobertura de código del 100% para estas funciones críticas.
*   **Ejemplo:** Una prueba que verifique que la función `hash_password` nunca devuelve el mismo hash para la misma contraseña dos veces (debido al `salt`).

### 4.2. Pruebas de Integración de Seguridad
*   **Resultados Esperados:** Las pruebas que verifican la interacción entre componentes deben confirmar que los flujos de seguridad funcionan de extremo a extremo. Por ejemplo, una petición a un endpoint protegido sin un token válido debe ser rechazada consistentemente por el middleware de autenticación.
*   **Ejemplo:** Una prueba de integración que simula una llamada a `/api/items` sin la cabecera `Authorization` debe recibir un código de estado `401 Unauthorized`.

### 4.3. Pruebas Funcionales de Seguridad
*   **Resultados Esperados:** Todos los casos de prueba definidos en la sección 3 deben ser ejecutados y su resultado debe coincidir con el "Resultado Esperado". No se debe poder bypassear la lógica de autenticación o autorización desde la interfaz de usuario.
*   **Ejemplo:** Al ejecutar el caso de prueba **AUTZ-006**, la API debe denegar el acceso al recurso solicitado, demostrando que el control de acceso a nivel de objeto es efectivo.

### 4.4. Pruebas de Penetración
*   **Resultados Esperados:** No se deben encontrar vulnerabilidades de severidad "Crítica" o "Alta" según la clasificación de OWASP. Las herramientas automatizadas (OWASP ZAP) no deben reportar vulnerabilidades de inyección (SQLi, XSS) o de configuración de seguridad graves.
*   **Ejemplo:** Un escaneo con OWASP ZAP no encuentra ninguna alerta de "Cross-Site Scripting (Stored)" o "SQL Injection".

### 4.5. Pruebas de Rendimiento (con enfoque en Seguridad)
*   **Resultados Esperados:** El sistema debe ser resistente a ataques básicos de denegación de servicio (DoS). Por ejemplo, los endpoints de autenticación deben tener un mecanismo de limitación de tasa (rate limiting) para prevenir ataques de fuerza bruta. El rendimiento no debe degradarse significativamente bajo un escaneo de seguridad.
*   **Ejemplo:** Al enviar 10 peticiones de login fallidas en menos de un minuto desde la misma IP, el sistema debe responder con un error `429 Too Many Requests`.

### 4.6. Pruebas de Aceptación
*   **Resultados Esperados:** Un usuario (actuando como administrador o estudiante) confirma que la aplicación se comporta como se espera en términos de seguridad: solo puede acceder a las secciones que le corresponden, el cierre de sesión es efectivo y los mensajes de error no exponen información sensible.
*   **Ejemplo:** El cliente final o Product Owner realiza una prueba de aceptación y confirma que no puede acceder a las URLs de administración habiendo iniciado sesión como un usuario estándar.

## 5. Lista de Observaciones y Recomendaciones

Esta tabla se irá completando a medida que se ejecuten las pruebas. A continuación, se incluyen algunas vulnerabilidades potenciales comunes como referencia inicial.

| Nº | Vulnerabilidad | Severidad | Evidencia | Recomendación | Estado |
|----|----------------|------------|------------|----------------|--------|
| 1  | **Exposición de información sensible en logs** | Media | *Descripción de cómo reproducirlo, ej: "Al fallar el login, la contraseña del usuario se registra en texto plano en los logs del backend."* | Configurar el nivel de logging para producción y asegurarse de que ninguna PII o credencial se guarde en los logs. | Pendiente |
| 2  | **Falta de encabezados de seguridad HTTP** | Media | *Reporte de herramientas como ZAP o SecurityHeaders.com, ej: "Ausencia del encabezado HSTS (Strict-Transport-Security)."* | Implementar los encabezados de seguridad recomendados por OWASP, como HSTS, Content-Security-Policy (CSP), y X-Content-Type-Options. | Pendiente |
| 3  | **Versiones de dependencias vulnerables** | Alta | *Salida de `npm audit` o `cargo-audit`, ej: "`axios` versión 1.7.9 tiene una vulnerabilidad de severidad alta (CVE-XXXX-YYYY)."* | Actualizar las dependencias a una versión parcheada y ejecutar las pruebas de regresión para asegurar la compatibilidad. | Pendiente |
| 4  | **Control de acceso roto (IDOR)** | Alta | *Descripción: "Un usuario con ID 1 puede ver el inventario del usuario con ID 2 cambiando la URL de `/api/user/1/inventory` a `/api/user/2/inventory`."* | En cada endpoint, verificar no solo que el usuario está autenticado, sino que también tiene los permisos necesarios para acceder o modificar el recurso específico que solicita. | Pendiente |
| 5  | **Configuración de CORS demasiado permisiva** | Media | *Configuración en el backend, ej: `actix_cors::Cors::default().allow_any_origin()`* | Configurar la política de CORS para que solo permita los orígenes (dominios) específicos desde los que el frontend servirá la aplicación. | Pendiente |
| 6  | **Payload de JWT no validado correctamente** | Crítica | *Descripción: "La API no verifica el algoritmo (`alg`) en la cabecera del JWT, permitiendo un ataque de `alg: none`."* | Asegurarse de que la librería `jsonwebtoken` esté configurada para verificar la firma y el algoritmo esperado (`HS256`, etc.) en cada petición. | Pendiente |
| 7  | **Falta de Rate Limiting en endpoint de login** | Alta | *Prueba de carga, ej: "Se pueden realizar más de 100 intentos de login por minuto desde una misma IP sin ser bloqueado."* | Implementar un middleware de `rate limiting` en los endpoints más sensibles, especialmente la autenticación. | Pendiente |

## 6. Conclusiones

Este Plan de Pruebas de Seguridad proporciona un marco de trabajo exhaustivo para evaluar y fortalecer la postura de seguridad del sistema **ss-ingenius-inventory**. La estrategia propuesta, que combina análisis estático (SAST), dinámico (DAST), revisión de dependencias y pruebas manuales basadas en la metodología OWASP, garantiza una cobertura integral tanto del backend de Rust como del frontend de React.

**Puntos Clave:**
*   **Cobertura Completa:** El plan aborda las áreas de seguridad más críticas para una aplicación web moderna, incluyendo la autenticación, autorización, gestión de sesiones y validación de entradas.
*   **Enfoque Proactivo:** La identificación temprana de vulnerabilidades a través de este plan permitirá al equipo de desarrollo corregirlas antes de que el software llegue a producción, reduciendo significativamente el riesgo de incidentes de seguridad.
*   **Metodología Estándar:** El uso de herramientas y metodologías reconocidas por la industria (OWASP, OWASP ZAP) asegura que las pruebas sean rigurosas y relevantes.

**Siguientes Pasos Recomendados:**
1.  **Ejecución del Plan:** Llevar a cabo todas las pruebas documentadas en un entorno de pre-producción que sea lo más similar posible al entorno de producción.
2.  **Registro de Hallazgos:** Documentar cada vulnerabilidad encontrada en la "Lista de Observaciones y Recomendaciones", asignando una severidad y un responsable para su corrección.
3.  **Remediación:** Priorizar y corregir las vulnerabilidades identificadas, comenzando por las de severidad "Crítica" y "Alta".
4.  **Re-verificación:** Volver a ejecutar las pruebas pertinentes después de aplicar los parches para validar que las vulnerabilidades han sido eliminadas y no se han introducido nuevas regresiones.

La seguridad no es un evento único, sino un proceso continuo. Se recomienda integrar las pruebas de seguridad automatizadas (como SAST y análisis de dependencias) en el ciclo de vida de desarrollo de software (CI/CD) para mantener una postura de seguridad sólida a lo largo del tiempo.
