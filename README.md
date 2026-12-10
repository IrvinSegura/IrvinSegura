<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Irvin Segura Ortiz, desarrollador full stack: Java y Spring Boot, C# y .NET, PHP y Laravel, Python y Flask, React, React Native y TypeScript, Kotlin y Android" />
</p>

<p align="center">
  <a href="#sobre-mí"><b>Sobre mí</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#proyectos"><b>Proyectos</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#otros-proyectos"><b>Otros proyectos</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#stack"><b>Stack</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#contacto"><b>Contacto</b></a>
</p>

## Sobre mí

Soy desarrollador **Full Stack** con 3 años de experiencia. Construyo sistemas completos, desde el modelado de datos hasta la interfaz de usuario, creando soluciones eficientes, escalables y fáciles de mantener. Me enfoco en desarrollar software funcional, optimizar procesos y resolver problemas mediante buenas prácticas de desarrollo y seguridad.

Construyo cada proyecto como software listo para producción: pruebas automatizadas contra bases de datos reales, seguridad desde el diseño y los casos difíciles resueltos de verdad, como la concurrencia, los reintentos, las caídas de red y el trabajo sin conexión.

**Lo que he construido:**

*Plataformas web*

- **[Plataforma de atención al cliente con IA](https://github.com/IrvinSegura/PlataformaAtencionClientes)** (Spring Boot, React y Claude): responde por web, WhatsApp, correo, Messenger e Instagram citando sus fuentes, dice "no sé" en lugar de inventar y pasa la conversación a una persona en vivo. Multi-tenant con Row-Level Security, búsqueda híbrida con pgvector, cobro por consumo con Stripe y más de 700 pruebas.
- **[Optimizador de rutas de reparto](https://github.com/IrvinSegura/OptimizadorRutasReparto)** (Spring Boot, Timefold y React): arma la ruta de cada camión respetando capacidad, horarios y jornadas, con una app del chofer que funciona sin señal y seguimiento en vivo para la tienda. Medido contra los benchmarks de Solomon y Gehring & Homberger y con pruebas de carga en k6.
- **[Punto de venta](https://github.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Back)** (Spring Boot y React): el stock nunca queda negativo aunque dos cajeros vendan la última unidad a la vez, y un doble clic nunca cobra dos veces. 49 clases de prueba contra PostgreSQL real y despliegue solo cuando el CI pasa.
- **[Billetera digital](https://github.com/IrvinSegura/BilleteraDigital-)** (Spring Boot y React): libro mayor de partida doble, depósitos con Stripe, retiros por SPEI, transferencias que un reintento nunca duplica y doble factor. Monolito modular cuyos límites verifican Spring Modulith y ArchUnit, con métricas y trazas en Prometheus y Grafana.
- **[TaskBoard](https://github.com/IrvinSegura/TaskBoard)** (ASP.NET Core, SignalR y React): Kanban en tiempo real con chat y notas de voz, y un outbox transaccional que entrega cada evento una sola vez aunque corran varias instancias.
- **[Gestión de créditos](https://github.com/IrvinSegura/Registros-de-Creditos)** (Python y Flask): amortización, atrasos y reportes en Excel y PDF, con CSRF, CSP, bloqueo por intentos, más del 90 % de cobertura y pruebas en el navegador con Playwright.
- **[IRSO-BLOG](https://github.com/IrvinSegura/IRSO-BLOG)** (Laravel): permisos por rol validados en el servidor e inicio de sesión con Google, Microsoft o Facebook.

*Apps móviles*

- **[Smart Pantry](https://github.com/IrvinSegura/SmartPranty)** (Expo, React Native, FastAPI y Claude): despensa compartida del hogar que captura la compra por ticket, voz o código de barras, avisa qué está por caducar y propone recetas y un menú semanal que lo usan primero. Funciona sin conexión en Android, iOS y web.
- **[Nexus](https://github.com/IrvinSegura/Nexus)** (Kotlin y Jetpack Compose): red social para Android con feed sin conexión, historias con música y círculos privados cuyo acceso valida el servidor. Multi-módulo con Clean Architecture, MVI y Room como única fuente de verdad.

*Herramientas e infraestructura*

- **[WalStream](https://github.com/IrvinSegura/WalStream)** (Java 25 y Netty): captura de cambios para PostgreSQL que decodifica el WAL a mano y entrega cada cambio exactamente una vez a Kafka, Redis Streams o webhooks, a unos 70 000 eventos por segundo. Matar el proceso nunca pierde un cambio: lo prueban reinicios con `kill -9` y caos de red con Toxiproxy.
- **[MigrationGuard](https://github.com/IrvinSegura/MigrationGuard)** (Python): detecta antes del deploy las migraciones de PostgreSQL que bloquean o reescriben tablas, con 17 reglas, una GitHub Action y la medición del bloqueo bajo carga. Más de 400 pruebas contra PostgreSQL 13 a 18.
- **[Price Monitor](https://github.com/IrvinSegura/PriceMonitor)** (Python, FastAPI y Playwright): avisa por Telegram solo cuando un descuento es real, comparando cada precio con su precio habitual de 60 días. Panel multiusuario, reportes en PDF y Excel y más de 550 pruebas.

Trabajo con **Java + Spring Boot**, **C# + ASP.NET Core**, **PHP + Laravel** y **Python + Flask y FastAPI** en el backend, con **React + TypeScript** en el frontend y con **Kotlin + Jetpack Compose** y **React Native + Expo** en móvil.

## Proyectos

Cada tarjeta muestra cómo está construido el proyecto por dentro.

<a href="https://github.com/IrvinSegura/PlataformaAtencionClientes">
  <img src="assets/project-support.svg" width="100%" alt="Plataforma de Atención al Cliente con IA: panel en React 19 y widget embebible de 10 KB, API REST en Java 25 con Spring Boot 4 como monolito modular con RAG y Claude, base de datos PostgreSQL con pgvector, todo en Docker; búsqueda híbrida con citas, traspaso a humano, cinco canales, Row-Level Security, cobro por consumo con Stripe y más de 700 pruebas" />
</a>
<p align="center"><a href="https://github.com/IrvinSegura/PlataformaAtencionClientes"><b>Ver repositorio · Spring Boot + React + Claude</b></a></p>

<details>
<summary><b>Ver capturas de la plataforma (8)</b></summary>
<br>

| | |
| --- | --- |
| ![Widget respondiendo con la cita a su fuente](https://raw.githubusercontent.com/IrvinSegura/PlataformaAtencionClientes/main/docs/images/widget-answer.png) | ![El widget dice que no tiene información y ofrece una persona](https://raw.githubusercontent.com/IrvinSegura/PlataformaAtencionClientes/main/docs/images/widget-no-answer.png) |
| Respuesta con su fuente | Dice "no sé" en lugar de inventar |
| ![Bandeja de conversaciones: un agente tomó la conversación tras el traspaso](https://raw.githubusercontent.com/IrvinSegura/PlataformaAtencionClientes/main/docs/images/conversation-detail.png) | ![Playground con los fragmentos recuperados, modelo, tokens y costo](https://raw.githubusercontent.com/IrvinSegura/PlataformaAtencionClientes/main/docs/images/playground.png) |
| Bandeja en vivo y traspaso a humano | Playground |
| ![Base de conocimiento con la etapa de indexado de cada documento](https://raw.githubusercontent.com/IrvinSegura/PlataformaAtencionClientes/main/docs/images/knowledge.png) | ![Preguntas sin respuesta agrupadas](https://raw.githubusercontent.com/IrvinSegura/PlataformaAtencionClientes/main/docs/images/gaps.png) |
| Base de conocimiento | Preguntas sin respuesta |
| ![Conversaciones resueltas, traspasos y satisfacción por día](https://raw.githubusercontent.com/IrvinSegura/PlataformaAtencionClientes/main/docs/images/outcomes.png) | ![Panel en modo oscuro](https://raw.githubusercontent.com/IrvinSegura/PlataformaAtencionClientes/main/docs/images/dark-mode.png) |
| Resultados | Modo oscuro |

</details>

<a href="https://github.com/IrvinSegura/OptimizadorRutasReparto">
  <img src="assets/project-routes.svg" width="100%" alt="Optimizador de Rutas de Reparto: tres apps web en React 19 y TypeScript (panel del despachador, app del chofer que funciona sin señal y página de seguimiento de la tienda), API REST en Java 25 con Spring Boot 4 como monolito modular con Timefold Solver, base de datos PostgreSQL con PostGIS, todo en Docker; rutas con capacidad y horarios, seguimiento en vivo, Row-Level Security, benchmarks y pruebas de carga con k6" />
</a>
<p align="center"><a href="https://github.com/IrvinSegura/OptimizadorRutasReparto"><b>Ver repositorio · Spring Boot + Timefold + React</b></a></p>

<details>
<summary><b>Ver capturas del optimizador (8)</b></summary>
<br>

| | |
| --- | --- |
| ![Plan del día optimizado: 80 pedidos en 5 camiones sobre el mapa](https://raw.githubusercontent.com/IrvinSegura/OptimizadorRutasReparto/main/docs/images/plan-map.png) | ![Horario de cada camión con sus paradas](https://raw.githubusercontent.com/IrvinSegura/OptimizadorRutasReparto/main/docs/images/plan-schedule.png) |
| Plan optimizado con Timefold | Horario de las rutas |
| ![Inicio: rutas de hoy, paradas cerradas y efectivo cobrado](https://raw.githubusercontent.com/IrvinSegura/OptimizadorRutasReparto/main/docs/images/dashboard.png) | ![Monitoreo en vivo con cada camión en el mapa](https://raw.githubusercontent.com/IrvinSegura/OptimizadorRutasReparto/main/docs/images/live-monitoring.png) |
| Inicio del despachador | Monitoreo en vivo |
| <img src="https://raw.githubusercontent.com/IrvinSegura/OptimizadorRutasReparto/main/docs/images/driver-ready.png" alt="App del chofer lista para salir" width="260"> | <img src="https://raw.githubusercontent.com/IrvinSegura/OptimizadorRutasReparto/main/docs/images/driver-progress.png" alt="App del chofer a media jornada con la siguiente parada" width="260"> |
| App del chofer: lista para salir | App del chofer: en ruta |
| <img src="https://raw.githubusercontent.com/IrvinSegura/OptimizadorRutasReparto/main/docs/images/driver-map.png" alt="Mapa de la ruta guardado para verse sin señal" width="260"> | <img src="https://raw.githubusercontent.com/IrvinSegura/OptimizadorRutasReparto/main/docs/images/store-tracking.png" alt="Página de la tienda con la hora estimada y el camión en el mapa" width="260"> |
| Mapa sin señal | La tienda ve llegar su pedido |

</details>

<a href="https://github.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Back">
  <img src="assets/project-pos.svg" width="100%" alt="Sistema de Inventario y Facturación: cliente web en React y TypeScript, API REST en Java 21 con Spring Boot y JWT, base de datos PostgreSQL, todo en Docker; stock seguro ante concurrencia, cobros idempotentes, refresh tokens rotativos, 49 clases de prueba y CI/CD" />
</a>
<p align="center">
  <a href="https://github.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Back"><b>API · Java + Spring Boot</b></a>&nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Front"><b>Web · React + TypeScript</b></a>
</p>

<details>
<summary><b>Ver capturas del punto de venta (8)</b></summary>
<br>

| | |
| --- | --- |
| ![Panel con ventas, utilidad y stock bajo](https://raw.githubusercontent.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Front/main/docs/screenshots/dashboard.png) | ![Punto de venta](https://raw.githubusercontent.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Front/main/docs/screenshots/checkout.png) |
| Panel | Punto de venta |
| ![Cajas del día](https://raw.githubusercontent.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Front/main/docs/screenshots/cash-drawers-today.png) | ![Supervisión de vendedores](https://raw.githubusercontent.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Front/main/docs/screenshots/supervision.png) |
| Cajas del día (gerentes) | Supervisión |
| ![Ventas contra el periodo anterior](https://raw.githubusercontent.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Front/main/docs/screenshots/report-sales.png) | ![Corte de caja](https://raw.githubusercontent.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Front/main/docs/screenshots/report-cash-closing.png) |
| Ventas contra el periodo anterior | Corte de caja |
| ![Kardex de un producto](https://raw.githubusercontent.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Front/main/docs/screenshots/movements.png) | ![Panel en tema oscuro](https://raw.githubusercontent.com/IrvinSegura/Sistema-de-Inventario-y-Facturacion_Front/main/docs/screenshots/dashboard-dark.png) |
| Kardex | Tema oscuro |

</details>

<a href="https://github.com/IrvinSegura/BilleteraDigital-">
  <img src="assets/project-wallet.svg" width="100%" alt="Billetera Digital: cliente web en React 19 y TypeScript, API REST en Java 25 con Spring Boot 4 como monolito modular con OAuth2 y JWT RS256, base de datos PostgreSQL 17, todo en Docker; libro mayor de partida doble, transferencias idempotentes, doble factor TOTP, depósitos con Stripe, retiros por SPEI y bot de soporte" />
</a>
<p align="center">
  <a href="https://github.com/IrvinSegura/BilleteraDigital-"><b>API · Java + Spring Boot</b></a>&nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/IrvinSegura/BilleteraDigitalWeb"><b>Web · React + TypeScript</b></a>
</p>

<details>
<summary><b>Ver capturas de la billetera (8)</b></summary>
<br>

| | |
| --- | --- |
| ![Inicio del cliente: saldo, entradas y salidas, gráfica del saldo y actividad reciente](https://raw.githubusercontent.com/IrvinSegura/BilleteraDigitalWeb/main/docs/screenshots/customer-dashboard.png) | ![Una billetera: gráfica del saldo, movimientos y filtros](https://raw.githubusercontent.com/IrvinSegura/BilleteraDigitalWeb/main/docs/screenshots/customer-wallet.png) |
| Inicio del cliente | Una billetera y sus movimientos |
| ![Enviar dinero, paso de confirmación](https://raw.githubusercontent.com/IrvinSegura/BilleteraDigitalWeb/main/docs/screenshots/customer-send.png) | ![Estados de cuenta, eligiendo las fechas en un calendario](https://raw.githubusercontent.com/IrvinSegura/BilleteraDigitalWeb/main/docs/screenshots/customer-statements.png) |
| Envío: se revisa antes de salir | Estados de cuenta |
| ![Comprobante de un movimiento](https://raw.githubusercontent.com/IrvinSegura/BilleteraDigitalWeb/main/docs/screenshots/customer-receipt.png) | ![Un caso de soporte: las operaciones del cliente, lo escalado y el chat](https://raw.githubusercontent.com/IrvinSegura/BilleteraDigitalWeb/main/docs/screenshots/support-case.png) |
| Comprobante para imprimir o compartir | Un caso de soporte |
| ![Inicio de administración](https://raw.githubusercontent.com/IrvinSegura/BilleteraDigitalWeb/main/docs/screenshots/admin-home.png) | ![Libro mayor: las cuentas del sistema por moneda](https://raw.githubusercontent.com/IrvinSegura/BilleteraDigitalWeb/main/docs/screenshots/admin-ledger.png) |
| Administración | Libro mayor |

</details>

<a href="https://github.com/IrvinSegura/TaskBoard">
  <img src="assets/project-taskboard.svg" width="100%" alt="TaskBoard: Kanban en tiempo real con varios navegadores React conectados a un hub de SignalR en ASP.NET Core y .NET 10, con PostgreSQL y Redis como backplane; outbox transaccional, pruebas de arquitectura y Testcontainers" />
</a>
<p align="center"><a href="https://github.com/IrvinSegura/TaskBoard"><b>Ver repositorio · ASP.NET Core + React</b></a></p>

<details>
<summary><b>Ver capturas de TaskBoard (8)</b></summary>
<br>

| | |
| --- | --- |
| ![Tablero Kanban](https://raw.githubusercontent.com/IrvinSegura/TaskBoard/main/docs/screenshots/board.png) | ![Detalle de tarjeta con checklist, adjuntos y comentarios](https://raw.githubusercontent.com/IrvinSegura/TaskBoard/main/docs/screenshots/card-detail.png) |
| Tablero Kanban | Detalle de tarjeta |
| ![Mensajes: chat directo, de grupo y por tablero](https://raw.githubusercontent.com/IrvinSegura/TaskBoard/main/docs/screenshots/chat.png) | ![Inicio: resumen del día y actividad reciente](https://raw.githubusercontent.com/IrvinSegura/TaskBoard/main/docs/screenshots/dashboard.png) |
| Mensajes | Inicio |
| ![Calendario de fechas límite](https://raw.githubusercontent.com/IrvinSegura/TaskBoard/main/docs/screenshots/calendar.png) | ![Reportes exportables a PDF y Excel](https://raw.githubusercontent.com/IrvinSegura/TaskBoard/main/docs/screenshots/reports.png) |
| Calendario | Reportes |
| ![Lista del tablero, ordenable y exportable](https://raw.githubusercontent.com/IrvinSegura/TaskBoard/main/docs/screenshots/board-list.png) | ![Tablero en modo oscuro](https://raw.githubusercontent.com/IrvinSegura/TaskBoard/main/docs/screenshots/board-dark.png) |
| Vista de lista | Modo oscuro |

</details>

<a href="https://github.com/IrvinSegura/IRSO-BLOG">
  <img src="assets/project-blog.svg" width="100%" alt="IRSO-BLOG: blog con búsqueda, reacciones con emoji, guardados y reportes moderados; login con Google, Microsoft o Facebook hacia Laravel 13 con Jetstream, que da acceso según el rol: administrador, editor o usuario" />
</a>
<p align="center"><a href="https://github.com/IrvinSegura/IRSO-BLOG"><b>Ver repositorio · Laravel + Livewire</b></a></p>

<details>
<summary><b>Ver capturas del blog (10)</b></summary>
<br>

| | |
| --- | --- |
| ![Blog público](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/blog.png) | ![Inicio de sesión con Google, Microsoft o Facebook](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/login.png) |
| Blog público | Inicio de sesión social |
| ![Panel del administrador](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/admin-panel.png) | ![Estadísticas](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/admin-estadisticas.png) |
| Panel del administrador | Estadísticas |
| ![Crear publicación con vista previa en vivo](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/usuario-crear-publicacion.png) | ![Roles](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/admin-roles.png) |
| Crear publicación (vista previa en vivo) | Roles |
| ![Página 403 para un editor sin permiso](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/editor-403.png) | ![Blog en tema oscuro](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/blog-oscuro.png) |
| Permisos validados en el servidor | Tema oscuro |
| ![Página de una publicación con reacciones y comentarios](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/blog-publicacion.png) | ![Cola de moderación de reportes](https://raw.githubusercontent.com/IrvinSegura/IRSO-BLOG/main/docs/screenshots/admin-reportes.png) |
| Publicación con reacciones | Moderación de reportes |

</details>

## Otros proyectos

Más proyectos: cada repositorio tiene su código, capturas y cómo ejecutarlo.

<!-- Para agregar un proyecto: súmalo a PROJECTS en scripts/build_other_projects.py, ejecútalo y pega aquí la línea que imprime. -->
<img src="assets/other-projects-header.svg" width="100%" alt="Otros proyectos" />
<a href="https://github.com/IrvinSegura/Nexus"><img src="assets/other-nexus.svg" width="100%" alt="Nexus: App Android. Red social con feed offline, historias con música, círculos privados con código de invitación y mensajes directos entre miembros. Multi-módulo con Clean Architecture y MVI." /></a>
<a href="https://github.com/IrvinSegura/Registros-de-Creditos"><img src="assets/other-credits.svg" width="100%" alt="Gestión de Créditos: App web. Créditos con tabla de amortización, control de atrasos y reportes en Excel y PDF. Seguridad lista para producción y más del 90 % de cobertura de pruebas." /></a>
<a href="https://github.com/IrvinSegura/MigrationGuard"><img src="assets/other-migrationguard.svg" width="100%" alt="MigrationGuard: CLI de Python. Detecta antes del deploy las migraciones de PostgreSQL que bloquean o reescriben tablas: 17 reglas para SQL, Alembic y Flyway, GitHub Action y medición del bloqueo bajo carga." /></a>
<a href="https://github.com/IrvinSegura/PriceMonitor"><img src="assets/other-price-monitor.svg" width="100%" alt="Price Monitor: App web y bot. Sigue precios de cualquier tienda en línea y avisa por Telegram solo cuando un descuento es real: compara cada precio con su precio habitual de 60 días y detecta los descuentos falsos." /></a>
<a href="https://github.com/IrvinSegura/WalStream"><img src="assets/other-walstream.svg" width="100%" alt="WalStream: CDC en Java. Lee el WAL de PostgreSQL por replicación lógica y entrega cada cambio a Kafka, Redis Streams, webhooks o archivos sin perder ninguno, aunque el proceso muera: 70 000 eventos/s." /></a>
<a href="https://github.com/IrvinSegura/SmartPranty"><img src="assets/other-smart-pantry.svg" width="100%" alt="Smart Pantry: App móvil y web. Despensa compartida del hogar: captura la compra por ticket, voz o código de barras, avisa qué está por caducar y propone recetas que lo usan primero. Funciona sin conexión." /></a>

## Stack

<img src="assets/stack.svg" width="100%" alt="Frontend: React, TypeScript, Vite, Next.js, Tailwind CSS, shadcn/ui, TanStack Query, React Hook Form, Zod, Recharts, Chart.js, Livewire, Alpine.js, Bootstrap, MapLibre. Backend: Java 21 / 25, Spring Boot, Spring Security, Spring Modulith, Netty, Claude API, C#, ASP.NET Core, SignalR, PHP, Laravel, Python, Flask, FastAPI, Timefold, Pydantic, Typer. Móvil: Kotlin, Jetpack Compose, Android, Hilt, Room, Paging 3, Media3, Firebase, Supabase, React Native, Expo. Datos: PostgreSQL, MySQL, SQLite, Redis, JPA / Hibernate, EF Core, SQLAlchemy, Flyway, Alembic, pgvector, PostGIS, psycopg, pglast, Kafka. Calidad: Testcontainers, JUnit, ArchUnit, xUnit, NetArchTest, PHPUnit, Vitest, pytest, Playwright, GitHub Actions, k6, Ruff, mypy, JMH, Toxiproxy, Jest. Infraestructura y seguridad: Docker, Git, JWT, OAuth 2.0, APIs REST, OpenAPI, Render, Stripe, Caddy, uv, PyPI. Observabilidad: Prometheus, Grafana, OpenTelemetry, Sentry, Serilog, Micrometer" />

## Contacto

¿Tienes un proyecto, una vacante o una idea? Me encantará escucharte.

📧 **[irvin.segura.14@gmail.com](mailto:irvin.segura.14@gmail.com)**

[![Escríbeme](https://img.shields.io/badge/Escr%C3%ADbeme-0B1220?style=for-the-badge&logo=gmail&logoColor=38BDF8)](mailto:irvin.segura.14@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-IrvinSegura-0B1220?style=for-the-badge&logo=github&logoColor=38BDF8)](https://github.com/IrvinSegura)
