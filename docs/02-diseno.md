# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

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

*Semana del 3-dic. Recursos materiales y personales, con cantidades.*

## 6. Presupuesto (CE 2f)

*Semana del 3-dic. Presupuesto desglosado y coherente con los recursos.*

## 7. Financiación (CE 2g)

*Semana del 3-dic. Cuánto dinero hace falta para empezar y de dónde sale.*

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

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

### 8.2 Partes de la aplicación, datos e interfaz

*Semana del 3-dic.*

## 9. Calidad a controlar (CE 2i)

*Semana del 3-dic. Aspectos de calidad (accesibilidad, rendimiento, seguridad...) con su umbral.*
