# 02 · Diseño de mi proyecto (RA2)

## 1. Información recopilada (CE 2a)

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| APIs públicas de catálogo de anime | Jikan API es gratuita y de uso público, pero tiene un límite de 3 peticiones por segundo y 60 por minuto. | [Jikan API](https://docs.api.jikan.moe/) | 28-nov-26 | leído |
| APIs públicas de cátalogo de anime | AniList API ofrece un catálogo similar, pero es más complejo de usar. | [AniList](https://docs.anilist.co/) | 28-nov-26 | leído |
| Seguridad en consultas SQL y contraseñas (PHP) | El manual de PHP recomienda password_hash() para cifrar contraseñas y sentencias preparadas con PDO para evitar inyección SQL. | [Manual PHP](https://www.php.net/manual/es/pdo.prepared-statements.php) | 28-nov-26 | leído |
| Seguridad en consultas SQL y contraseñas (PHP) | OWASP confirma que las sentencias preparadas son la defensa principal contra inyección SQL y desaconseja concatenar variables en las consultas. | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) | 28-nov-26 | leído |

## 2. Viabilidad técnica (CE 2b)

| Criterio | Alternativa A: Aplicación web responsive | Alternativa B: Aplicación móvil nativa |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? |Sí, es en lo que se basa el ciclo.|No, tendría que aprender lenguajes y entornos fuera del temario del ciclo |
| Coste |Muy bajo |Un poco más alto |
| ¿Cubre mis requisitos? |Sí, permite gestionar usuarios, consumir API, actualizar progreso sin recargas y adaptarse a pantallas móviles. |Sí, aunque requiere mantener dos proeyctos distintos aparte del servidor. |
| Principal riesgo |Que la experiencia en pantallas pequeñas no sea tan fluida como una app nativa si no se cuida el diseño responsive. |No llegar a tiempo a la entrega y el doble de trabajo. |

**Decisión y motivo:** Elijo la alternativa A pues, es un proyecto enfocado en mi FP, cubro todos los criterios de calificación requeridos y me permite adaptarme para llegar a tiempo a la entrega. Aunque al elegirla, pierdo ventajas propias de una app móvil como las notificaciones push nativas en el teléfono o acceso directo sin navegador.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| Usuarios | Registro de cuentas nuevas, inicio y cierre de sesión, validación de contraseñas y protección de rutas mediante sesión PHP. | RF-01 |
| Catálogo | Consulta paginada de animes consumiendo datos JSON desde la API externa y visualización de sus tarjetas en pantalla. | RF-02 |
| Listas y seguimiento | Creación y gestión de listas personales (viendo, pendientes, completados, favoritos y listas propias) y registro del progreso de cada anime (episodios vistos, fecha de visionado y puntuación del 1 al 10). | RF-03, RF-04 |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 Gestionar el acceso y perfiles de usuario | 100 % de registros e inicios de sesión válidos en pruebas, con contraseñas bien cifradas. |
| OBJ-02 Explorar el catálogo de anime | Respuesta correcta y renderizado correcto de las tarjetas paginadas en pantalla. |
| OBJ-03 Organizar listas y progreso de visionado | Creación de al menos 4 estados de lista (viendo, pendientes, completados, favoritos) y actualización asíncrona de episodios vistos, fecha y puntuación (1-10) sin errores ni pérdida de datos en MySQL tras recargar. |
| OBJ-04 Ofrecer una interfaz fluida y sin recargas | Tiempo de carga inicial y búsquedas inferior a 2 segundos medido en Chrome DevTools (Network) y actualización de progreso sin recargar la página. |
| OBJ-05 Garantizar seguridad, usabilidad y accesibilidad | 0 consultas SQL sin sentencias preparadas (PDO), HTTPS activo, 0 desbordamientos horizontales en móvil/escritorio y puntuación ≥ 90 en Accessibility de Google Lighthouse. |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| Registro, inicio y cierre de sesión con validación de contraseñas y gestión básica del perfil. | Inicio de sesión mediante cuentas externas como Google o MyAnimeList |
| Consulta paginada y búsqueda en el catálogo de anime consumiendo datos de Jikan API. | Reproducción o streaming de vídeos/episodios, por motivos legales de derechos de autor y capacidad de servidor. |
| Gestión de listas personales (viendo, pendientes, completados, favoritos y listas propias) y registro de episodios vistos, fecha y puntuación (1-10). | Seguimiento de manga, novelas ligeras u otros formatos. |
| Interfaz web responsive tanto en móvil y escritorio, accesible y con actualización asíncrona del progreso. | Aplicación móvil nativa |


## 5. Recursos (CE 2e)

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| Desarrollador web full-stack (yo) | personal | 120 horas | Todas las partes (Usuarios, Catálogo, Listas y seguimiento) |
| Ordenador / portátil de desarrollo | material | 1 unidad | Todas las partes (desarrollo y pruebas) |
| Entorno local (VS Code, XAMPP, Git) | material | 1 paquete | Todas las partes (código, servidor local y control de versiones) |
| Alojamiento web con soporte PHP y MySQL | material | 1 año | Todas las partes (despliegue en producción) |
| Dominio web | material | 1 año | Todas las partes (acceso público a la web) |
| Servicio externo Jikan API v4 | material | 1 servicio | Catálogo |


## 6. Presupuesto (CE 2f)

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Desarrollador web full-stack (yo) | 120 horas | 14,00 € | 1.680,00 € | Referencia salarial desarrollador web junior (BOE / Convenio Consultoría) - [Convenio TIC BOE](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2023-17238) (07-dic-2026, `leído`) |
| Ordenador / portátil de desarrollo | 1 unidad | 0,00 € | 0,00 € | Ya disponible en propiedad (coste 0 € para el proyecto) (07-dic-2026, `leído`) |
| Entorno local (VS Code, XAMPP, Git) | 1 paquete | 0,00 € | 0,00 € | Software libre y gratuito - [XAMPP](https://www.apachefriends.org/) / [VS Code](https://code.visualstudio.com/) (07-dic-2026, `leído`) |
| Alojamiento web compartidocon PHP/MySQL | 1 año | 35,88 € | 35,88 € | Plan básico anual (2,99 €/mes) - [Hostinger](https://www.hostinger.es/alojamiento-web) (07-dic-2026, `leído`) |
| Dominio web | 1 año | 9,99 € | 9,99 € | Registro anual estándar - [Nominalia](https://www.nominalia.com/dominios/) (07-dic-2026, `leído`) |
| Servicio externo Jikan API v4 | 1 servicio | 0,00 € | 0,00 € | API pública y gratuita sin clave - [Jikan API](https://jikan.moe/) (07-dic-2026, `leído`) |
| **Total** | | | **1.725,87 €** | |

## 7. Financiación (CE 2g)

**Dinero necesario para empezar:** 45,87 €

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| Aportación propia (ahorros personales) | 45,87 € | Pago único anual de alojamiento del servidor y dominio web sin intereses ni obligación de devolución; cubre el dominio y alojamiento inicial. |
| Capitalización en trabajo propio | 1.680,00 € | Horas de desarrollo aportadas por el creador del proyecto sin aportar de mi propio dinero |

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    V["Visitante"] -->|"Consulta catálogo y envía registro"| S["KarasuSync"]
    U["Usuario registrado"] -->|"Credenciales, listas y progreso"| S
    S -->|"Catálogo, listas y estado guardado"| U
    S -->|"Peticiones de búsqueda y paginación"| E["Jikan API"]
    E -->|"Ficha y listado de animes (JSON)"| S
```

**Cómo leerlo:** El visitante accede a KarasuSync para explorar el catálogo o crear una cuenta, mientras que el usuario registrado inicia sesión para gestionar sus listas personales y guardar su progreso. Para obtener la información actualizada de los animes sin mantener una base de datos propia de catálogo, la aplicación realiza peticiones a la API externa Jikan y recibe los datos en formato JSON.

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    U["Usuario / Visitante<br/>(Navegador Web)"] -->|"HTML, CSS, JS / Peticiones Fetch"| FE["Frontend Web<br/>(HTML5, CSS3, JavaScript)"]
    FE -->|"Peticiones HTTP / JSON"| BE["Backend API y Lógica<br/>(PHP 8 + PDO)"]
    BE -->|"Consultas SQL preparadas"| DB[("Base de Datos<br/>(MySQL)")]
    FE -->|"Consultas REST de catálogo"| EXT["Jikan API v4<br/>(Servicio Externo)"]
    EXT -->|"Datos de animes (JSON)"| FE
```

**Cómo leerlo:** El usuario interactúa desde su navegador con el frontend (HTML, CSS y JavaScript), que consulta directamente la API externa Jikan para mostrar el catálogo de animes sin sobrecargar el servidor propio. Para el registro, inicio de sesión y guardado de listas o progreso, el frontend se comunica de forma asíncrona con el backend en PHP, que valida las sesiones y persiste los datos de forma segura en MySQL mediante PDO.

#### 8.2.2 Datos

```mermaid
erDiagram
    USUARIO ||--o{ LISTA : crea
    LISTA ||--o{ SEGUIMIENTO_ANIME : contiene

    USUARIO {
        int id PK
        string nombre_usuario
        string email
        string password_hash
        datetime fecha_registro
    }
    LISTA {
        int id PK
        int usuario_id FK
        string nombre
        string tipo_estado
    }
    SEGUIMIENTO_ANIME {
        int id PK
        int lista_id FK
        int mal_id_anime
        int episodios_vistos
        int puntuacion
        date fecha_visionado
    }
```

**Cómo leerlo:** Cada usuario registrado puede crear y gestionar múltiples listas personales (tanto las predefinidas como viendo, pendientes, completados o favoritos, como listas personalizadas). Dentro de cada lista se almacenan registros de seguimiento vinculados al identificador del anime en Jikan (mal_id_anime), guardando los episodios vistos, la fecha de visionado y la puntuación del 1 al 10.

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| Inicio / Catálogo (index.php) | Visitante y Usuario registrado | Buscador, filtros y cuadrícula paginada de tarjetas de anime obtenidas de Jikan API; botón para ver ficha o añadir a lista (si hay sesión iniciada). | RF-02, RNF-01, RNF-03 |
| Detalle de Anime (anime.php) | Visitante y Usuario registrado | Portada, sinopsis, episodios totales y puntuación media; si el usuario está autenticado, selector para añadirlo a una lista y registrar progreso. | RF-02, RF-03, RF-04 |
| Acceso y Registro (auth.php) | Visitante | Formularios alternables de inicio de sesión y registro de nueva cuenta con validación de campos y contraseñas. | RF-01, RNF-02 |
| Mis Listas y Seguimiento (perfil.php)| Usuario registrado | Pestañas por lista (viendo, pendientes, completados, favoritos y listas propias), creación/borrado de listas y controles rápidos (+1 episodio, fecha y nota 1-10) guardados por fetch. | RF-01, RF-03, RF-04, RNF-01 |

```mermaid
flowchart LR
    P1["Inicio / Catálogo"] -->|"Clic en tarjeta de anime"| P2["Detalle de Anime"]
    P1 -->|"Clic en Iniciar sesión / Registro"| P3["Acceso y Registro"]
    P1 -->|"Clic en Mis Listas (autenticado)"| P4["Mis Listas y Seguimiento"]
    P3 -->|"Login o registro correcto"| P4
    P2 -->|"Añadir a lista (autenticado)"| P4
    P4 -->|"Cerrar sesión"| P1
```

**Cómo leerlo:** Desde la pantalla principal de catálogo cualquier visitante puede explorar fichas de anime o ir a la pantalla de acceso para registrarse o iniciar sesión. Una vez autenticado, el usuario accede a su panel de listas y seguimiento, desde donde puede gestionar sus colecciones, actualizar su progreso o volver al catálogo para añadir nuevos títulos.

## 9. Calidad a controlar (CE 2i)

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | Puntuación igual o superior a 90 / 100. | Auditoría con Google Lighthouse (pestaña Accessibility) sobre las vistas de catálogo y perfil. |
| Rendimiento | Tiempo de carga inicial y búsquedas inferior a 2 segundos. | Medición del tiempo de carga y peticiones fetch en Chrome DevTools. |
| Seguridad | 0 consultas SQL concatenadas y 100 % de contraseñas cifradas con hash seguro. | Revisión manual del código PHP verificando el uso exclusivo de sentencias preparadas, además de certificado HTTPS activo. |
| Usabilidad | Pantalla adaptada a resoluciones desde 360 px (móvil) hasta 1920 px (escritorio). | Inspección visual con el modo dispositivo de Chrome DevTools y prueba de navegación básica con 2 compañeros. |
