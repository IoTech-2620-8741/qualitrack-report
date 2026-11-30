## 6.2. Landing Page, Services & Applications Implementation

En esta sección se explica y evidencia el proceso de implementación, pruebas, documentación y despliegue de los
productos digitales de QualiTrack. Una vez definido el Product Backlog, el trabajo se organiza en sprints y, para cada
uno, se registran su planificación, el backlog con sus tareas, las evidencias de desarrollo, pruebas, ejecución,
documentación de servicios y despliegue, y los analíticos de colaboración del equipo.

### 6.2.1. Sprint 1

En esta sección se detalla el proceso de trabajo realizado por el equipo durante el primer sprint del proyecto
QualiTrack.

Este sprint se centra en la primera versión de los productos con los que interactúan directamente los usuarios: la
**Landing Page**, que presenta la propuesta de valor de QualiTrack a los visitantes, y la **Web Application (
frontend)**, que permite a responsables de calidad, personal operativo y auditores trabajar con la plataforma.

La Landing Page se publica en GitHub Pages y la Web Application en Firebase Hosting. La Web Application consume el
RESTful API de QualiTrack, desplegado en Microsoft Azure: el backend en Azure Container Apps, a partir de su imagen
Docker en Azure Container Registry, y la base de datos en Azure Database for MySQL.

#### 6.2.1.1. Sprint Planning 1

En la reunión de Sprint Planning (Schwaber & Sutherland, 2020) el equipo revisó el Product Backlog, acordó el objetivo del sprint y seleccionó las
User Stories de la Landing Page y de la Web Application que forman parte de su alcance. A continuación se presenta el
resumen de la reunión.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 71</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Sprint Planning 1</p>

<table>
<tr>
<td>Sprint #</td>
<td>Sprint 1</td>
</tr>
<tr>
<td colspan="2"><strong>Sprint Planning Background</strong></td>
</tr>
<tr>
<td>Date</td>
<td>2026-07-05</td>
</tr>
<tr>
<td>Time</td>
<td>04:00 PM (GMT-5)</td>
</tr>
<tr>
<td>Location</td>
<td>Modalidad remota mediante la plataforma Discord</td>
</tr>
<tr>
<td>Prepared By</td>
<td>Ruiz Madrid, Billy Jake</td>
</tr>
<tr>
<td>Attendees (to planning meeting)</td>
<td>Baca Camargo, Vitaly Arturo / Cutiri Agüero, Fabrizio Alexander / Guzmán Cabrejos, Yaku Mateo / Huapaya Galindo, Dyron / Lopez Roman, Franco Mauricio / Montes Ramos, Henry Jaredt / Ruiz Madrid, Billy Jake / Torres Apolinario, Giovany Smith / Quiroz Caceres, Adrian Alonso</td>
</tr>
<tr>
<td>Sprint 0 Review Summary</td>
<td>No aplica: es el primer sprint de implementación del proyecto.</td>
</tr>
<tr>
<td>Sprint 0 Retrospective Summary</td>
<td>No aplica: es el primer sprint de implementación del proyecto.</td>
</tr>
<tr>
<td colspan="2"><strong>Sprint Goal & User Stories</strong></td>
</tr>
<tr>
<td>Sprint 1 Goal</td>
<td>
<strong>Our focus is on</strong> giving visitors, quality managers of pharmaceutical laboratories and warehouses, clear information about the problem QualiTrack solves, how it works, its benefits, the team behind it and the subscription plans through the Landing Page; and on giving quality managers, operators and auditors the first deployed version of the Web Application to register their laboratory, environments and staff, control the raw material inventory, equipment and IoT devices, supervise environmental conditions, manage batch traceability and release, attend deviation alerts and generate reports.
<br><br>
<strong>We believe it delivers</strong> greater confidence to visitors when deciding to subscribe to QualiTrack, and centralized, traceable supervision of conditions, materials and batches to quality managers and operators, reducing manual records and late responses to deviations.
<br><br>
<strong>This will be confirmed when</strong> visitors navigate the Landing Page sections and reach the Web Application from its calls to action, and when users create their account, complete the initial setup (subscription and laboratory) and perform their main tasks in the deployed application (registering environments, raw materials and batches, checking telemetry, attending an alert and generating a report) without help from the development team.
</td>
</tr>
<tr>
<td>Sprint 1 Velocity</td>
<td>190</td>
</tr>
<tr>
<td>Sum of Story Points</td>
<td>190</td>
</tr>
</table>

#### 6.2.1.2. Aspect Leaders and Collaborators

Durante el Sprint 1 los aspectos de trabajo corresponden a la Landing Page y a los Bounded Contexts del core business de
QualiTrack implementados en la Web Application: Laboratory Management, Inventory Management, Equipment Management,
Tracking & Telemetry, Product Batch Management y Compliance & Alerting. Los contextos de soporte (Identity & Access
Management, Payments & Subscriptions, Reporting & Audit y Profile) se desarrollan de forma transversal por el equipo.

Con el fin de brindar claridad en la comunicación, se elaboró la siguiente matriz de liderazgo y colaboración (LACX).
Cada aspecto tiene uno o más líderes (L) responsables de sus tareas y el resto del equipo participa como colaborador (C)
en su implementación e integración con el RESTful API. Esta organización se refleja en la asignación de tareas del
Sprint Backlog.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 72</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Aspect Leaders and Collaborators del Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Team Member (Last Name, First Name) / GitHub User­name</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Aspect: Land­ing Page</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Aspect: Labor­atory Manage­ment</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Aspect: Inven­tory Manage­ment</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Aspect: Equip­ment Manage­ment</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Aspect: Track­ing &amp; Tele­metry</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Aspect: Prod­uct Batch Manage­ment</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Aspect: Compli­ance &amp; Alert­ing</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Baca Camargo, Vitaly Arturo<br>(Mr-Code-star)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Cutiri Agüero, Fabrizio Alexander<br>(Fabrizio​Cutiri)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Guzmán Cabrejos, Yaku Mateo<br>(yakumateo)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Huapaya Galindo, Dyron<br>(Maine​Ma)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Lopez Roman, Franco Mauricio<br>(Franco​Lopez00)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Montes Ramos, Henry Jaredt<br>(jahen17)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Ruiz Madrid, Billy Jake<br>(BJRM03)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Torres Apoli­nario, Giovany Smith<br>(giovanydevv)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Quiroz Caceres, Adrian Alonso<br>(Aqc1019)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
</tbody>
</table>

Donde:

- **L (Leader):** responsable principal del aspecto.
- **C (Collaborator):** miembro de apoyo en la implementación.

#### 6.2.1.3. Sprint Backlog 1

El objetivo del Sprint 1 es desplegar la primera versión de la Landing Page y de la Web Application de QualiTrack. Para
ello se seleccionaron 101 User Stories (190 Story Points): 11 de la Landing Page (17 Story Points) y 90 de la Web
Application (173 Story Points). Cada User Story se descompuso en tareas de implementación de la vista y de integración
con el RESTful API, asignadas según la matriz de liderazgo y colaboración. El seguimiento del sprint se realizó en Jira.

<p class="apa-label">Figura 321</p>
<p class="apa-title">User Stories del Sprint 1 en Jira</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/jira-sprint-1-board.jpg" alt="Sprint 1 en Jira" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia las 101 User Stories del sprint, filtradas por Sprint 1, con su prioridad y su estado Finalizado, con las que el equipo siguió el avance hacia el Sprint Goal.</p>

**Enlace público al
tablero:** [Sprint 1 - Jira](https://iotech-2620.atlassian.net/jira/software/projects/SCRUM/boards/1)

En total el sprint comprende 182 tareas y 561 horas estimadas. Al cierre del sprint, las 182 tareas se encuentran en
estado Done.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 73</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Sprint Backlog 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: fixed !important; font-size: 9pt;">
<colgroup><col style="width: 9%;"><col style="width: 14%;"><col style="width: 9%;"><col style="width: 13%;"><col style="width: 20%;"><col style="width: 11%;"><col style="width: 12%;"><col style="width: 12%;"></colgroup>
<thead>
<tr>
<th style="padding: 4px 5px;" colspan="8">Sprint # Sprint 1</th>
</tr>
<tr>
<th style="padding: 4px 5px;" colspan="2">User Story</th>
<th style="padding: 4px 5px;" colspan="6">Work-Item / Task</th>
</tr>
<tr>
<th style="padding: 4px 5px;">Id</th>
<th style="padding: 4px 5px;">Title</th>
<th style="padding: 4px 5px;">Id</th>
<th style="padding: 4px 5px;">Title</th>
<th style="padding: 4px 5px;">Description</th>
<th style="padding: 4px 5px;">Estimation (Hours)</th>
<th style="padding: 4px 5px;">Assigned To</th>
<th style="padding: 4px 5px;">Status (To-do / In-Process / To-Review / Done)</th>
</tr>
</thead>
<tbody>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Landing Page</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US01</td><td style="padding: 4px 5px;" rowspan="2">Conocer la propuesta de valor</td><td style="padding: 4px 5px;">T001</td><td style="padding: 4px 5px;">Maquetar la sección Home</td><td style="padding: 4px 5px;">Hero con el titular, la propuesta de valor, la imagen principal y el botón de llamada a la acción.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T002</td><td style="padding: 4px 5px;">Enlazar los CTA con la aplicación web desplegada</td><td style="padding: 4px 5px;">Apuntar los botones "Get started" del sitio al frontend publicado en Firebase Hosting.</td><td style="padding: 4px 5px;">1</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US02</td><td style="padding: 4px 5px;" rowspan="2">Conocer cómo funciona QualiTrack</td><td style="padding: 4px 5px;">T003</td><td style="padding: 4px 5px;">Implementar la sección Features en acordeón</td><td style="padding: 4px 5px;">Funcio­nalidades de monitoreo, alertas, trazabilidad y reportes en un acordeón con su descripción.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T004</td><td style="padding: 4px 5px;">Incrustar el video de funcio­nalidades</td><td style="padding: 4px 5px;">Video de YouTube junto al acordeón para explicar cómo funciona QualiTrack.</td><td style="padding: 4px 5px;">1</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US03</td><td style="padding: 4px 5px;" rowspan="2">Conocer los beneficios de QualiTrack</td><td style="padding: 4px 5px;">T005</td><td style="padding: 4px 5px;">Maquetar la sección Benefits</td><td style="padding: 4px 5px;">Tarjetas con los beneficios de supervisión, trazabilidad y cumplimiento BPM.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T006</td><td style="padding: 4px 5px;">Adaptar el sitio a pantallas móviles</td><td style="padding: 4px 5px;">Media queries para que las secciones se reorganicen en móvil, tablet y escritorio.</td><td style="padding: 4px 5px;">2</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US04</td><td style="padding: 4px 5px;" rowspan="2">Navegar por la información pública</td><td style="padding: 4px 5px;">T007</td><td style="padding: 4px 5px;">Implementar la barra de navegación</td><td style="padding: 4px 5px;">Navbar fija con anclas a Home, Features, Benefits, About Us y Plans.</td><td style="padding: 4px 5px;">2</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T008</td><td style="padding: 4px 5px;">Agregar atributos ARIA</td><td style="padding: 4px 5px;">Roles, aria-label y aria-expanded en la navegación, el acordeón, el selector de idioma y los botones.</td><td style="padding: 4px 5px;">2</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US05</td><td style="padding: 4px 5px;" rowspan="1">Conocer a IoTech</td><td style="padding: 4px 5px;">T009</td><td style="padding: 4px 5px;">Maquetar la sección About Us</td><td style="padding: 4px 5px;">Presentación de IoTech, su misión y el video del equipo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US06</td><td style="padding: 4px 5px;" rowspan="1">Conocer al equipo de QualiTrack</td><td style="padding: 4px 5px;">T010</td><td style="padding: 4px 5px;">Publicar los perfiles del equipo</td><td style="padding: 4px 5px;">Foto, nombre y descripción de los nueve integrantes, traducidos al inglés y al español.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US07</td><td style="padding: 4px 5px;" rowspan="1">Consultar testimonios</td><td style="padding: 4px 5px;">T011</td><td style="padding: 4px 5px;">Implementar la sección de testimonios</td><td style="padding: 4px 5px;">Sección que muestra solo testimonios reales aprobados, sin publicar testimonios ficticios.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US08</td><td style="padding: 4px 5px;" rowspan="2">Comparar planes de suscripción</td><td style="padding: 4px 5px;">T012</td><td style="padding: 4px 5px;">Maquetar la sección Plans</td><td style="padding: 4px 5px;">Plan Standard Lab y Enterprise con precio, periodicidad, caracte­rísticas y cambio mensual/​anual.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T013</td><td style="padding: 4px 5px;">Enlazar los planes con el registro de la aplicación web</td><td style="padding: 4px 5px;">El botón de cada plan lleva al registro del frontend desplegado.</td><td style="padding: 4px 5px;">1</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US09</td><td style="padding: 4px 5px;" rowspan="1">Solicitar información sobre QualiTrack</td><td style="padding: 4px 5px;">T014</td><td style="padding: 4px 5px;">Implementar el formulario de contacto</td><td style="padding: 4px 5px;">Formulario con validación de campos obligatorios y confirmación de envío.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US10</td><td style="padding: 4px 5px;" rowspan="2">Consultar el contenido en el idioma preferido</td><td style="padding: 4px 5px;">T015</td><td style="padding: 4px 5px;">Implementar el cambio de idioma</td><td style="padding: 4px 5px;">Selector EN/ES que reemplaza los textos marcados con data-i18n y recuerda la elección.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T016</td><td style="padding: 4px 5px;">Traducir el contenido del sitio</td><td style="padding: 4px 5px;">Archivos de traducción en.js y es.js para todas las secciones.</td><td style="padding: 4px 5px;">2</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US11</td><td style="padding: 4px 5px;" rowspan="1">Consultar documentos legales</td><td style="padding: 4px 5px;">T017</td><td style="padding: 4px 5px;">Crear las páginas legales</td><td style="padding: 4px 5px;">Páginas de Términos de Servicio y Política de Privacidad enlazadas desde el footer.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Identity &amp; Access Management</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US12</td><td style="padding: 4px 5px;" rowspan="2">Crear una cuenta</td><td style="padding: 4px 5px;">T018</td><td style="padding: 4px 5px;">Implementar el formulario de registro</td><td style="padding: 4px 5px;">Vista sign-up-form con validación de correo y de la política de contraseñas.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T019</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">IamStore y POST /​authenti­cation/​sign-up; manejo de correo o usuario ya registrados.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US13</td><td style="padding: 4px 5px;" rowspan="2">Iniciar sesión</td><td style="padding: 4px 5px;">T020</td><td style="padding: 4px 5px;">Implementar el formulario de inicio de sesión</td><td style="padding: 4px 5px;">Vista sign-in-form con mensajes de credenciales inválidas.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T021</td><td style="padding: 4px 5px;">Gestionar la sesión con JWT</td><td style="padding: 4px 5px;">Interceptor que envía el token y redirección según el siguiente paso de la confi­guración inicial.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US14</td><td style="padding: 4px 5px;" rowspan="2">Solicitar recuperación de contraseña</td><td style="padding: 4px 5px;">T022</td><td style="padding: 4px 5px;">Implementar la solicitud de recuperación</td><td style="padding: 4px 5px;">Paso de password-recovery que pide el usuario o el correo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T023</td><td style="padding: 4px 5px;">Integrar la solicitud con la API</td><td style="padding: 4px 5px;">POST /​authenti­cation/​password-recovery-requests y aviso de envío del código.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US15</td><td style="padding: 4px 5px;" rowspan="2">Restablecer la contraseña</td><td style="padding: 4px 5px;">T024</td><td style="padding: 4px 5px;">Implementar el restable­cimiento con código</td><td style="padding: 4px 5px;">Paso de password-recovery con el código de 6 dígitos y la nueva contraseña.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T025</td><td style="padding: 4px 5px;">Integrar el restable­cimiento con la API</td><td style="padding: 4px 5px;">POST /​authenti­cation/​password-resets y retorno al inicio de sesión.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US16</td><td style="padding: 4px 5px;" rowspan="1">Cerrar sesión</td><td style="padding: 4px 5px;">T026</td><td style="padding: 4px 5px;">Implementar el cierre de sesión</td><td style="padding: 4px 5px;">Acción en user-session-section que limpia la sesión y vuelve al inicio.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US17</td><td style="padding: 4px 5px;" rowspan="2">Cambiar mi contraseña</td><td style="padding: 4px 5px;">T027</td><td style="padding: 4px 5px;">Implementar el cambio de contraseña</td><td style="padding: 4px 5px;">Vista change-password-form, obligatoria con la contraseña temporal del personal.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T028</td><td style="padding: 4px 5px;">Integrar el cambio con la API</td><td style="padding: 4px 5px;">POST /​users/​me/​password-changes y actua­lización del estado de la sesión.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US18</td><td style="padding: 4px 5px;" rowspan="2">Actualizar el usuario y el correo de mi cuenta</td><td style="padding: 4px 5px;">T029</td><td style="padding: 4px 5px;">Implementar la edición de la cuenta</td><td style="padding: 4px 5px;">Formulario de usuario y correo que pide la contraseña actual.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T030</td><td style="padding: 4px 5px;">Integrar la cuenta con la API</td><td style="padding: 4px 5px;">PUT /users/me con manejo de usuario o correo ya usados.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US24</td><td style="padding: 4px 5px;" rowspan="2">Continuar hacia la contratación cuando no existe una suscripción activa</td><td style="padding: 4px 5px;">T031</td><td style="padding: 4px 5px;">Implementar el paso de contratación del onboarding</td><td style="padding: 4px 5px;">Vista onboarding que guía al responsable de calidad sin suscripción activa hacia los planes.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T032</td><td style="padding: 4px 5px;">Proteger las rutas operativas</td><td style="padding: 4px 5px;">Guard que consulta GET /​users/​me/​onboarding y redirige según nextStep.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US25</td><td style="padding: 4px 5px;" rowspan="2">Continuar hacia el registro de la instalación</td><td style="padding: 4px 5px;">T033</td><td style="padding: 4px 5px;">Implementar el paso de registro de la instalación</td><td style="padding: 4px 5px;">Paso del onboarding que lleva al registro del laboratorio o almacén.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T034</td><td style="padding: 4px 5px;">Integrar el paso con la API</td><td style="padding: 4px 5px;">Lectura de nextStep LABORATORY y continuación tras el registro.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US26</td><td style="padding: 4px 5px;" rowspan="2">Acceder a las funciones operativas con la confi­guración inicial completa</td><td style="padding: 4px 5px;">T035</td><td style="padding: 4px 5px;">Habilitar el acceso operativo</td><td style="padding: 4px 5px;">Acceso al panel y a los módulos solo con la confi­guración inicial completa (nextStep READY).</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T036</td><td style="padding: 4px 5px;">Manejar el error ONBOARDING_​REQUIRED</td><td style="padding: 4px 5px;">Redirección al paso pendiente cuando la API responde 403 ONBOARDING_​REQUIRED.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Payments &amp; Subscriptions</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US19</td><td style="padding: 4px 5px;" rowspan="1">Seleccionar un plan</td><td style="padding: 4px 5px;">T037</td><td style="padding: 4px 5px;">Implementar el catálogo de planes</td><td style="padding: 4px 5px;">Vista plan-list con planes mensuales y anuales, precio y límites de usuarios y equipos.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US20</td><td style="padding: 4px 5px;" rowspan="2">Completar el pago de la suscripción</td><td style="padding: 4px 5px;">T038</td><td style="padding: 4px 5px;">Implementar el pago con Stripe Checkout</td><td style="padding: 4px 5px;">Vista checkout que crea la sesión de pago y redirige a Stripe.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T039</td><td style="padding: 4px 5px;">Implementar el retorno del pago</td><td style="padding: 4px 5px;">Vistas payment-success y payment-cancel con la confirmación de la suscripción.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US21</td><td style="padding: 4px 5px;" rowspan="1">Consultar el estado de la suscripción</td><td style="padding: 4px 5px;">T040</td><td style="padding: 4px 5px;">Implementar el resumen de la suscripción</td><td style="padding: 4px 5px;">Vista billing-summary con plan, estado, ciclo y fin del periodo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US22</td><td style="padding: 4px 5px;" rowspan="1">Consultar el historial de pagos</td><td style="padding: 4px 5px;">T041</td><td style="padding: 4px 5px;">Implementar el historial de pagos</td><td style="padding: 4px 5px;">Tabla de pagos de la suscripción en billing-summary.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US23</td><td style="padding: 4px 5px;" rowspan="2">Cancelar la renovación de la suscripción</td><td style="padding: 4px 5px;">T042</td><td style="padding: 4px 5px;">Implementar la cancelación de la renovación</td><td style="padding: 4px 5px;">Diálogo de confirmación en billing-summary; el acceso se mantiene hasta el fin del periodo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T043</td><td style="padding: 4px 5px;">Integrar la cancelación con la API</td><td style="padding: 4px 5px;">POST /​subscriptions/​{id}/​cancellation-requests y actua­lización del estado.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Laboratory Management</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US27</td><td style="padding: 4px 5px;" rowspan="2">Registrar el laboratorio o almacén</td><td style="padding: 4px 5px;">T044</td><td style="padding: 4px 5px;">Implementar el registro del laboratorio</td><td style="padding: 4px 5px;">Vista lab-form con nombre, RUC, dirección, teléfono y regulaciones aplicables.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T045</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">POST /​laboratories y continuación del onboarding.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US28</td><td style="padding: 4px 5px;" rowspan="1">Consultar la información del laboratorio o almacén</td><td style="padding: 4px 5px;">T046</td><td style="padding: 4px 5px;">Implementar el perfil del laboratorio</td><td style="padding: 4px 5px;">Vista lab-profile con los datos y regulaciones del laboratorio.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US29</td><td style="padding: 4px 5px;" rowspan="2">Actualizar la información del laboratorio o almacén</td><td style="padding: 4px 5px;">T047</td><td style="padding: 4px 5px;">Implementar la edición del laboratorio</td><td style="padding: 4px 5px;">Modo de edición de lab-form con validaciones.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T048</td><td style="padding: 4px 5px;">Integrar la edición con la API</td><td style="padding: 4px 5px;">PUT /​laboratories/​{id}.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US30</td><td style="padding: 4px 5px;" rowspan="2">Registrar un ambiente</td><td style="padding: 4px 5px;">T049</td><td style="padding: 4px 5px;">Implementar el registro de ambientes</td><td style="padding: 4px 5px;">Vista environment-form con código, nombre y descripción.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T050</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">POST /​laboratories/​{id}/​environments.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US31</td><td style="padding: 4px 5px;" rowspan="2">Definir el uso de un ambiente</td><td style="padding: 4px 5px;">T051</td><td style="padding: 4px 5px;">Implementar la definición de uso</td><td style="padding: 4px 5px;">Selección de uso del ambiente: laboratorio, producción, almacén de materias primas o de producto.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T052</td><td style="padding: 4px 5px;">Integrar el uso con la API</td><td style="padding: 4px 5px;">POST .../​environments/​{id}/​usage-assignments.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US32</td><td style="padding: 4px 5px;" rowspan="1">Consultar los ambientes registrados</td><td style="padding: 4px 5px;">T053</td><td style="padding: 4px 5px;">Implementar la lista de ambientes</td><td style="padding: 4px 5px;">Vistas environment-list y environment-selector para filtrar los módulos por ambiente.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US33</td><td style="padding: 4px 5px;" rowspan="2">Actualizar un ambiente</td><td style="padding: 4px 5px;">T054</td><td style="padding: 4px 5px;">Implementar la edición de ambientes</td><td style="padding: 4px 5px;">Modo de edición de environment-form.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T055</td><td style="padding: 4px 5px;">Integrar la edición con la API</td><td style="padding: 4px 5px;">PUT .../​environments/​{id}.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US34</td><td style="padding: 4px 5px;" rowspan="2">Registrar personal</td><td style="padding: 4px 5px;">T056</td><td style="padding: 4px 5px;">Implementar el registro de personal</td><td style="padding: 4px 5px;">Vista staff-form para operarios y auditores con su cargo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T057</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">POST .../staff; credenciales enviadas por correo o mostradas una sola vez.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US35</td><td style="padding: 4px 5px;" rowspan="2">Consultar la actividad de un miembro del personal</td><td style="padding: 4px 5px;">T058</td><td style="padding: 4px 5px;">Implementar el detalle del personal</td><td style="padding: 4px 5px;">Vista staff-detail con datos del miembro.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T059</td><td style="padding: 4px 5px;">Mostrar la actividad del miembro</td><td style="padding: 4px 5px;">GET .../​staff/​{id}/​audit-logs con las acciones registradas.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US36</td><td style="padding: 4px 5px;" rowspan="2">Desactivar a un miembro del personal</td><td style="padding: 4px 5px;">T060</td><td style="padding: 4px 5px;">Implementar la desacti­vación</td><td style="padding: 4px 5px;">Acción con confirmación en staff-list y staff-detail.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T061</td><td style="padding: 4px 5px;">Integrar la desacti­vación con la API</td><td style="padding: 4px 5px;">POST .../​staff/​{id}/​deacti­vations.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Inventory Management</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US37</td><td style="padding: 4px 5px;" rowspan="2">Registrar una materia prima</td><td style="padding: 4px 5px;">T062</td><td style="padding: 4px 5px;">Implementar el registro de materias primas</td><td style="padding: 4px 5px;">Vista register-material con código, unidad y stock mínimo por ambiente.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T063</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">Inventory​Store y POST .../​environments/​{id}/​raw-materials.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US38</td><td style="padding: 4px 5px;" rowspan="1">Consultar materias primas</td><td style="padding: 4px 5px;">T064</td><td style="padding: 4px 5px;">Implementar el catálogo de materias primas</td><td style="padding: 4px 5px;">Vista inventory-catalogue con búsqueda y filtros.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US39</td><td style="padding: 4px 5px;" rowspan="2">Registrar un lote recibido de materia prima</td><td style="padding: 4px 5px;">T065</td><td style="padding: 4px 5px;">Implementar el registro de lotes recibidos</td><td style="padding: 4px 5px;">Formulario de recepción con proveedor, cantidad y vencimiento en inventory-detail.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T066</td><td style="padding: 4px 5px;">Integrar la recepción con la API</td><td style="padding: 4px 5px;">POST .../​raw-material-batches y actua­lización del stock.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US40</td><td style="padding: 4px 5px;" rowspan="1">Consultar lotes de materia prima</td><td style="padding: 4px 5px;">T067</td><td style="padding: 4px 5px;">Implementar la lista de lotes</td><td style="padding: 4px 5px;">Tabla de lotes con cantidades, estados y vencimientos en inventory-detail.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US41</td><td style="padding: 4px 5px;" rowspan="2">Revisar el estado de un lote de materia prima</td><td style="padding: 4px 5px;">T068</td><td style="padding: 4px 5px;">Implementar la revisión del lote</td><td style="padding: 4px 5px;">Acciones liberar, observar o rechazar con motivo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T069</td><td style="padding: 4px 5px;">Integrar la revisión con la API</td><td style="padding: 4px 5px;">Registro de la revisión y del movimiento REVIEW.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US42</td><td style="padding: 4px 5px;" rowspan="2">Consultar el stock utilizable</td><td style="padding: 4px 5px;">T070</td><td style="padding: 4px 5px;">Mostrar el stock utilizable</td><td style="padding: 4px 5px;">Resumen de stock utilizable y físico en inventory-detail.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T071</td><td style="padding: 4px 5px;">Calcular el stock por lote</td><td style="padding: 4px 5px;">Suma de lotes liberados no vencidos menos consumos.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US43</td><td style="padding: 4px 5px;" rowspan="2">Identificar materias primas con stock bajo</td><td style="padding: 4px 5px;">T072</td><td style="padding: 4px 5px;">Implementar el filtro de stock bajo</td><td style="padding: 4px 5px;">Filtro y marcador de materias primas bajo el mínimo en inventory-home.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T073</td><td style="padding: 4px 5px;">Mostrar el stock bajo en el panel</td><td style="padding: 4px 5px;">Tarjeta de materiales con stock bajo en el dashboard.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US44</td><td style="padding: 4px 5px;" rowspan="2">Identificar lotes próximos a vencer</td><td style="padding: 4px 5px;">T074</td><td style="padding: 4px 5px;">Implementar el aviso de lotes por vencer</td><td style="padding: 4px 5px;">Indicador de lotes próximos a vencer en inventory-home e inventory-detail.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T075</td><td style="padding: 4px 5px;">Ordenar los lotes por vencimiento</td><td style="padding: 4px 5px;">Orden y resaltado de los lotes más cercanos a vencer.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US45</td><td style="padding: 4px 5px;" rowspan="2">Asignar un lote de materia prima a un contenedor monitoreado</td><td style="padding: 4px 5px;">T076</td><td style="padding: 4px 5px;">Implementar la asignación a contenedor</td><td style="padding: 4px 5px;">Selección del monitor de contenedor del mismo ambiente de almacén de materias primas.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T077</td><td style="padding: 4px 5px;">Integrar la asignación con la API</td><td style="padding: 4px 5px;">Registro del alma­cenamiento y del movimiento STORAGE.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US46</td><td style="padding: 4px 5px;" rowspan="1">Consultar el contenedor de una materia prima</td><td style="padding: 4px 5px;">T078</td><td style="padding: 4px 5px;">Mostrar el contenedor del lote</td><td style="padding: 4px 5px;">Columna del contenedor asignado en la lista de lotes.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US47</td><td style="padding: 4px 5px;" rowspan="2">Consultar los movimientos de una materia prima</td><td style="padding: 4px 5px;">T079</td><td style="padding: 4px 5px;">Implementar el historial de movimientos</td><td style="padding: 4px 5px;">Tabla de movimientos RECEIPT, REVIEW, STORAGE y CONSUMPTION.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T080</td><td style="padding: 4px 5px;">Integrar los movimientos con la API</td><td style="padding: 4px 5px;">GET .../​raw-materials/​{id}/​movements.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Equipment Management</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US48</td><td style="padding: 4px 5px;" rowspan="2">Registrar un equipo</td><td style="padding: 4px 5px;">T081</td><td style="padding: 4px 5px;">Implementar el registro de equipos</td><td style="padding: 4px 5px;">Vista equipment-form con tipo, modelo y número de serie.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T082</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">Equipment​Store y POST /​laboratories/​{id}/​equipments.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US49</td><td style="padding: 4px 5px;" rowspan="1">Consultar equipos</td><td style="padding: 4px 5px;">T083</td><td style="padding: 4px 5px;">Implementar la lista de equipos</td><td style="padding: 4px 5px;">Vista equipment-list con búsqueda, estado y ambiente.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US50</td><td style="padding: 4px 5px;" rowspan="2">Asociar un equipo con un ambiente</td><td style="padding: 4px 5px;">T084</td><td style="padding: 4px 5px;">Asociar el equipo con un ambiente</td><td style="padding: 4px 5px;">Selección del ambiente en equipment-form.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T085</td><td style="padding: 4px 5px;">Integrar la ubicación con la API</td><td style="padding: 4px 5px;">Actua­lización del ambiente del equipo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US51</td><td style="padding: 4px 5px;" rowspan="2">Actualizar el estado operativo de un equipo</td><td style="padding: 4px 5px;">T086</td><td style="padding: 4px 5px;">Implementar el cambio de estado operativo</td><td style="padding: 4px 5px;">Acción en equipment-detail con motivo del cambio.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T087</td><td style="padding: 4px 5px;">Integrar el cambio con la API</td><td style="padding: 4px 5px;">POST .../​equipments/​{id}/​status-changes.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US52</td><td style="padding: 4px 5px;" rowspan="2">Registrar un mante­nimiento</td><td style="padding: 4px 5px;">T088</td><td style="padding: 4px 5px;">Implementar el registro de mante­nimiento</td><td style="padding: 4px 5px;">Vista maintenance-form con tipo, fecha y técnico.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T089</td><td style="padding: 4px 5px;">Integrar el mante­nimiento con la API</td><td style="padding: 4px 5px;">POST .../​maintenance-records.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US53</td><td style="padding: 4px 5px;" rowspan="1">Consultar el historial de mante­nimiento</td><td style="padding: 4px 5px;">T090</td><td style="padding: 4px 5px;">Implementar el historial de mante­nimiento</td><td style="padding: 4px 5px;">Pestaña de mante­nimientos en equipment-detail.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US54</td><td style="padding: 4px 5px;" rowspan="2">Registrar un dispositivo ambiental</td><td style="padding: 4px 5px;">T091</td><td style="padding: 4px 5px;">Implementar el registro del dispositivo ambiental</td><td style="padding: 4px 5px;">Vista device-form para un ENVI­RONMENTAL_​DEVICE con su identi­ficador externo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T092</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">Alta del dispositivo como equipo IoT.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US55</td><td style="padding: 4px 5px;" rowspan="2">Asociar un dispositivo ambiental con un ambiente</td><td style="padding: 4px 5px;">T093</td><td style="padding: 4px 5px;">Asociar el dispositivo ambiental</td><td style="padding: 4px 5px;">Un dispositivo ambiental por ambiente.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T094</td><td style="padding: 4px 5px;">Validar la asociación</td><td style="padding: 4px 5px;">Mensaje cuando el ambiente ya tiene dispositivo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US56</td><td style="padding: 4px 5px;" rowspan="2">Registrar un monitor de contenedor</td><td style="padding: 4px 5px;">T095</td><td style="padding: 4px 5px;">Implementar el registro del monitor de contenedor</td><td style="padding: 4px 5px;">Vista device-form para un CONTAINER_​MONITOR.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T096</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">Alta del monitor como equipo IoT.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US57</td><td style="padding: 4px 5px;" rowspan="2">Asociar un monitor de contenedor con un ambiente</td><td style="padding: 4px 5px;">T097</td><td style="padding: 4px 5px;">Asociar el monitor con un ambiente</td><td style="padding: 4px 5px;">Selección del ambiente del contenedor.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T098</td><td style="padding: 4px 5px;">Integrar la asociación con la API</td><td style="padding: 4px 5px;">Actua­lización del ambiente del monitor.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US59</td><td style="padding: 4px 5px;" rowspan="2">Configurar los parámetros BPM de un equipo</td><td style="padding: 4px 5px;">T099</td><td style="padding: 4px 5px;">Implementar los parámetros BPM</td><td style="padding: 4px 5px;">Vista bpm-config-form con rangos por parámetro.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T100</td><td style="padding: 4px 5px;">Integrar los parámetros con la API</td><td style="padding: 4px 5px;">PUT por parámetro de .../​bpm-configs.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Tracking &amp; Telemetry</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US58</td><td style="padding: 4px 5px;" rowspan="2">Consultar el estado de conexión de un dispositivo IoT</td><td style="padding: 4px 5px;">T101</td><td style="padding: 4px 5px;">Mostrar el estado de conexión</td><td style="padding: 4px 5px;">Insignia Conectado / Requiere revisión en equipos y telemetría.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T102</td><td style="padding: 4px 5px;">Integrar el estado con la API</td><td style="padding: 4px 5px;">GET .../​devices/​{id}/​telemetry-status.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US60</td><td style="padding: 4px 5px;" rowspan="2">Configurar el rango de calidad de aire de un ambiente</td><td style="padding: 4px 5px;">T103</td><td style="padding: 4px 5px;">Implementar el editor del perfil del ambiente</td><td style="padding: 4px 5px;">Vistas envi­ronmental-profiles y threshold-editor para calidad de aire.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T104</td><td style="padding: 4px 5px;">Integrar el perfil con la API</td><td style="padding: 4px 5px;">PUT .../​envi­ronmental-profile/​thresholds con versión del perfil.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US61</td><td style="padding: 4px 5px;" rowspan="2">Configurar rangos de temperatura y humedad de un contenedor</td><td style="padding: 4px 5px;">T105</td><td style="padding: 4px 5px;">Configurar temperatura y humedad del contenedor</td><td style="padding: 4px 5px;">Rangos normal y crítico en threshold-editor.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T106</td><td style="padding: 4px 5px;">Integrar los rangos con la API</td><td style="padding: 4px 5px;">PUT .../​container-monitors/​{id}/​envi­ronmental-profile/​thresholds.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US62</td><td style="padding: 4px 5px;" rowspan="2">Configurar el rango de luminosidad de un contenedor</td><td style="padding: 4px 5px;">T107</td><td style="padding: 4px 5px;">Configurar la luminosidad del contenedor</td><td style="padding: 4px 5px;">Rango normal y crítico de luminosidad.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T108</td><td style="padding: 4px 5px;">Validar los rangos</td><td style="padding: 4px 5px;">El rango crítico debe contener al normal.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US63</td><td style="padding: 4px 5px;" rowspan="2">Configurar una respuesta automática del contenedor</td><td style="padding: 4px 5px;">T109</td><td style="padding: 4px 5px;">Implementar el editor de reglas</td><td style="padding: 4px 5px;">Vista actuation-rules-editor: métrica, estado y acción (ventilación, enfriamiento, servo).</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T110</td><td style="padding: 4px 5px;">Integrar las reglas con la API</td><td style="padding: 4px 5px;">PUT .../​envi­ronmental-profile/​actuation-rules.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US64</td><td style="padding: 4px 5px;" rowspan="2">Consultar la calidad de aire de un ambiente</td><td style="padding: 4px 5px;">T111</td><td style="padding: 4px 5px;">Mostrar la calidad de aire</td><td style="padding: 4px 5px;">Lectura actual y estado en envi­ronmental-monitoring.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T112</td><td style="padding: 4px 5px;">Integrar las mediciones con la API</td><td style="padding: 4px 5px;">GET .../​environments/​{id}/​telemetry-measurements.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US65</td><td style="padding: 4px 5px;" rowspan="2">Consultar la detección de movimiento de un ambiente</td><td style="padding: 4px 5px;">T113</td><td style="padding: 4px 5px;">Mostrar la detección de movimiento</td><td style="padding: 4px 5px;">Eventos de movimiento del ambiente.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T114</td><td style="padding: 4px 5px;">Filtrar por métrica MOTION</td><td style="padding: 4px 5px;">Consulta de mediciones por métrica.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US67</td><td style="padding: 4px 5px;" rowspan="2">Consultar temperatura y humedad de un contenedor</td><td style="padding: 4px 5px;">T115</td><td style="padding: 4px 5px;">Mostrar temperatura y humedad del contenedor</td><td style="padding: 4px 5px;">Lecturas y estados con sus rangos.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T116</td><td style="padding: 4px 5px;">Integrar el contenedor con la API</td><td style="padding: 4px 5px;">GET .../​container-monitors/​{id}/​telemetry-measurements.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US68</td><td style="padding: 4px 5px;" rowspan="2">Consultar la luminosidad de un contenedor</td><td style="padding: 4px 5px;">T117</td><td style="padding: 4px 5px;">Mostrar la luminosidad del contenedor</td><td style="padding: 4px 5px;">Lectura y estado de luminosidad.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T118</td><td style="padding: 4px 5px;">Graficar la luminosidad</td><td style="padding: 4px 5px;">Serie de lecturas en el gráfico.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US69</td><td style="padding: 4px 5px;" rowspan="2">Consultar la acción automática de un contenedor</td><td style="padding: 4px 5px;">T119</td><td style="padding: 4px 5px;">Mostrar las acciones automáticas</td><td style="padding: 4px 5px;">Lista de acciones ejecutadas por el contenedor.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T120</td><td style="padding: 4px 5px;">Integrar las acciones con la API</td><td style="padding: 4px 5px;">GET .../​container-monitors/​{id}/​actuation-events.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US70</td><td style="padding: 4px 5px;" rowspan="2">Consultar la identi­ficación RFID de un contenedor</td><td style="padding: 4px 5px;">T121</td><td style="padding: 4px 5px;">Mostrar la identi­ficación RFID</td><td style="padding: 4px 5px;">Última etiqueta RFID leída por el contenedor.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T122</td><td style="padding: 4px 5px;">Integrar las lecturas RFID</td><td style="padding: 4px 5px;">Mediciones RFID_TAG del monitor.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US72</td><td style="padding: 4px 5px;" rowspan="2">Consultar el historial del dispositivo ambiental</td><td style="padding: 4px 5px;">T123</td><td style="padding: 4px 5px;">Implementar el historial del dispositivo ambiental</td><td style="padding: 4px 5px;">Vista telemetry-history con periodo de hasta 31 días.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T124</td><td style="padding: 4px 5px;">Graficar el historial</td><td style="padding: 4px 5px;">Serie temporal con los rangos del perfil.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US73</td><td style="padding: 4px 5px;" rowspan="2">Consultar el historial de un contenedor monitoreado</td><td style="padding: 4px 5px;">T125</td><td style="padding: 4px 5px;">Implementar el historial del contenedor</td><td style="padding: 4px 5px;">Historial por métrica del monitor de contenedor.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T126</td><td style="padding: 4px 5px;">Graficar el historial</td><td style="padding: 4px 5px;">Serie temporal con desviaciones resaltadas.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Product Batch Management</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US75</td><td style="padding: 4px 5px;" rowspan="2">Registrar un producto</td><td style="padding: 4px 5px;">T127</td><td style="padding: 4px 5px;">Implementar el registro de productos</td><td style="padding: 4px 5px;">Vista product-form por ambiente.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T128</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">BatchStore y POST .../​environments/​{id}/​products.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US76</td><td style="padding: 4px 5px;" rowspan="1">Consultar productos</td><td style="padding: 4px 5px;">T129</td><td style="padding: 4px 5px;">Implementar el catálogo de productos</td><td style="padding: 4px 5px;">Vistas product-catalog y product-detail.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US77</td><td style="padding: 4px 5px;" rowspan="2">Registrar un lote de producto</td><td style="padding: 4px 5px;">T130</td><td style="padding: 4px 5px;">Implementar el registro de lotes de producto</td><td style="padding: 4px 5px;">Vista batch-form con cantidad y fecha de inicio.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T131</td><td style="padding: 4px 5px;">Integrar el registro con la API</td><td style="padding: 4px 5px;">POST .../​products/​{id}/​batches.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US78</td><td style="padding: 4px 5px;" rowspan="1">Consultar un lote de producto</td><td style="padding: 4px 5px;">T132</td><td style="padding: 4px 5px;">Implementar el detalle del lote</td><td style="padding: 4px 5px;">Vistas batch-list y batch-detail.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US79</td><td style="padding: 4px 5px;" rowspan="2">Registrar el consumo de materia prima</td><td style="padding: 4px 5px;">T133</td><td style="padding: 4px 5px;">Implementar el registro de consumo</td><td style="padding: 4px 5px;">Vista raw-material-usage con selección de lotes utilizables.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T134</td><td style="padding: 4px 5px;">Integrar el consumo con la API</td><td style="padding: 4px 5px;">Descuento de stock e inicio del lote con el primer consumo.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US80</td><td style="padding: 4px 5px;" rowspan="2">Asociar un equipo con un lote de producto</td><td style="padding: 4px 5px;">T135</td><td style="padding: 4px 5px;">Asociar equipos con el lote</td><td style="padding: 4px 5px;">Sección de equipos en batch-participants.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T136</td><td style="padding: 4px 5px;">Integrar la asociación con la API</td><td style="padding: 4px 5px;">Registro de la parti­cipación del equipo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US81</td><td style="padding: 4px 5px;" rowspan="2">Asociar personal con un lote de producto</td><td style="padding: 4px 5px;">T137</td><td style="padding: 4px 5px;">Asociar personal con el lote</td><td style="padding: 4px 5px;">Sección de personal en batch-participants.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T138</td><td style="padding: 4px 5px;">Integrar la asociación con la API</td><td style="padding: 4px 5px;">Registro de la parti­cipación del personal.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US82</td><td style="padding: 4px 5px;" rowspan="2">Asignar un lote de producto a un contenedor monitoreado</td><td style="padding: 4px 5px;">T139</td><td style="padding: 4px 5px;">Implementar la asignación a contenedor</td><td style="padding: 4px 5px;">Vista batch-storage con contenedores de almacenes de producto.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T140</td><td style="padding: 4px 5px;">Integrar la asignación con la API</td><td style="padding: 4px 5px;">Registro del contenedor del lote.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US83</td><td style="padding: 4px 5px;" rowspan="1">Consultar el contenedor de un lote de producto</td><td style="padding: 4px 5px;">T141</td><td style="padding: 4px 5px;">Mostrar el contenedor del lote</td><td style="padding: 4px 5px;">Sección de alma­cenamiento en batch-detail.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US84</td><td style="padding: 4px 5px;" rowspan="2">Consultar la trazabilidad de un lote</td><td style="padding: 4px 5px;">T142</td><td style="padding: 4px 5px;">Implementar la trazabilidad</td><td style="padding: 4px 5px;">Vista batch-traceability con materias primas, equipos, personal y contenedor.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T143</td><td style="padding: 4px 5px;">Integrar la trazabilidad con la API</td><td style="padding: 4px 5px;">GET .../​batches/​{id}/​traceability.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US85</td><td style="padding: 4px 5px;" rowspan="2">Liberar un lote de producto</td><td style="padding: 4px 5px;">T144</td><td style="padding: 4px 5px;">Implementar la liberación</td><td style="padding: 4px 5px;">Vista batch-release-form con firma digital.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T145</td><td style="padding: 4px 5px;">Integrar la liberación con la API</td><td style="padding: 4px 5px;">POST .../​batches/​{id}/​releases y firma SHA-256.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US86</td><td style="padding: 4px 5px;" rowspan="2">Rechazar un lote de producto</td><td style="padding: 4px 5px;">T146</td><td style="padding: 4px 5px;">Implementar el rechazo</td><td style="padding: 4px 5px;">Vista batch-reject-form con motivo obligatorio.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T147</td><td style="padding: 4px 5px;">Integrar el rechazo con la API</td><td style="padding: 4px 5px;">POST .../​batches/​{id}/​rejections.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Compliance &amp; Alerting</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">US89</td><td style="padding: 4px 5px;" rowspan="1">Consultar alertas activas</td><td style="padding: 4px 5px;">T148</td><td style="padding: 4px 5px;">Implementar el panel de alertas</td><td style="padding: 4px 5px;">Vistas alert-dashboard y alert-table con filtros por estado.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US90</td><td style="padding: 4px 5px;" rowspan="2">Consultar el detalle de una alerta</td><td style="padding: 4px 5px;">T149</td><td style="padding: 4px 5px;">Implementar el detalle de la alerta</td><td style="padding: 4px 5px;">Vista deviation-detail con desviaciones, ambiente, dispositivo y acciones relacionadas.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T150</td><td style="padding: 4px 5px;">Integrar el detalle con la API</td><td style="padding: 4px 5px;">CaStore y GET /​deviation-alerts/​{id}.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US91</td><td style="padding: 4px 5px;" rowspan="2">Registrar que una alerta está siendo atendida</td><td style="padding: 4px 5px;">T151</td><td style="padding: 4px 5px;">Implementar la atención de la alerta</td><td style="padding: 4px 5px;">Acción "Atender" para operarios y responsables de calidad.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T152</td><td style="padding: 4px 5px;">Integrar la atención con la API</td><td style="padding: 4px 5px;">POST /​deviation-alerts/​{id}/​acknowledge­ments.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US92</td><td style="padding: 4px 5px;" rowspan="2">Resolver una alerta</td><td style="padding: 4px 5px;">T153</td><td style="padding: 4px 5px;">Implementar la resolución</td><td style="padding: 4px 5px;">Formulario con notas de resolución obligatorias.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T154</td><td style="padding: 4px 5px;">Integrar la resolución con la API</td><td style="padding: 4px 5px;">POST /​deviation-alerts/​{id}/​resolutions.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US93</td><td style="padding: 4px 5px;" rowspan="2">Identificar lotes afectados por una materia prima no utilizable</td><td style="padding: 4px 5px;">T155</td><td style="padding: 4px 5px;">Mostrar los lotes afectados</td><td style="padding: 4px 5px;">Lotes de producto que usaron una materia prima no utilizable en inventory-detail.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T156</td><td style="padding: 4px 5px;">Integrar los eventos de cumplimiento</td><td style="padding: 4px 5px;">Consulta de eventos de cumplimiento por lote.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US96</td><td style="padding: 4px 5px;" rowspan="2">Recibir avisos en la aplicación</td><td style="padding: 4px 5px;">T157</td><td style="padding: 4px 5px;">Implementar la campana de avisos</td><td style="padding: 4px 5px;">Vista notification-bell con contador de no leídos.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T158</td><td style="padding: 4px 5px;">Integrar los avisos con la API</td><td style="padding: 4px 5px;">Notification​Store, /​users/​me/​noti­fications y read-receipts.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US97</td><td style="padding: 4px 5px;" rowspan="2">Configurar mis preferencias de notificación</td><td style="padding: 4px 5px;">T159</td><td style="padding: 4px 5px;">Implementar las preferencias de notificación</td><td style="padding: 4px 5px;">Vista notification-preferences-form.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T160</td><td style="padding: 4px 5px;">Integrar las preferencias con la API</td><td style="padding: 4px 5px;">GET y PUT /​users/​me/​notification-preferences.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Reporting &amp; Audit</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US98</td><td style="padding: 4px 5px;" rowspan="2">Consultar el registro de auditoría</td><td style="padding: 4px 5px;">T161</td><td style="padding: 4px 5px;">Implementar el visor de auditoría</td><td style="padding: 4px 5px;">Vista audit-log-viewer por equipo, lote y personal.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T162</td><td style="padding: 4px 5px;">Integrar la auditoría con la API</td><td style="padding: 4px 5px;">RaStore y GET .../​audit-logs.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US99</td><td style="padding: 4px 5px;" rowspan="2">Consultar un resumen de mediciones ambientales</td><td style="padding: 4px 5px;">T163</td><td style="padding: 4px 5px;">Implementar el resumen de mediciones</td><td style="padding: 4px 5px;">Vista kpi-dashboard con mínimo, máximo y promedio por métrica.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T164</td><td style="padding: 4px 5px;">Integrar los indicadores con la API</td><td style="padding: 4px 5px;">GET .../​kpi-dashboards​?from​&amp;to.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US100</td><td style="padding: 4px 5px;" rowspan="2">Consultar indicadores de desviaciones</td><td style="padding: 4px 5px;">T165</td><td style="padding: 4px 5px;">Implementar el gráfico de desviaciones</td><td style="padding: 4px 5px;">Vista deviation-trend-chart con tiempo en rango.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T166</td><td style="padding: 4px 5px;">Integrar las tendencias con la API</td><td style="padding: 4px 5px;">GET .../​environments/​{id}/​deviation-trends.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US101</td><td style="padding: 4px 5px;" rowspan="2">Generar un reporte ambiental</td><td style="padding: 4px 5px;">T167</td><td style="padding: 4px 5px;">Implementar el reporte ambiental</td><td style="padding: 4px 5px;">Vista report-generator para el reporte ambiental por periodo.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T168</td><td style="padding: 4px 5px;">Descargar el reporte en PDF</td><td style="padding: 4px 5px;">POST .../reports y GET /​reports/​{id}/​content.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US102</td><td style="padding: 4px 5px;" rowspan="2">Generar un reporte de trazabilidad de lote</td><td style="padding: 4px 5px;">T169</td><td style="padding: 4px 5px;">Implementar el reporte de trazabilidad</td><td style="padding: 4px 5px;">Selección del lote en report-generator.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T170</td><td style="padding: 4px 5px;">Descargar el reporte en PDF</td><td style="padding: 4px 5px;">Generación y descarga del PDF del lote.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US103</td><td style="padding: 4px 5px;" rowspan="2">Generar un reporte de inventario</td><td style="padding: 4px 5px;">T171</td><td style="padding: 4px 5px;">Implementar el reporte de inventario</td><td style="padding: 4px 5px;">Reporte de todo el laboratorio o de un ambiente.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T172</td><td style="padding: 4px 5px;">Descargar el reporte en PDF</td><td style="padding: 4px 5px;">Generación y descarga del PDF.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US104</td><td style="padding: 4px 5px;" rowspan="2">Generar un reporte de mante­nimiento</td><td style="padding: 4px 5px;">T173</td><td style="padding: 4px 5px;">Implementar el reporte de mante­nimiento</td><td style="padding: 4px 5px;">Reporte de mante­nimientos por periodo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T174</td><td style="padding: 4px 5px;">Descargar el reporte en PDF</td><td style="padding: 4px 5px;">Generación y descarga del PDF.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US105</td><td style="padding: 4px 5px;" rowspan="2">Consultar el panel de control del laboratorio</td><td style="padding: 4px 5px;">T175</td><td style="padding: 4px 5px;">Implementar el panel de control</td><td style="padding: 4px 5px;">Vista dashboard con equipos, lotes en proceso, alertas abiertas, stock bajo, telemetría y suscripción.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T176</td><td style="padding: 4px 5px;">Integrar el panel con la API</td><td style="padding: 4px 5px;">Dashboard​Store que combina laboratorio, equipos, lotes, alertas, inventario y telemetría.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Profile</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US106</td><td style="padding: 4px 5px;" rowspan="2">Actualizar mis datos personales</td><td style="padding: 4px 5px;">T177</td><td style="padding: 4px 5px;">Implementar el perfil personal</td><td style="padding: 4px 5px;">Vista profile-page con nombre, DNI, teléfono y ubicación.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T178</td><td style="padding: 4px 5px;">Integrar el perfil con la API</td><td style="padding: 4px 5px;">ProfileStore y GET/PUT /​users/​me/​profile.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US107</td><td style="padding: 4px 5px;" rowspan="2">Actualizar mi foto de perfil</td><td style="padding: 4px 5px;">T179</td><td style="padding: 4px 5px;">Implementar la foto de perfil</td><td style="padding: 4px 5px;">Carga y retiro de foto JPG, PNG o WebP de hasta 2 MB.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T180</td><td style="padding: 4px 5px;">Integrar la foto con la API</td><td style="padding: 4px 5px;">PUT y DELETE /​users/​me/​profile/​photo.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US108</td><td style="padding: 4px 5px;" rowspan="2">Consultar el perfil de un miembro del personal</td><td style="padding: 4px 5px;">T181</td><td style="padding: 4px 5px;">Mostrar el perfil del personal</td><td style="padding: 4px 5px;">Datos y foto del miembro para el responsable de calidad.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">T182</td><td style="padding: 4px 5px;">Integrar el perfil con la API</td><td style="padding: 4px 5px;">GET .../​staff/​{id}/​profile.</td><td style="padding: 4px 5px;">3</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
</tbody>
</table>

#### 6.2.1.4. Development Evidence for Sprint Review

En este sprint se implementó la primera versión de la Landing Page y de la Web Application de QualiTrack.

- **Landing Page:** se implementaron las secciones Home, Features, Benefits, About Us (IoTech y el equipo), Plans y
  testimonios con la llamada final a la acción, la navegación entre secciones, el cambio de idioma entre inglés y
  español, el diseño adaptable a dispositivos móviles y las páginas de Términos de Servicio y Política de Privacidad.
- **Web Application:** se construyó la base de la aplicación con Angular y Angular Material (layout, barra de
  navegación, selector de idioma e internacionalización) y los módulos de cada Bounded Context: autenticación,
  recuperación de contraseña y configuración inicial; planes, pago y resumen de suscripción; laboratorio, ambientes y
  personal; inventario de materias primas por ambiente; equipos, mantenimiento y dispositivos IoT; perfiles ambientales,
  monitoreo e historial de telemetría; productos, lotes, consumos, trazabilidad, liberación y rechazo; alertas de
  desviación y avisos; indicadores, auditoría y reportes; perfil del usuario y panel de control. Al final del sprint se
  documentó con TSDoc el módulo de Compliance & Alerting y se inició la documentación de entidades del módulo de
  inventario.

Las siguientes tablas presentan los commits de implementación de cada repositorio, ordenados por fecha, junto con la
rama en la que se realizaron.

**Landing Page**
([IoTech-2620-8741/qualitrack-landing-page](https://github.com/IoTech-2620-8741/qualitrack-landing-page))

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 74</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de la Landing Page en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Repository</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Branch</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Id</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Message</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Message Body</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Committed on (Date)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dccc748</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): Add README.md with project overview, key features, subscription plans, technologies used, project structure, and team details</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a4eddf0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): Update team member details in README.md</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​previous-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">691a42d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(landing-page): Add initial landing page structure and content</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​previous-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9acff14</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(landing-page): Add privacy policy page with comprehensive data handling information</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​previous-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5e0fccc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(landing-page): Add Terms of Service page with comprehensive usage guidelines</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​previous-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2d20d07</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(landing-page): Add new images for team members and landing page visuals</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​previous-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">804c1dd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(landing-page): Implement language switching and interactive UI features</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​previous-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">aac283b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(translations): Add English and Spanish translations for landing page content</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​previous-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">807dfd4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(styles): Add comprehensive CSS styles for landing page layout and design</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​team-members</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">86f222c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(translations): Update team member descriptions in English and Spanish</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​team-members</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d262b10</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(images): Remove unused team member icons for optimization</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​team-members</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d54f84f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(images): Add new team member icons for enhanced representation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​team-members</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">83f6cbd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(team): Update team member profiles and add new members</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">hotfix/​landing-page-video</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e9212f6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(team): Add new team member Adrian Quiroz Cáceres to the profiles</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6eb30de</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(link): Update demo request link to the new URL</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">93d49fd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(link): Update plan links to the new URL</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">af3980c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(link): Update demo request link to the new URL</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4a37b08</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(copyright): Update copyright information from ClosedSource to IoTech</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8ed862c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(link): Update sign-up link to the new URL</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.0.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">baa57e3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): add version 1.0.0 section</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">hotfix/​landing-page-video</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4058b79</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(video): remove YouTube embed URL from features section</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">hotfix/​landing-page-video</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">969ed0d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(video): remove YouTube embed URL from About Us section</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">hotfix/​landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cc88589</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): replace ClosedSource with IoTech</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">hotfix/​landing-page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cb57105</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(legal): replace ClosedSource with IoTech in terms and policies</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
</tbody>
</table>

**Web Application** ([IoTech-2620-8741/qualitrack-web-app](https://github.com/IoTech-2620-8741/qualitrack-web-app))

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 75</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de la Web Application en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Repository</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Branch</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Id</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Message</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Message Body</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Committed on (Date)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">93772bd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(app): bootstrap routing providers and environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ec96fc5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore: initial commit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">311af67</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">style​(theme): configure application styles and Material theme</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ed7df87</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared): add entity contracts and API infrastructure</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8f92322</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(layout): add navigation toolbar and language switcher</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">da7f567</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared): add home about and fallback views</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8c6339d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(dashboard): summarize telemetry inventory and subscription data</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">77e3757</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(i18n): add English and Spanish translations</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6b3a889</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">style​(brand): add QualiTrack visual assets</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a444f58</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): define client domain models and commands</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">342ae19</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): integrate API clients and response assemblers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5f12de5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): manage reactive application state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b7069f1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): implement views forms and navigation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f399191</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(subscription): define client domain models and commands</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">44c6280</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(subscription): integrate API clients and response assemblers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2c2e506</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(subscription): manage reactive application state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">339b64a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(subscription): implement views forms and navigation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d6383c9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): define client domain models and commands</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bf034ff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): integrate API clients and response assemblers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ea65201</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): manage reactive application state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9a415d2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): implement views forms and navigation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b7b2694</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): define client domain models and commands</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5003d2f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): integrate API clients and response assemblers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">151a67d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): manage reactive application state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7a79c11</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): implement views forms and navigation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03532d8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): define client domain models and commands</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13e2c53</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): integrate API clients and response assemblers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5187168</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): manage reactive application state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c08ba8d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): implement views forms and navigation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0141d55</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ca): define client domain models and commands</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1a39110</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ca): integrate API clients and response assemblers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5fa3ebe</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ca): manage reactive application state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ec4ccec</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ca): implement views forms and navigation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f902471</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): define client domain models and commands</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2f8703a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): integrate API clients and response assemblers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2ed0760</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): manage reactive application state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2c799a8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): implement views forms and navigation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">851b212</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ra): define client domain models and commands</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">830bff1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ra): integrate API clients and response assemblers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">720f988</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ra): manage reactive application state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">da7ca89</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ra): implement views forms and navigation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">626de53</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(iam): verify onboarding guards and subscription mapping</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3a2740d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(inventory): verify batch consumption and material stock history</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6c8c5cf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(app): verify dashboard reporting alerts and telemetry state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">af47cdf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(e2e): cover onboarding and subscription catalog flows</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">486757a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(e2e): cover inventory movements and report generation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">37c1950</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(e2e): cover dashboard and responsive layouts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">730bd11</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(architecture): add frontend bounded context diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9f160f1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(fixtures): add local API sample data and tooling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8ba0003</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(setup): document frontend development and editor tooling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">039f606</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): define typed catalog and receipt contracts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">483cfb5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(inventory): map client contracts for the next integration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1d9b27f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(inventory): reserve remaining bounded context layers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d812a53</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(frontend): remove spec files after verification</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6c05daa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): connect catalogue receipts and movement history</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a5f5417</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(inventory): align models routes and environment paths</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5f61af1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add expandable sidebar navigation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2f84f9b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(inventory): separate material registration from catalogue</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">73e2052</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(inventory): document frontend classes and context integration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3bcebfd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(inventory): remove superseded foundation diagram</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory-environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">84be36d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): add environment models and API client</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Map the Laboratory environment contract (TS15-TS18): entity, usage values, commands, resources, assembler and endpoint client under /​laboratories/​{laboratory​Id}/​environments.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory-environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">266ff43</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(iam): expose the quality management role check</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Centralize the ROLE_​QA_​MANAGER/​ROLE_​ADMIN check in IamStore and reuse it from Inventory instead of duplicating it per bounded context.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory-environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a5805bd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): manage environments in the web app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List environments with an empty state (US32), register them with an optional usage (US30, US31), edit them (US33) and reassign the usage from the list. Changes are offered only …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-environment-raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">518ead6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): add environment selector and remembered environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Adds a reusable Material select of the laboratory environments and lets the environment store pick the environment to open by default: the last one used in this browser, otherwi…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-environment-raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">df526af</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): read raw material usages inside an environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Consumes GET /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​ raw-materials/​{raw​Material​Id}/​usages to trace which product batches used the lots of an inventory raw mat…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-environment-raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8549fcf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): scope raw materials and lots to environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Raw materials, lots, reviews, movements and legacy imports now use /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​… so the inventory is kept per environment (TS21-T…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">577a396</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(shared): share the operations page layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The inventory page stylesheet moves to shared/​presentation/​styles as operations-page.​css (class operations-page) so the product batch pages can use the same headings, tables, no…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eac465f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): remember the environment per feature</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory and production remember their own environment, so opening a production environment for products no longer changes the warehouse that the inventory opens by default.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6c17fce</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(laboratory): remove unrouted legacy raw material views</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The raw material list and form of Laboratory were no longer reachable (their routes redirect to /inventory) and the form called the write endpoint that only answered 410. The vi…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">99d7829</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): manage products and batches per environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The web app follows the nested Product Batch API: /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches. - products move from Laboratory to the …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f959dac</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(batch): document the environment-scoped frontend modules</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The Laboratory, Inventory and Product Batch frontend diagrams now show environments and the remembered environment per feature, the inventory kept per environment, products and …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">86351b3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(shared): place shared helpers by DDD layer</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">- The stock quantity rule (three decimals, whole counted units) is domain knowledge shared by Inventory and Product Batch: it now lives in shared/​domain/​model/​stock-unit.​ts, mir…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fb0b313</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): manage equipment and IoT devices per laboratory and environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Uses the nested API (TS31-TS40): equipment list with environment, type filter and IoT device type; registration of equipment (quality roles) and of ESP32 environmental devices a…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">415cb2e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): show only IoT devices and their connection status (TS41)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Telemetry views select among environmental devices and container monitors, and the dashboard reads the connection status from /​laboratories/​{laboratory​Id}/​environments/​{environm…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1f87478</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(equipment): document the equipment, IoT device and tracking frontend</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Updates the Equipment and Tracking frontend class diagrams and the overall frontend diagram: IoT device types, location per environment, status changes, nested maintenance, the …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ce36f24</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(equipment): align the equipment list with the operations pages</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The list now uses the shared operations page layout of inventory and batches: heading with actions, a summary of process equipment, IoT devices and equipment in maintenance or o…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13355de</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(i18n): name the translation files en.json and es.json</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Renames public/​i18n/​en_​US.​json and es_419.json to en.json and es.json and uses the en and es language codes in the translate configuration, the application bootstrap and the lan…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0f2d1ff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): staff accounts sign in with their own credentials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Public sign-up only creates quality manager accounts; operators and auditors use the account their quality manager creates. A staff account with a temporary password must change…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e2e71ea</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(staff): register operators and auditors and see what they did</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The staff form asks for the job title, the e-mail (their username) and whether the person is an operator or an auditor, and shows how the credentials were delivered: by e-mail, …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6b5136c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(staff): choose technicians and batch staff from the staff list</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The maintenance form picks the technician among the active operators of the laboratory (technician​Staff​Id) instead of a typed name; an operator can only choose themselves. In a …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03cc0e8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): read-only views for auditors and no subscription for staff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Auditors no longer see the forms that register or change records: status changes, maintenance and BPM limits of an equipment, new batches, raw material usage and participants, r…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bbe83df</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(staff): document staff accounts in the frontend diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">IAM (onboarding states, password change, role guards), Laboratory (staff access role, credentials delivery, staff detail), Equipment and Product Batch (staff pickers), RA (staff…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking-environmental-profiles</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f4c6f67</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): monitor environments and configure environmental profiles</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking now works per environment with the environmental device and the container monitors located in it: - Monitoring: latest reading per metric with its NORMAL/​WARNING/​CRITIC…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking-environmental-profiles</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7a8a98a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(tracking): document environmental monitoring and profiles in the frontend diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking frontend diagram with the environmental profiles, readings, actions and the three views; the dashboard is documented with its view-scoped store and the BPM note reflect…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f845485</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor: add the API paths of the reviewed routes</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Paths for alert acknowledgements and resolutions, report content and subscription cancellation requests; the equipment record paths now live under the laboratory; unused billing…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9aaab1b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(ca): acknowledge and resolve alerts as sub-resources</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Alerts and compliance events of an equipment are read under its laboratory; acknowledging and resolving post to /​acknowledgements and /resolutions without the user id, which the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4dbef42</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(ra): download reports after creating them and nest equipment records</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reports are created (201) and their PDF or CSV is then downloaded from /​reports/​{report​Id}/​content. The equipment log is exported from the environment where the equipment is loc…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">db7e5af</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(equipment): save BPM ranges per parameter</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The BPM form replaces the range of the parameter with PUT /​laboratories/​{laboratory​Id}/​equipments/​{equipment​Id}/​bpm-configs/​{parameter​Name} and receives the saved range; the unu…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">931a0bb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(subscription): cancel through a cancellation request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Billing summary cancels with POST /​subscriptions/​{subscription​Id}/​cancellation-requests and reads the active subscription from the filtered list of the laboratory.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f38c77e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(batch): read the legacy material history under the laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The usages of a raw material registered before Inventory are read from /​laboratories/​{laboratory​Id}/​raw-materials/​{legacy​Raw​Material​Id}/​usages.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">05b0bcc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: document the reviewed API routes in the frontend diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance, reporting, equipment, subscription, batch, inventory and laboratory diagrams show the new routes and requests without user ids; the message response is removed.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​navigation-consistency</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1255785</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(shared): use one naming convention in the sidebar</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The menu reads only nav.* labels instead of page titles, subtitles and buttons: English in Title Case and Spanish with an initial capital, the American spelling Catalog, section…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​navigation-consistency</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7cdc45b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared): lead the logo and name to home or to the dashboard</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Before signing in, the QualiTrack logo and name of the toolbar lead to the home page; once signed in, they lead to the dashboard, also from the application layout. The link has …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​navigation-consistency</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">320c116</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(shared): document the brand link and the menu labels</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The shared frontend diagram shows where the logo and name lead and the naming convention of the sidebar.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">47eb194</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor: keep the equipment record paths together</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">After Tracking, the API paths of the records of an equipment (BPM ranges, deviation trends and alerts, compliance events, audit logs and log reports) are listed together again, …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​navigation-consistency</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4292ff8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(shared): name the tracking menu entries with nav labels</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">With the Tracking views in develop, the sidebar names environmental monitoring, telemetry history and environmental profiles with nav.* labels in the same convention as the rest…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-assignments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e33589e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): open the history of a device from a link</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">/​tracking/​history accepts environment​Id and deviceId query parameters, used to show the conditions of the container where a lot or batch is stored.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-assignments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">539ee9e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): store raw material lots in monitored containers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The lots of a raw material show their container and, in raw material storage environments, operators and quality managers store them in an operational container monitor of the e…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-assignments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3db79f3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): store product batches in monitored containers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">New Storage tab in the batch detail: operators and quality managers store the batch in an operational container monitor of a product storage environment, grouped by environment,​…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-assignments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">97458c1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): add container assignments to the frontend diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory detail and store, batch storage tab and API, and the tracking history deep link.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​compliance-environment-alerts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0543bff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ca): list and attend the alerts of an environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Alerts are read per environment (US85, TS74) with their origin, variable, value and limit, deviations of the incident and return to normal. The Active Alerts and Alert History v…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​compliance-environment-alerts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c9c2658</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): add environment alerts to the frontend diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance store, API, alert table and views, and the dashboard alerts of the shared diagram.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​reporting-environment-indicators</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c766ac8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ra): indicator periods, environment trends and inventory report clients</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The KPI dashboard is requested for a period and an optional environment, deviation trends per environment with their time in range and deviations, the environmental report per e…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​reporting-environment-indicators</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f3813bf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ra): environmental summary, deviation indicators and inventory report views</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Environmental summary of the last 24 hours, 7 or 31 days for every environment or one; deviation indicators per device and variable of an environment with a chart of the reading…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​reporting-environment-indicators</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4a8f13d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(i18n): texts of the reporting indicators and reports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​reporting-environment-indicators</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">56a5d19</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): reporting frontend with indicators and inventory report</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​reporting-environment-indicators</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cc1c9cd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(ra): show the all environments option and hide the formula without readings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">mat-select shows no option for a null value, so “All environments” uses the value 0 in the environmental summary and the environmental and inventory reports; the summary explain…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​account-recovery-and-renewal-cancellation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">419698d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): account e-mail at sign-up and password recovery with a code</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The sign-up asks for the e-mail and explains a duplicated username or e-mail; the sign-in links to the recovery, a two-step view that requests the 6-digit code and sets the new …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​account-recovery-and-renewal-cancellation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">11830a6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(subscription): cancel the renewal from the billing summary</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Cancel renewal asks for confirmation and keeps the subscription with its access until the end of the period, shown as Active until with a notice (US23, TS11).</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​account-recovery-and-renewal-cancellation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f5b3dd7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(i18n): texts of the password recovery and the renewal cancellation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​account-recovery-and-renewal-cancellation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3ea0003</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): password recovery and renewal cancellation in the frontend</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The relations that used classes of the IAM diagram before their declaration no longer duplicate them.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​profile-and-notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0ff02bf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): change the username and e-mail of the account</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Iam​Store.​update​Account sends PUT /users/me with the current password and keeps the session with the token the platform issues again, since the token names the user.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​profile-and-notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f14b391</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(profile): add the profile page and the profile in the toolbar and staff detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">New Profile bounded context: the name in the toolbar shows the photo and full name and opens /profile, where each person edits the photo (JPG, PNG or WebP up to 2 MB), personal …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​profile-and-notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">96f22a3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ca): add the notification bell and e-mail a critical alert on demand</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The bell of the toolbar counts the unread notifications every 30 seconds and opens a panel over the current view with the latest ones; opening one marks it as read and shows the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​profile-and-notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">467c2b7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): profile, notification bell and account changes</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​mobile-toolbar-user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d329842</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(shared): keep the user in the toolbar on phones</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Up to 720px wide the brand of the toolbar is hidden so the photo, name and role of the user stay visible next to the sign-out button; up to 480px the language switcher drops its…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">05/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​mobile-toolbar-user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">453962a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): toolbar on narrow screens</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">05/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-domain-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4c864b2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document deviation alert entity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-domain-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9137203</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document notification entity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-domain-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b68f21e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): fix example indentation in compliance event and preference models</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">92f0461</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document alert assembler</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">691ccf8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document alert resources</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3d57843</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document alert api endpoint</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25092df</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document compliance event api endpoint</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">013dfe1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document notification assembler</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b2ea0e3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document notification resources</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e375ae2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document notification api endpoint</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dafda67</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document notification preference api endpoint</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b778287</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): fix resolve alert request documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-infrastructure-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2116dc6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): complete ca api facade documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-application-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7b3180c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document notification store</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-application-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9335ac5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document ca store</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-presentation-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cc1ee21</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document ca routes</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-presentation-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4558790</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document alert table</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-presentation-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">33d51ba</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document alert dashboard</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-presentation-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5663cb7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document alert history</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-presentation-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8e765d3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document deviation detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-presentation-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6923e29</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document notification bell</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​ca-presentation-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29e9b12</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(ca): document notification preferences form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">06/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fad621d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add inventory movement entity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8731e99</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add legacy material interface</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4837314</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add raw material entity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">429db31</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add raw material batch entity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2b9b510</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add recieve raw material batch command</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">62cd24d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add review raw material batch command interface</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f8f8639</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add save raw material command interface.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ab10d61</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add inventory movement resource and response interfaces</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bc30e45</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add inventory movement assembler</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e14e7eb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add legacy inventory response interface.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b061dcc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add save raw material request interface</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e9141d7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add raw material resource and response interfaces.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a1da7db</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add raw material assembler</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9b587b5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add raw material batch request interface</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">caed8fe</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add raw material batch response interface</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ae77176</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): add raw material batch assembler</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b1bd6e5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory-movement): add api endpoint for inventory movement</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">769c43e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(legacy-inventory): add api endpoint for legacy inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">591cd8b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(raw-material): add api endpoint for raw material</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">deebba8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(raw-material-batch): add api endpoint for raw material batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">109aeb1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory-api): implements api for inventory management.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fb7a33e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory-store): implements inventory store raw material management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ba52769</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT device state management and telemetry handling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">836e4a1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT actuation event management and traceability</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8169ac0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT device connectivity state management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3b7227f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT monitoring metric management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fb6bfe3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve environmental profile management and automation rules</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0f26f3e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT device connection data mapping</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e8b7f4e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT device telemetry response handling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0f574f9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT telemetry API integration management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2168ac8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT telemetry endpoint management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a51f8a4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT telemetry resource data management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1a31d2f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(profile): improve profile API endpoint integration management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">468355a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(profile): improve profile API facade operations</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">775fb19</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(profile): improve profile resource data mapping</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">53ce8f1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(profile): document profile resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fcc2bbd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(profile): document update profile request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e49ba29</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(profile): improve profile entity data model</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ec28c8c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(profile): improve profile update command workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">35f46bc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(profile): improve profile state management and photo handling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">acb590d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(profile): improve profile page personal data workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c0dcd54</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(profile): improve profile routing configuration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3085458</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve session state management and onboarding handling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">82ae3e6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT actuation rules configuration workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9c935ef</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve onboarding state resolution workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9fba06f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve account update command workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1fea386</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve IAM API integration management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">96968fc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve authentication interceptor request handling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3af49cf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve onboarding guards access workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">19234ff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve password recovery endpoint management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">215b6b1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve password recovery request data management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">aff8eb8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(iam): document password recovery resources</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6057507</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(iam): document update account request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a2fccab</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve onboarding view navigation workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">70c4692</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve user session section display management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">60aa9d5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve change password form validation workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ac651ae</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve sign-up request data management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">48c4f5a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve sign-in form password reset handling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28bd2bf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(iam): improve password recovery view workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​angular-configuration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">da13a74</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">build​(angular): raise initial bundle budget error limit to 1.2MB</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Production build failed because the initial bundle (1.06 MB) exceeded the 1 MB maximumError budget.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​iam-profile-tsdoc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f47ec51</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): add iam guard and dedupe guards in iam diagram</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0c70460</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve environmental threshold configuration workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b491394</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve environmental monitoring workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3170437</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve environmental profile management workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">20cb9a3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT telemetry history analysis workflow</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-production-configuration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">615a3df</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">build​(environment): point production api to azure container apps backend</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Replace the localhost server​Base​Path in the production environment with the deployed backend URL so the Firebase Hosting build can reach the API.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">de2eb55</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT telemetry domain data mapping</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​Trackingand​Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a86ec29</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): improve IoT device connectivity endpoint handling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f19dd08</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): documentation for BC laboratory/​aplication</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e45ce77</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): documentation for BC laboratory/​domain/​model</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dc11012</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): documentation for BC laboratory/​infrastructure first half</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e5e9dc3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): documentation for BC laboratory/​infrastructure second half</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b9eb2ae</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): documentation for BC laboratory/​presentation/​components and views for environment-form.​ts and environment-list.​ts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c6c9a4a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): documentation for BC laboratory/​presentation/​view</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​firebase-hosting-ci</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7bd7ac5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ci: deploy to Firebase Hosting on push to main</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7e902bd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation to Bpm​Parameter​Config entity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e7b74cf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation to Change​Equipment​Status​Command</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">768512a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation to Configure​Bpm​Command</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8e3fef0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation to Equipment entity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e162209</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for Equipment​Status and related constants</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f843e50</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation for Iot​Device​Type and IOT_​DEVICE_​TYPES</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">028f67f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation for Maintenance​Record entity and environment​Id property</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a403819</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation for Register​Equipment​Command interface</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d59508c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation for Register​Iot​Device​Command interface</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">037edc5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation for Register​Maintenance​Command interface</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7b710af</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): update TSDoc example formatting in Configure​Bpm​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">72e1730</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for Bpm​Config​Api​Endpoint methods</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">383f9c3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for BPM configuration methods</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">46c4317</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): improve TSDoc example formatting in bpm-config-response.​ts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ca9df8e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for equipment and device request interfaces</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3d02d62</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for EquipmentApi methods and endpoints</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6b0cb82</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for Equipment​Api​Endpoint methods</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">807351d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for equipment assembler methods</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e35912b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for Equipment​Resource and Equipments​Response interfaces</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7e9fa63</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for Register​Maintenance​Request interface</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f541b63</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for Maintenance​Api​Endpoint methods</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">844d2d4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for maintenance assembler methods</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eaf7fed</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): add TSDoc documentation to maintenance resource and response</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5e9054c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for Equipment​Store methods</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">develop</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8158b66</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): enhance TSDoc documentation for lazy loading functions in equipment routes</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">40f3c86</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch entity.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d9cf0fa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch request.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2339438</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch store.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">56c7f43</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch api.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7eb4faa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch api endpoint.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">afdd92f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch api assembler.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8f384b5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch detail view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4ee6d98</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch detail view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9b741d8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch form view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6af5263</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch home view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e61f5af</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch list view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6ce6b70</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch participants view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">35f0c8e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch redirect view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">81863d8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch reject form view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">98c94fb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch release form view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2d0f007</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch storage view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">afc244f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch traceability view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0830c4b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch catalog view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29332ee</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product detail view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">916c39a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product form view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8d96151</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add raw material usage view logic.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3d9ba12</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add raw material usage view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">05252c2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product form view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">367cfe4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product detail view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fb5f8f7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product catalog view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">89d2b28</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch traceability view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24cd12a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch storage view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2aae348</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch release form view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28cae7f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch reject form view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3243869</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch list view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8dd2097</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch participants view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b2646a9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch form view template.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9b4b756</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch routes.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c45225b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product store.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e7d3212</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add raw material consumption store.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1e88e4c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch participation entity.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fca3801</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch traceability entity.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">be62231</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add raw material usage entity.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">aae349c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add pharmaceutical product entity.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">703855d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add create batch command.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">058d928</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add create product command.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d900abe</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add reject batch command.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2e6c568</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add release batch command.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f2c80e4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add register raw material usage command.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9893009</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add batch response.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e97a39e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product response.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3dfcbea</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add raw material usage response.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9714321</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product request.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cc9a3f9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add raw material usage request.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c9da3d7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add raw material usage api endpoint.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">69a06b9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add raw material usage assembler.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">86c6fd5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product assembler.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">71b6291</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): add product api endpoint.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​app-metadata</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bead0ba</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(ui): correct application favicon</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​app-metadata</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5d4ad45</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(seo): add missing meta description</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Added a meta description for the QualiTrack platform.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​app-metadata</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5a5c357</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(i18n): add Spanish hero image description</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​app-metadata</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f9ae415</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(i18n): add English hero image description</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​app-metadata</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0859764</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix(a11y): localize home hero image alt text</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Updated image tag to use translation for alt text.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​app-metadata</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b070443</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">perf(home): define hero image dimensions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Updated image tag to include translation and attributes.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
</tbody>
</table>

---

#### 6.2.1.5. Testing Suite Evidence for Sprint Review

El alcance del Sprint 1 comprende la Landing Page y la Web Application. Para estos productos no se elaboró una suite de
pruebas automatizadas en este sprint: su verificación se realizó de forma manual en el navegador, recorriendo los
escenarios de los criterios de aceptación de cada User Story e inspeccionando las peticiones HTTP con las herramientas
de desarrollo del navegador.

Las funcionalidades de la Web Application consumen el RESTful API de QualiTrack, cuyos servicios cuentan con pruebas
automatizadas desarrolladas con JUnit 5 y Spring Boot Test en el
repositorio [IoTech-2620-8741/qualitrack-platform](https://github.com/IoTech-2620-8741/qualitrack-platform/tree/develop/src/test/java/com/iotech/qualitrack/platform).
La suite contiene 36 clases de prueba (17 de pruebas unitarias del dominio y 19 de pruebas de integración con el
contexto de Spring y la base de datos de prueba) y 164 métodos de prueba; como tres de ellos son parametrizados, Maven
ejecuta 172 casos de prueba con `mvn test`, todos aprobados en el workflow de integración continua. En este sprint no se
elaboraron pruebas de aceptación BDD con archivos `.feature`.

La siguiente tabla relaciona cada clase de prueba con el Bounded Context, los comportamientos que verifica y las User
Stories que soporta.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 76</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Clases de prueba del Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Clase de prueba</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Tipo</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Bounded Context</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Comportamientos verificados (métodos de prueba)</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">User Stories relacionadas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Account​Recovery​Domain​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">IAM</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">the code expires after fifteen minutes and is used once; five wrong codes revoke the recovery; a new code waits one minute and replaces the previous one; (+3 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US14, US15</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Account​Recovery​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">IAM / Payments &amp; Subscriptions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">sign up requires a unique email; the password is reset with the code sent to the email; the answer does not reveal which accounts exist; (+2 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US14, US15, US23</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Batch​Lifecycle​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Product Batch Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">the first raw material consumption starts a pending batch; closed batches are not started again</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US77, US79, US85, US86</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Batch​Report​Pdf​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reporting &amp; Audit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">empty deviations produce a short record without fabricated scores; included alerts produce counts charts and traceable details; excluded alerts are not leaked into summary or details; (+1 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US102</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance​Alerts​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance &amp; Alerting</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">an incident detected by tracking is one alert with its actions until it is resolved; deviations confirmed through the api open or join the alert of their device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US89, US90, US91, US92</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance​Scope​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance &amp; Alerting</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">matching numeric ids do not mix events from different resource types</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US89</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Container​Assignment​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory / Product Batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">raw material lots are stored in containers of their raw material storage environment; product batches are stored in containers of product storage environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US45, US46, US82, US83</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Environmental​Profile​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking &amp; Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a value is normal inside the normal range warning up to the critical limits and critical beyond; contradictory or incomplete limits are rejected; an environment only configures the metrics of its environmental device; (+3 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US60, US61, US62, US63</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Environment​Domain​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Laboratory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">registration normalizes code and starts without usage; registration rejects missing or oversized data; usage can change but not be reassigned to the same value; (+1 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US30, US31</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Environment​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Laboratory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">quality manager registers lists updates and classifies environments; environments of another laboratory are not available; laboratory operator can consult but not change environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US30, US31, US32, US33</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Environment​Inventory​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">quality manager registers raw materials and reviews their lots; low stock and near expiry filters identify materials and lots; raw materials are scoped to their environment and laboratory; (+2 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US37, US38, US39, US40</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Equipment​Domain​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Equipment Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">iot device is an equipment with type and identity; equipment is located only in environments of its laboratory; status change keeps the history and rejects the current status</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US48, US51</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Equipment​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Equipment Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">quality manager registers and lists equipment of the laboratory; equipment is located in an environment of the same laboratory; status changes are traceable and rejected when not allowed; (+3 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US48, US49, US50, US51, US52, US53, US54, US55, US56, US57</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory​Domain​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">receipt requires review and preserves received quantity after consumption; rejects overdraft without changing stock; rejects different units without conversion; (+12 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US39, US41, US42, US44</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory​Persistence​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">only quality reviewer in same laboratory can release; simultaneous retries record only one consumption; quarantine review consumption and affected batch history persist; (+6 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US37, US39, US42, US47</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Notification​Domain​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance &amp; Alerting</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">preferences decide which notices reach the bell and the email; a notification is read once and alert notices carry their severity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US96, US97</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Onboarding​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">IAM / Payments &amp; Subscriptions / Laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">account must pay then create laboratory and cannot create twice; expired and unverified subscriptions do not unlock the api; account cannot register in another laboratory or self assign administrator; (+11 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US12, US13, US24, US25, US26, US27</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Open​Api​Documentation​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Shared (documentación)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">groups every operation by the first segment after the api version</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Documentación OpenAPI</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Period​Report​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reporting &amp; Audit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">environmental pdf shows indicators alerts actions and method; inventory pdf shows stock lots expiration and containers; inventory csv has one column per value; (+5 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US101, US103, US104</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Product​Batch​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Product Batch Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">quality manager registers lists and reads products of an environment; product codes and names are unique in the laboratory only; only quality roles register products and other laboratories cannot read them; (+5 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US75, US76, US77, US78, US80, US81, US84</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Profile​And​Notification​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Profile / Compliance &amp; Alerting</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">each person keeps a profile that the quality manager sees in the staff list; a person changes the username and email of the account with the current password; the laboratory is notified of what others do with its alerts and batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US18, US96, US106, US107, US108</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Profile​Domain​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">personal data is validated and blank optional values are cleared; the profile tells when the name changed; only real images up to two megabytes are accepted as photos</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US106, US107</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Qualitrack​Platform​Application​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">context loads</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Arranque de la aplicación</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reporting​Indicators​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reporting &amp; Audit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">indicators summarize the readings of the period with time in range and deviations; the environmental report combines indicators alerts and actions of each environment; the inventory report lists raw materials lots and quantities; (+1 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US99, US100</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reporting​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reporting &amp; Audit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">empty repository produces no invented metric or health score; counts use only the requested laboratory records; time in range weighs each evaluated reading until the next one; (+4 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US98, US101</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Rest​Api​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Shared (convenciones REST)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">alerts are acknowledged and resolved as sub resources by the authenticated user; bpm parameter ranges are resources of the equipment identified by their name; created laboratories and users answer with their location</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Todas las US con API</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Staff​Account​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Laboratory Management / IAM</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">registered staff signs in with temporary credentials and must change the password; only quality managers register staff and emails are unique; staff cannot manage the subscription and auditors only consult; (+2 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US17, US34, US35, US36</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Staff​Credentials​Email​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Laboratory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">credentials are emailed to the staff member; a failed delivery leaves the temporary password for the quality manager</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US34</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Stock​Rollback​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a failed usage write rolls back the inventory consumption</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US79</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Stock​Unit​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">accepts unit aliases but never implicitly converts mass to volume; registration does not round stock or allow fractional countable units</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US37, US42</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Stripe​Webhook​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Payments &amp; Subscriptions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">unpaid checkout never grants access; paid checkout waits for active stripe subscription; active paid checkout persists subscription and payment without laboratory; (+4 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US20</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Subscription​Access​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Payments &amp; Subscriptions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">active future period allows access before laboratory creation; expired or unknown periods never grant access; cancelled or unpaid subscription does not grant access; (+3 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US21, US23, US24</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Subscription​Plan​Seed​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Payments &amp; Subscriptions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">startup creates the catalog plans only once; stored plans are not changed and a taken stripe price is not reused</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US19</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Subscription​Plan​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Payments &amp; Subscriptions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">preserves finite equipment allowances; represents unlimited equipment without an invented numeric limit; rejects negative equipment limits; (+2 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US19</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking &amp; Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a quality manager configures the air quality of an environment with its environmental device; a container monitor has thresholds and actuation rules that need them; readings are evaluated and the deviations of an incident share one alert; (+2 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US60, US61, US63, US64, US67, US69</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking​Query​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking &amp; Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">an action of the device also counts as communication; device requires review when silent for longer than the expected period</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US58</td>
</tr>
</tbody>
</table>

Ejecución de la suite de pruebas del backend:

<p class="apa-label">Figura 322</p>
<p class="apa-title">Ejecución de la suite de pruebas del backend en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/backend-test-suite.jpg" alt="Ejecución de la suite de pruebas del backend" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el workflow de integración continua que ejecuta con Maven las 172 pruebas unitarias y de integración del RESTful API, todas aprobadas (BUILD SUCCESS).</p>

Commits relacionados con las pruebas en este sprint:

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 77</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits relacionados con las pruebas del Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Repository</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Branch</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Id</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Message</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Message Body</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Committed on (Date)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">517e573</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(iam): verify onboarding and subscription access</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1b0a85a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(subscription): verify plans and Stripe webhook processing</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3744cde</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(inventory): verify stock units and transactional rollback</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">34d9ba9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(reporting): verify scoped reports PDFs and telemetry queries</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a6d62be</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(inventory): cover receipt eligibility and stock invariants</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">350a97e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): implement reviewed receipts and atomic stock consumption</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory-environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">49a3973</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(laboratory): cover environment rules and API</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Domain tests for code normalization and usage transitions; integration tests for TS15-TS18 status codes, tenant isolation and role restrictions.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-environment-raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f0915e0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared): return Location headers for created resources</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Add Response​Entity​Assembler.​to​Created​Response​Entity​From​Result so POST endpoints that create resources answer 201 Created with a Location header; apply it to environment registra…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-environment-raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1fece4d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): manage raw materials and lots per environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Raw materials belong to an environment and expose TS21-TS28 under /​api/​v1/​laboratories/​{laboratory​Id}/​environments/​{environment​Id}: raw-materials (stock​Status=LOW filter), stock…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-environment-raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ed7b47b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(inventory): cover environment inventory API</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integration tests for TS21-TS28 and TS79: status codes, Location header, stock and expiration filters, environment and laboratory isolation, and quality role restrictions.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">49e3f1b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(openapi): group operations by root resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Swagger UI now lists each operation under the first path segment after /api/v1 (Laboratories, Batches, Equipments…) through a shared OpenAPI customizer, so resources nested un…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e97e23b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): register pharmaceutical products per environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Pharmaceutical products move from Laboratory to Product Batch Management, which owns the product catalog according to the bounded context definition, and are now registered insi…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ca42723</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): manage product batches under their product</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Product batches are now addressed through /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches: - POST and GET for the batches of a product and…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">33e8ac1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): register raw material usages from the product batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">POST …/​products/​{product​Id}/​batches/​{batch​Id}/​raw-material-usages (TS65) asks Inventory Management to consume a released lot and returns the recorded usage with 201; retrying …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bc5fd6e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): record equipment and staff taking part in a batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">POST …/​batches/​{batch​Id}/​equipment-usages (TS66) associates an operational equipment of the laboratory and answers 409 when it is in maintenance, out of service or inactive (U…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">add2496</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(batch): reconstruct the traceability of a product batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">GET …/​products/​{product​Id}/​batches/​{batch​Id}/​traceability (TS70) returns in one response the batch and its product, the raw material lots it consumed with the environment wher…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">019f2da</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(batch): register the fixture environment without an ignored usage</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Environment registration does not take a usage (it is assigned through usage-assignments), so the production fixture no longer sends one.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a9cc765</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): manage equipment and IoT devices per laboratory and environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Implements US45-US54 (TS31-TS40) under /​api/​v1/​laboratories/​{laboratory​Id}: - equipments: register (quality roles, unique serial number), list and read. - devices/​environmental-…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0909fb5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): report whether an IoT device is communicating (TS41)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">GET /​api/​v1/​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​devices/​{device​Id}/​telemetry-status answers CONNECTED when the environmental device or container monitor sen…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0c1315c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(staff): sign-in accounts for the operators and auditors a quality manager registers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">- POST /​laboratories/​{laboratory​Id}/​staff (quality roles) registers an OPERATOR or AUDITOR and creates their IAM account: the e-mail is the username and a temporary password is …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">da82eea</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(staff): keep auditors out of operations and the laboratory profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Auditors only consult the records, so they cannot be chosen as the technician of a maintenance or take part in a batch (400). The staff reference shared with other contexts carr…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">861752a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(staff): link the credentials e-mail to the deployed web front</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The sign-in link of the credentials e-mail follows the web front URL (APPLICATION_​FRONTEND_​URL) unless QUALITRACK_​WEB_​SIGN_​IN_​URL is set. The prod profile points the front URL a…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking-environmental-profiles</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6c20e1f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): environmental profiles, readings and actuation events per environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking follows the Report (US56-US69, TS42-TS45, TS54-TS60): - Environmental​Profile: versioned air quality thresholds of an environment and temperature, humidity and luminosit…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking-environmental-profiles</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ccc13d6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover environmental profiles, readings and actuation events</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Domain tests for the threshold and profile rules and integration tests for the profile endpoints, reading evaluation and idempotency, deviation alerts only when the state worsen…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bbc3724</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(ra): create reports with 201 and nest equipment records under the laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Report generation answers 201 with the stored report and Location /​api/​v1/​reports/​{report​Id}; its PDF or CSV is downloaded from /​reports/​{report​Id}/​content (TS83, TS84, TS87). E…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1718793</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(subscription): request cancellations as a sub-resource and list subscriptions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">POST /​subscriptions/​{subscription​Id}/​cancellation-requests (TS11) replaces the PATCH, answers 201 with the subscription and 409 when it is not active, and records the authentica…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fe6b425</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test: cover the reviewed REST conventions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Alert acknowledgements and resolutions with 201, 409 and 405 for the removed PATCH, BPM ranges by parameter, Location of new laboratories and users, subscriptions as a filtered …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">84b1780</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): read deviation alerts from the laboratory equipment route</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The flat /​equipments/​{id}/​deviation-alerts route no longer exists; the tracking tests read the alerts of the monitors from /​laboratories/​{laboratory​Id}/​equipments/​{equipment​Id}/​…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-assignments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4b78e3d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test: cover container assignments of raw material lots and product batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Checks the storage area rules (404, 400, 409 for other environments, unknown monitors, monitors in maintenance and environments with another usage), idempotent reassignment, the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​compliance-environment-alerts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4105c6a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat(ca): one alert per incident of an environment or container</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Deviation alerts keep their laboratory, environment, origin (environment or container), measurements, number of deviations, return to normal and attention and resolution times. …</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​compliance-environment-alerts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27202ad</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test: cover the alerts of environments and containers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Correlated incidents from Tracking, related actions, return to normal, attention and resolution by operators, read-only auditors, tenant isolation, TS73 deviations through the A…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​reporting-environment-indicators</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">300a77f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(ra): cover environmental indicators and reports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Time in range, deviations and measurement summaries, the indicators and environmental, inventory and batch reports through the API, and the updated report documents.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​reporting-environment-indicators</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3ff7db0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(ra): integration tests of the reporting indicators and reports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Indicators of a laboratory and of an environment, environmental report per environment, inventory report and batch report with container and release through the REST API.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​account-recovery-and-renewal-cancellation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3265260</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test: account recovery, e-mail provider and renewal cancellation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Recovery codes (expiry, single use, attempts, resend interval), account e-mail rules, Resend request and SMTP fallback, the recovery and reset endpoints, unique e-mail at sign-u…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​profile-and-notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">429e549</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test: cover profiles, account changes and notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​subscription-plan-seed</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9d14dc0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(subscription): cover the subscription plan seed</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-in-progress</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">be46afe</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test(batch): cover the start of a batch with its first consumption</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">05/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​timezone-independent-tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7edc50f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test: compute today in Lima time so tests do not depend on the machine time zone</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tests sent Local​Date.now​() in the JVM zone to endpoints validated against the America/Lima clocks of equipment and inventory, so on a UTC machine between 00:00 and 05:00 UTC the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07/10/2026</td>
</tr>
</tbody>
</table>

---

#### 6.2.1.6. Execution Evidence for Sprint Review

En este sprint se publicó la primera versión de la Landing Page y de la Web Application. La Landing Page permite a los
visitantes conocer la propuesta de valor, el funcionamiento, los beneficios, el equipo y los planes de QualiTrack en
inglés o español. La Web Application permite al responsable de calidad crear su cuenta, contratar su plan y registrar su
laboratorio; y a todo el personal supervisar las condiciones ambientales, el inventario, los equipos, los lotes y las
alertas según su rol.

La revisión del sprint verificó que un visitante pueda recorrer la Landing Page, comprender la propuesta de valor y
llegar a la Web Application desde sus llamadas a la acción; y que, dentro de la aplicación, cada rol complete sus flujos
principales con datos reales del laboratorio de demostración SENKA LAB, en inglés y en español.

- **Landing
  Page:** [https://iotech-2620-8741.github.io/qualitrack-landing-page/](https://iotech-2620-8741.github.io/qualitrack-landing-page/)
- **Web Application:** [https://qualitrack-iotech.web.app](https://qualitrack-iotech.web.app)
- **Video de Execution Evidence del Sprint 1:** [https://shorturl.at/gppVX](https://shorturl.at/gppVX)

**Landing Page**

<p class="apa-label">Figura 323</p>
<p class="apa-title">Encabezado y barra de navegación de la Landing Page</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-header.png" alt="Landing Page - Navigation bar" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia el acceso directo a las secciones Home, Features, Benefits, About Us y Plans, el selector de idioma y el botón que lleva a la Web Application.</p>

<p class="apa-label">Figura 324</p>
<p class="apa-title">Sección Home</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-home.png" alt="Landing Page - Home" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta pantalla valida la comunicación inicial de la propuesta de valor, The Future of Pharmaceutical Quality Management, y presenta en tarjetas lo que ofrece QualiTrack: monitoreo IoT en tiempo real, cumplimiento BPM automatizado y registros de auditoría inmutables.</p>

<p class="apa-label">Figura 325</p>
<p class="apa-title">Sección Features</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-features.png" alt="Landing Page - Features" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra en un acordeón las funcionalidades clave de la plataforma, como la integración de telemetría IoT, el motor de cumplimiento BPM, las alertas instantáneas de desviación y el panel de analítica y KPI.</p>

<p class="apa-label">Figura 326</p>
<p class="apa-title">Sección Benefits</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-benefits.png" alt="Landing Page - Benefits" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista presenta las ventajas de QualiTrack para la manufactura farmacéutica, como la reducción del tiempo de preparación de auditorías de DIGEMID y la eliminación de errores humanos en los registros críticos.</p>

<p class="apa-label">Figura 327</p>
<p class="apa-title">Sección About Us</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-about.png" alt="Landing Page - About Us" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia presenta la visión de QualiTrack de digitalizar la supervisión de los procesos de manufactura y el cumplimiento de las Buenas Prácticas de Manufactura exigidas por DIGEMID, sus pilares (integración IoT, trazabilidad inmutable y cumplimiento regulatorio) y los perfiles de los integrantes del equipo de IoTech.</p>

<p class="apa-label">Figura 328</p>
<p class="apa-title">Sección Plans</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-plans.png" alt="Landing Page - Plans" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista permite comparar los planes Standard Lab y Enterprise con su precio, periodicidad y características, alternando entre la modalidad mensual y anual.</p>

<p class="apa-label">Figura 329</p>
<p class="apa-title">Sección de testimonios y llamada final a la acción</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-testimonials.png" alt="Landing Page - Testimonials" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra las opiniones de responsables de calidad y producción sobre QualiTrack y el botón Get Started que lleva a la Web Application.</p>

<p class="apa-label">Figura 330</p>
<p class="apa-title">Footer de la Landing Page</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-footer.png" alt="Landing Page - Footer" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el cierre de la navegación con accesos a las secciones, los datos de contacto (correo, teléfono y ubicación) y los enlaces a los Términos de Servicio y la Política de Privacidad.</p>

<p class="apa-label">Figura 331</p>
<p class="apa-title">Páginas de Términos de Servicio y Política de Privacidad</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-legal.png" alt="Landing Page - Terms of Service and Privacy Policy" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia la información legal que el visitante puede consultar antes de contratar el servicio.</p>

<p class="apa-label">Figura 332</p>
<p class="apa-title">Landing Page en español en un dispositivo móvil</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/landing-es-mobile.png" alt="Landing Page - Spanish and mobile view" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia valida el cambio de idioma entre inglés y español y la adaptación del diseño a pantallas pequeñas en la portada, la sección de servicios y los planes.</p>

**Web Application**

*Acceso y configuración inicial*

<p class="apa-label">Figura 333</p>
<p class="apa-title">Inicio de sesión</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-sign-in.png" alt="Web Application - Sign In" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta pantalla valida el acceso del responsable de calidad, el personal operativo y los auditores con su usuario o correo, con mensajes claros cuando las credenciales no son válidas.</p>

<p class="apa-label">Figura 334</p>
<p class="apa-title">Registro de cuenta del responsable de calidad</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-sign-up.png" alt="Web Application - Sign Up" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los datos que se validan antes de crear la cuenta: usuario, correo único para recuperar la contraseña y contraseña con su confirmación.</p>

<p class="apa-label">Figura 335</p>
<p class="apa-title">Recuperación de contraseña</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-password-recovery.png" alt="Web Application - Password recovery" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia la solicitud con el usuario o el correo de la cuenta, a cuyo correo se envía un código de seis dígitos para restablecer la contraseña.</p>

<p class="apa-label">Figura 336</p>
<p class="apa-title">Selección del plan de suscripción</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-onboarding-plans.jpg" alt="Web Application - Plan selection" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los planes Standard Lab y Enterprise en modalidad mensual y anual, con sus cuentas de usuario y dispositivos conectados, que el responsable de calidad elige antes de usar las funciones operativas.</p>

*Panel de control*

<p class="apa-label">Figura 337</p>
<p class="apa-title">Panel de control del laboratorio</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-dashboard.jpg" alt="Web Application - Dashboard" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia reúne en una sola vista los equipos operativos, los lotes en proceso, las alertas abiertas, las materias primas con stock bajo, la telemetría reciente y el estado de la suscripción.</p>

*Laboratorio, ambientes y personal*

<p class="apa-label">Figura 338</p>
<p class="apa-title">Perfil del laboratorio</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-lab-profile.jpg" alt="Web Application - Laboratory profile" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista muestra los datos registrados de la instalación y permite actualizarlos.</p>

<p class="apa-label">Figura 339</p>
<p class="apa-title">Ambientes del laboratorio</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-environments.jpg" alt="Web Application - Environments" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el registro de ambientes y la definición de su uso (laboratorio, producción, almacén de materias primas o de producto), que determina qué se puede almacenar en cada uno.</p>

<p class="apa-label">Figura 340</p>
<p class="apa-title">Personal del laboratorio</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-staff.jpg" alt="Web Application - Staff" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta pantalla muestra el registro de operarios y auditores, su cargo, su estado y la consulta de su actividad registrada.</p>

*Inventario de materias primas*

<p class="apa-label">Figura 341</p>
<p class="apa-title">Catálogo de materias primas por ambiente</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-inventory-catalogue.jpg" alt="Web Application - Raw materials" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia el stock utilizable y físico de cada material y resalta los que están por debajo del stock mínimo.</p>

<p class="apa-label">Figura 342</p>
<p class="apa-title">Detalle de una materia prima</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-inventory-detail.jpg" alt="Web Application - Raw material detail" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra sus lotes recibidos con estado y vencimiento, su contenedor, el historial de movimientos y los lotes de producto que la consumieron.</p>

*Equipos y dispositivos IoT*

<p class="apa-label">Figura 343</p>
<p class="apa-title">Equipos y dispositivos IoT</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-equipment-list.jpg" alt="Web Application - Equipment" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta pantalla lista los equipos del laboratorio con su ambiente y estado operativo, e identifica los dispositivos ambientales y monitores de contenedor con su estado de conexión.</p>

<p class="apa-label">Figura 344</p>
<p class="apa-title">Detalle de un equipo</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-equipment-detail.jpg" alt="Web Application - Equipment detail" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia reúne sus datos generales, la reubicación entre ambientes, el registro de cambios de su estado operativo y su historial de mantenimiento con el técnico responsable.</p>

*Monitoreo ambiental*

<p class="apa-label">Figura 345</p>
<p class="apa-title">Monitoreo ambiental en tiempo real</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-telemetry-monitoring.jpg" alt="Web Application - Telemetry dashboard" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista muestra las lecturas actuales de calidad de aire, temperatura, humedad y luminosidad con su estado (normal, advertencia o crítico) frente a los rangos del perfil vigente.</p>

<p class="apa-label">Figura 346</p>
<p class="apa-title">Historial de telemetría</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-telemetry-history.jpg" alt="Web Application - Telemetry history" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia grafica las lecturas de un periodo de hasta 31 días junto con los rangos normal y crítico, resaltando las desviaciones.</p>

<p class="apa-label">Figura 347</p>
<p class="apa-title">Perfiles ambientales</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-environmental-profiles.jpg" alt="Web Application - Environmental profiles" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta pantalla evidencia la configuración versionada de los límites normal y crítico por ambiente y por contenedor, que clasifican cada lectura como normal, advertencia o crítica.</p>

*Productos y lotes*

<p class="apa-label">Figura 348</p>
<p class="apa-title">Catálogo de productos farmacéuticos por ambiente</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-products.jpg" alt="Web Application - Products" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista muestra los productos registrados que pueden fabricarse en el laboratorio.</p>

<p class="apa-label">Figura 349</p>
<p class="apa-title">Lotes de producción</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-batches.jpg" alt="Web Application - Production batches" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia lista los lotes con su producto, cantidad y estado (pendiente, en proceso, liberado o rechazado).</p>

<p class="apa-label">Figura 350</p>
<p class="apa-title">Detalle de un lote en proceso</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-batch-detail.jpg" alt="Web Application - Batch detail" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta pantalla muestra el registro de consumos de materia prima desde un lote liberado de un ambiente, que descuenta el stock del inventario, y el historial de consumos del lote.</p>

<p class="apa-label">Figura 351</p>
<p class="apa-title">Trazabilidad de un lote liberado</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-batch-traceability.jpg" alt="Web Application - Batch traceability" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia reúne las materias primas con sus lotes de origen, los equipos, el personal, el contenedor donde se almacenó el producto y la decisión de calidad firmada con su hash SHA-256.</p>

<p class="apa-label">Figura 352</p>
<p class="apa-title">Liberación de un lote</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-batch-release.jpg" alt="Web Application - Batch release" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia que el responsable de calidad libera el lote con su fecha y sus notas de calidad, y que la liberación queda firmada con su usuario y ya no permite modificar el lote.</p>

*Alertas y avisos*

<p class="apa-label">Figura 353</p>
<p class="apa-title">Panel de alertas de desviación</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-alerts.jpg" alt="Web Application - Deviation alerts" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta pantalla muestra las alertas por estado y severidad, con el ambiente, el dispositivo y la cantidad de desviaciones de cada incidente.</p>

<p class="apa-label">Figura 354</p>
<p class="apa-title">Detalle de una alerta</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-alert-detail.jpg" alt="Web Application - Alert detail" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra la inspección técnica de la desviación, las acciones automáticas del contenedor y las acciones para atenderla y resolverla con notas.</p>

<p class="apa-label">Figura 355</p>
<p class="apa-title">Campana de avisos y preferencias de notificación</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-notifications.jpg" alt="Web Application - Notifications" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia los avisos de alertas y lotes con su contador de no leídos, y la elección de qué avisos llegan a la aplicación y al correo.</p>

*Indicadores, reportes y auditoría*

<p class="apa-label">Figura 356</p>
<p class="apa-title">Resumen ambiental</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-kpi-dashboard.jpg" alt="Web Application - Environmental summary" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta pantalla muestra, para el periodo elegido (24 horas, 7 o 31 días) y por ambiente, la cantidad de lecturas, el promedio, el mínimo, el máximo y la última lectura de cada variable de los dispositivos.</p>

<p class="apa-label">Figura 357</p>
<p class="apa-title">Generación de reportes</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-reports.jpg" alt="Web Application - Reports" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los reportes de lote, ambiental y de inventario en PDF, y la exportación del historial técnico y de mantenimiento de los equipos.</p>

<p class="apa-label">Figura 358</p>
<p class="apa-title">Registro de auditoría</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-audit-log.jpg" alt="Web Application - Audit log" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia quién realizó cada acción y cuándo, con filtros por equipo, lote y periodo.</p>

*Perfil y suscripción*

<p class="apa-label">Figura 359</p>
<p class="apa-title">Perfil del usuario</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-profile.jpg" alt="Web Application - Profile" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta pantalla muestra los datos personales y la foto de perfil, junto con la información de la cuenta (los datos de identidad y teléfono se ocultaron en la imagen).</p>

<p class="apa-label">Figura 360</p>
<p class="apa-title">Resumen de la suscripción</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-billing.jpg" alt="Web Application - Billing summary" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el plan vigente, el periodo de facturación, el historial de pagos y la opción de cancelar la renovación.</p>

<p class="apa-label">Figura 361</p>
<p class="apa-title">Interfaz en español</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/execution%20evidence/web-language-es.jpg" alt="Web Application - Spanish interface" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista valida la internacionalización de la Web Application en inglés y español con el selector de idioma.</p>

En conjunto, estas evidencias muestran que el Sprint 1 entregó una Landing Page navegable y bilingüe que comunica la
propuesta de valor de QualiTrack, y una Web Application desplegada e integrada con el RESTful API que cubre el ciclo
completo del laboratorio: configuración inicial, inventario, equipos y dispositivos IoT, monitoreo ambiental,
trazabilidad y liberación de lotes, atención de alertas y generación de reportes.

#### 6.2.1.7. Services Documentation Evidence for Sprint Review

La Web Application del Sprint 1 consume el RESTful API de QualiTrack, desarrollado con Spring Boot y documentado con
OpenAPI mediante Swagger UI. La documentación agrupa las operaciones por recurso raíz y describe, para cada una, su
propósito, parámetros, cuerpo de la petición y posibles respuestas, incluidos los errores con la estructura
`ErrorResource {code, message, details}`. Todas las rutas comienzan con `/api/v1` y, salvo las de autenticación,
requieren el encabezado `Authorization: Bearer <JWT>`.

- **Documentación desplegada (Swagger
  UI):** [Qualitrack Swagger Documentation](https://iotech-qualitrack-api.wonderfulocean-c1f38f8b.chilecentral.azurecontainerapps.io/swagger-ui/index.html)
- **Documentación local:** `http://localhost:8080/swagger-ui/index.html` (especificación en `/v3/api-docs`)
- **Repositorio:** [IoTech-2620-8741/qualitrack-platform](https://github.com/IoTech-2620-8741/qualitrack-platform)

En total se documentan 124 operaciones. Las siguientes tablas las presentan por Bounded Context con su verbo HTTP, la
sintaxis de llamada, sus parámetros y los códigos de respuesta (con el recurso devuelto en las respuestas exitosas).

**IAM**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 78</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de IAM documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​authentication/​password-recovery-requests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Request a password recovery</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Password​Recovery​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">202 (Password​Recovery​Accepted), 400</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​authentication/​password-resets</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reset the password with the verification code</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Password​Reset​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Password​Reset​Completed), 400</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​authentication/​sign-in</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">User sign-in</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Sign​In​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​authentication/​sign-up</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">User sign-up</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Sign​Up​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /roles</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get roles</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Role​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /users</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get users</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (User​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​users/​{user​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get a user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">userId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (User​Resource), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​users/​{user​Id}/​roles/​{role​Name}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Assign a role to a user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">userId (path), roleName (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (User​Resource), 400, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /users/me</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the account of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (User​Resource), 401</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /users/me</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Update the username and the e-mail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Update​Account​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Authenticated​User​Resource), 400, 401, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​users/​me/​onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get current user’s onboarding state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (User​Onboarding​Resource), 401</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​users/​me/​password-changes</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Change the password</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Change​Password​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">204, 400, 401</td>
</tr>
</tbody>
</table>

**Payments & Subscriptions**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 79</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Payments & Subscriptions documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​subscriptions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the subscriptions of a laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), status (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Subscription​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​stripe/​webhooks</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Process Stripe webhook</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Stripe-Signature (query), body: string</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Stripe​Webhook​Resource)</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​subscription-checkout-sessions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Create subscription checkout session</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Create​Checkout​Session​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​subscription-plans</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get subscription plans</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Subscription​Plan​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​subscriptions/​{subscription​Id}/​cancellation-requests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Cancel the renewal of a subscription</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">subscription​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Subscription​Resource), 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​subscriptions/​{subscription​Id}/​payments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the payments of a subscription</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">subscription​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Subscription​Payment​Resource[])</td>
</tr>
</tbody>
</table>

**Laboratory Management**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 80</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Laboratory Management documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Create a new laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Create​Laboratory​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Laboratory​Response), 400, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get laboratory by ID</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Laboratory​Response), 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Update laboratory profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), body: Update​Laboratory​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Laboratory​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List the environments of a laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environment​Response[]), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register an environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), body: Create​Environment​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Environment​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get an environment of a laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environment​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Update an environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Update​Environment​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environment​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​usage-assignments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Assign the usage of an environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Assign​Environment​Usage​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Environment​Usage​Assignment​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​staff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List staff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Staff​Member​Response[]), 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​staff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a staff member</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), body: Register​Staff​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Registered​Staff​Response), 400, 403, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​staff/​{staff​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get a staff member</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), staffId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Staff​Member​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​staff/​{staff​Id}/​deactivations</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Deactivate a staff member</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), staffId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Staff​Member​Response), 403, 404, 409</td>
</tr>
</tbody>
</table>

**Inventory Management**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 81</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Inventory Management documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-material-batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List the raw material lots of an environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), expiration​Status (query, opcional), withinDays (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Batch​Response[]), 400, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-material-imports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Import a legacy raw material into the environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Import​Raw​Material​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Raw​Material​Response), 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List raw materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), stockStatus (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Response[]), 400, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a raw material</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Save​Raw​Material​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Raw​Material​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get a raw material</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Response), 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Update a raw material</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path), body: Save​Raw​Material​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Response), 400, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}/​batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List the lots of a raw material</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path), usable (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Batch​Response[]), 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}/​batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a received raw material lot</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path), body: Receive​Raw​Material​Batch​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Raw​Material​Batch​Response), 400, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}/​batches/​{raw​Material​Batch​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get a raw material lot</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path), raw​Material​Batch​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Batch​Response), 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}/​batches/​{raw​Material​Batch​Id}/​container-assignment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the container of a raw material lot</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path), raw​Material​Batch​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Batch​Container​Response), 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}/​batches/​{raw​Material​Batch​Id}/​container-assignment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Store a raw material lot in a container</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path), raw​Material​Batch​Id (path), body: Assign​Raw​Material​Batch​Container​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Batch​Container​Response), 400, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}/​batches/​{raw​Material​Batch​Id}/​reviews</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Review a raw material lot</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path), raw​Material​Batch​Id (path), body: Review​Raw​Material​Batch​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Raw​Material​Batch​Review​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}/​movements</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List the stock and review movements of a raw material</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Inventory​Movement​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}/​stock</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the usable stock of a raw material</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Stock​Response), 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​raw-materials/​{raw​Material​Id}/​usages</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List the product batches that used a raw material</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), raw​Material​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Usage​Response[]), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​inventory/​legacy-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Preview pre-Inventory records pending explicit import into an environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Legacy​Material​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;"></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), lowStock (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Response[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​raw-materials/​{legacy​Raw​Material​Id}/​usages</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get material consumption history</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), legacy​Raw​Material​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Raw​Material​Usage​Response[])</td>
</tr>
</tbody>
</table>

**Equipment Management**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 82</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Equipment Management documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​devices/​container-monitors</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), body: Register​Iot​Device​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Response), 400, 403, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​devices/​environmental-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register an environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), body: Register​Iot​Device​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Response), 400, 403, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​container-monitors</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Associate a container monitor with the environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Assign​Device​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Response), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​environmental-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Associate an environmental device with the environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Assign​Device​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​equipments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Associate an equipment with the environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Assign​Equipment​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​equipments/​{equipment​Id}/​maintenance-records</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List maintenance records</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), equipmentId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Maintenance​Record​Response[]), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​equipments/​{equipment​Id}/​maintenance-records</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a maintenance</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), equipmentId (path), body: Register​Maintenance​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Maintenance​Record​Response), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​equipments/​{equipment​Id}/​status-changes</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a status change</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), equipmentId (path), body: Change​Equipment​Status​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Status​Change​Response), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​equipments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Equipment​Response[]), 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​equipments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register an equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), body: Register​Equipment​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Response), 400, 403, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​equipments/​{equipment​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get an equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), equipmentId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Equipment​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​equipments/​{equipment​Id}/​bpm-configs</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the BPM parameter ranges of an equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), equipmentId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Bpm​Parameter​Config​Response[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​equipments/​{equipment​Id}/​bpm-configs/​{parameter​Name}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the range of a BPM parameter of an equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), equipmentId (path), parameter​Name (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Bpm​Parameter​Config​Response), 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}/​equipments/​{equipment​Id}/​bpm-configs/​{parameter​Name}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Configure the range of a BPM parameter of an equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), equipmentId (path), parameter​Name (path), body: Configure​Bpm​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Bpm​Parameter​Config​Response), 400, 403</td>
</tr>
</tbody>
</table>

**Tracking & Telemetry**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 83</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Tracking & Telemetry documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​container-monitors/​{device​Id}/​actuation-events</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the actions of the container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), deviceId (path), from (query, opcional), to (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Actuation​Event[]), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​container-monitors/​{device​Id}/​actuation-events</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Record an action of the container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), deviceId (path), body: Record​Actuation​Event​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Actuation​Event), 201 (Actuation​Event), 400, 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​container-monitors/​{device​Id}/​environmental-profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the environmental profile of the container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), deviceId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environmental​Profile), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​container-monitors/​{device​Id}/​environmental-profile/​actuation-rules</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Save the actuation rules of the container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), deviceId (path), body: Update​Actuation​Rules​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environmental​Profile), 400, 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​container-monitors/​{device​Id}/​environmental-profile/​thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Save the thresholds of the container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), deviceId (path), body: Update​Thresholds​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environmental​Profile), 400, 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​container-monitors/​{device​Id}/​telemetry-measurements</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the readings of the container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), deviceId (path), from (query, opcional), to (query, opcional), metric (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Measurement[]), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​container-monitors/​{device​Id}/​telemetry-measurements</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Record a reading of the container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), deviceId (path), body: Record​Measurement​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Measurement), 201 (Measurement), 400, 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​devices/​{device​Id}/​environmental-profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the profile the device applies</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), deviceId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environmental​Profile), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​devices/​{device​Id}/​telemetry-status</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the connection status of a device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), deviceId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Device​Telemetry​Status​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​environmental-profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the environmental profile of the environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environmental​Profile), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​environmental-profile/​thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Save the thresholds of the environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Update​Thresholds​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environmental​Profile), 400, 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​telemetry-measurements</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the readings of the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), from (query, opcional), to (query, opcional), metric (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Measurement[]), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​telemetry-measurements</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Record a reading of the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Record​Measurement​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Measurement), 201 (Measurement), 400, 403</td>
</tr>
</tbody>
</table>

**Product Batch Management**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 84</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Product Batch Management documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get laboratory batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Batch​Response[]), 400</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List products</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Pharmaceutical​Product​Response[]), 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a product</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Create​Product​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Pharmaceutical​Product​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get a product</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Pharmaceutical​Product​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">List product batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Batch​Response[]), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a product batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), body: Create​Batch​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Batch​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches/​{batch​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get a product batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), batchId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Batch​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches/​{batch​Id}/​container-assignment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the container of a product batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), batchId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Batch​Container​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches/​{batch​Id}/​container-assignment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Store a product batch in a container</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), batchId (path), body: Assign​Batch​Container​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Batch​Container​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches/​{batch​Id}/​equipment-usages</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register an equipment usage</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), batchId (path), body: Register​Equipment​Usage​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Usage​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches/​{batch​Id}/​raw-material-usages</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a raw material usage</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), batchId (path), body: Register​Raw​Material​Usage​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Raw​Material​Usage​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches/​{batch​Id}/​rejections</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reject a product batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), batchId (path), body: Reject​Batch​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Batch​Rejection​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches/​{batch​Id}/​releases</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Release a product batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), batchId (path), body: Release​Batch​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Batch​Release​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches/​{batch​Id}/​staff-participations</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a staff participation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), batchId (path), body: Register​Staff​Participation​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Staff​Participation​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​products/​{product​Id}/​batches/​{batch​Id}/​traceability</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the traceability of a batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), productId (path), batchId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Batch​Traceability​Response), 403, 404</td>
</tr>
</tbody>
</table>

**Compliance & Alerting**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 85</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Compliance & Alerting documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​batches/​{batch​Id}/​compliance-events</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the compliance events of a batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">batchId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Compliance​Event​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​deviation-alerts/​{alert​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get a deviation alert</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">alertId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Deviation​Alert​Detail​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​deviation-alerts/​{alert​Id}/​acknowledgements</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Acknowledge a deviation alert</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">alertId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Deviation​Alert​Response), 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​deviation-alerts/​{alert​Id}/​email-notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">E-mail a critical alert to the laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">alertId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Alert​Email​Notification), 403, 404, 409, 502</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​deviation-alerts/​{alert​Id}/​resolutions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Resolve a deviation alert</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">alertId (path), body: Resolve​Alert​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Deviation​Alert​Response), 400, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​deviation-alerts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the deviation alerts of an environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), status (query, opcional), severity (query, opcional), deviceId (query, opcional), active (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Deviation​Alert​Response[]), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​deviation-alerts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a deviation of an environment or container</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), body: Create​Deviation​Alert​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Deviation​Alert​Response), 201 (Deviation​Alert​Response), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​equipments/​{equipment​Id}/​compliance-events</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the compliance events of an equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), equipmentId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Compliance​Event​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​users/​me/​notification-preferences</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the notification preferences of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Notification​Preference​Resource)</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​users/​me/​notification-preferences</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Update the notification preferences of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Update​Notification​Preference​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Notification​Preference​Resource), 400</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​users/​me/​notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the notifications of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">unread (query, opcional), limit (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Notification[]), 400</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​users/​me/​notifications/​{notification​Id}/​read-receipts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mark a notification as read</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">notification​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Notification), 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​users/​me/​notifications/​read-receipts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mark every notification as read</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Notifications​Read)</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​users/​me/​notifications/​unread-count</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Count the unread notifications of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Unread​Notifications)</td>
</tr>
</tbody>
</table>

**Reporting & Audit**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 86</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Reporting & Audit documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​batches/​{batch​Id}/​audit-logs</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the audit log of a batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">batchId (path), dateFrom (query, opcional), dateTo (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Audit​Log​Entry​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​batches/​{batch​Id}/​reports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the reports of a batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">batchId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Audit​Report​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​batches/​{batch​Id}/​reports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Generate a batch traceability report</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">batchId (path), body: Generate​Batch​Report​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Audit​Report​Resource), 400, 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​compliance-reports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Generate the environmental report of a period</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), body: Generate​Compliance​Report​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Audit​Report​Resource), 400, 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​deviation-trends</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the deviation indicators of an environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), from (query, opcional), to (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Deviation​Trend​Response[]), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​equipments/​{equipment​Id}/​log-reports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Generate a log report of an equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), environment​Id (path), equipmentId (path), body: Export​Equipment​Log​Resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Audit​Report​Resource), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​equipments/​{equipment​Id}/​audit-logs</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the audit log of an equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), equipmentId (path), dateFrom (query, opcional), dateTo (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Audit​Log​Entry​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​inventory/​reports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Generate the inventory report</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), body: Generate​Inventory​Report​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Audit​Report​Resource), 400, 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​kpi-dashboards</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the indicators of the laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), from (query, opcional), to (query, opcional), environment​Id (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Kpi​Dashboard​Response), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​reports</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the reports generated in the laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Audit​Report​Resource[])</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​staff/​{staff​Id}/​audit-logs</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the activity of a staff member</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), staffId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Audit​Log​Entry​Resource[]), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​reports/​{report​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get audit report by ID</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">reportId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​reports/​{report​Id}/​content</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Download a stored report</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">reportId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200</td>
</tr>
</tbody>
</table>

**Profile**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 87</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Profile documentados en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Endpoint</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Acción</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Parámetros</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Respuestas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​staff/​{staff​Id}/​profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the profile of a staff member</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), staffId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Profile), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​staff/​{staff​Id}/​profile/​photo</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the photo of a staff member</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratoryId (path), staffId (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (string), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​users/​me/​profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the profile of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Profile), 401</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​users/​me/​profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Update the profile of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Update​Profile​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Profile), 400, 401</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​users/​me/​profile/​photo</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the photo of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (string), 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​users/​me/​profile/​photo</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Replace the photo of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: string</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Profile), 400, 413, 415</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>DELETE</strong> /​users/​me/​profile/​photo</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Remove the photo of the authenticated user</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">204, 401</td>
</tr>
</tbody>
</table>

**Ejemplos de interacción**

Inicio de sesión (`POST /api/v1/authentication/sign-in`):

```json
{
  "username": "qa.manager@senkalab.test",
  "password": "********"
}
```

Respuesta `200 OK` con el usuario autenticado y su token JWT, que se envía en las siguientes peticiones:

```json
{
  "id": 1,
  "username": "qa.manager@senkalab.test",
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "roles": [
    "ROLE_QA_MANAGER"
  ],
  "laboratoryId": 1,
  "passwordChangeRequired": false
}
```

Ambientes del laboratorio (`GET /api/v1/laboratories/1/environments`), respuesta `200 OK`:

```json
[
  {
    "id": 1,
    "laboratoryId": 1,
    "code": "ALM-MP",
    "name": "Almacén de materias primas",
    "description": "Recepción y almacenamiento de insumos",
    "usage": "RAW_MATERIAL_STORAGE",
    "usageAssignedBy": 1,
    "usageAssignedAt": "2026-10-05T14:10:00Z"
  }
]
```

Mediciones de un ambiente en un periodo
(`GET /api/v1/laboratories/1/environments/1/telemetry-measurements?from=2026-10-05T00:00:00.000Z&to=2026-10-06T00:00:00.000Z&metric=AIR_QUALITY`),
respuesta `200 OK` con el estado evaluado por el perfil ambiental vigente:

```json
[
  {
    "id": 2841,
    "deviceId": 1,
    "environmentId": 1,
    "metric": "AIR_QUALITY",
    "value": 945,
    "textValue": null,
    "unit": "ppm",
    "measuredAt": "2026-10-05T06:04:00Z",
    "state": "CRITICAL",
    "thresholdValue": 900,
    "profileVersion": 1
  }
]
```

Interacción con la documentación usando datos de muestra:

<p class="apa-label">Figura 362</p>
<p class="apa-title">Documentación del RESTful API en Swagger UI</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/services-documentation-evidence/swagger-ui-overview.png" alt="Swagger UI - QualiTrack API" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista muestra las operaciones agrupadas por recurso raíz, con su verbo HTTP, ruta y descripción.</p>

<p class="apa-label">Figura 363</p>
<p class="apa-title">Operación de inicio de sesión en Swagger UI</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/services-documentation-evidence/swagger-ui-sign-in.png" alt="Swagger UI - Sign In" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra su descripción, el cuerpo de la petición con el usuario y la contraseña, y la respuesta exitosa, que devuelve el usuario autenticado con su token JWT.</p>

<p class="apa-label">Figura 364</p>
<p class="apa-title">Consulta de mediciones de telemetría de un ambiente en Swagger UI</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/services-documentation-evidence/swagger-ui-telemetry.png" alt="Swagger UI - Telemetry Measurements" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los parámetros del laboratorio, el ambiente, el periodo y la métrica, y las respuestas documentadas con el estado de cada lectura y los errores posibles.</p>

Commits relacionados con la documentación de los servicios en este sprint:

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 88</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de Services Documentation Evidence for Sprint Review en el Sprint 1</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Repository</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Branch</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Id</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Message</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Commit Message Body</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Committed on (Date)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​foundation-onboarding</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f346796</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(architecture): add bounded context and database diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">12/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c5da809</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(inventory): document domain boundaries and rollout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4ef1328</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(inventory): document backend classes and database relationships</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-domain-foundation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1d8b662</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(inventory): remove superseded foundation diagram</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13/09/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​laboratory-environments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a30c371</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(laboratory): document environments model and migration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Update the laboratory backend and database PlantUML diagrams and add the MySQL migration script for profiles without ddl-auto.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-environment-raw-materials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3e2c746</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(inventory): document environment-scoped inventory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Update inventory backend and database PlantUML diagrams with environment ownership, new queries, value objects and endpoints.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">49e3f1b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(openapi): group operations by root resource</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Swagger UI now lists each operation under the first path segment after /api/v1 (Laboratories, Batches, Equipments…) through a shared OpenAPI customizer, so resources nested un…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​product-batch-management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5835ed5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(batch): document products and batches per environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The Product Batch diagrams now show the products moved from Laboratory, batches nested under their product, raw material usages with their operation id, equipment and staff part…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">02/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5c24faa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(equipment): document equipment per environment, IoT devices and connection status</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Adds the MySQL migration for the environment, device type, firmware and unique device identity of equipment, the environment of maintenance records and the equipment_​status_​chan…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">af385ed</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(staff): document staff accounts, auditor permissions and staff activity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Adds the MySQL migration for the temporary password flag of IAM users, the access role and account of staff members and the technician of maintenance records, and updates the IA…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-accounts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4f1cf1f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs(staff): document the staff access role shared with other contexts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking-environmental-profiles</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3b05064</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(tracking): document environmental profiles in the backend and database diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking class and database diagrams with the profiles, readings and actuation events; the global, equipment, compliance and audit diagrams show the new integration events and t…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rest-controllers-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8ad6dff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: document the REST review in the backend diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance, reporting, equipment, IAM, subscription, batch, shared and global diagrams show the nested routes, the sub-resource actions, the report creation with Location and th…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">03/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-assignments</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7aaaf06</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): add container assignments to the backend diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory, Product Batch, Equipment, Laboratory, RA and global class diagrams, and the inventory_​receipts and batches container columns in the database diagrams.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​compliance-environment-alerts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">15cc2e7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): add environment alerts to the backend diagrams</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance class and database diagrams, Tracking facade and normalization event, RA audit of the escalation and the global diagrams.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​reporting-environment-indicators</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b60f742</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): reporting indicators, facades and declaration order</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reporting calculates the indicators on request and reads the other contexts through their facades; the stored KPI tables leave the database diagrams. Relations that used a class…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​account-recovery-and-renewal-cancellation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eae6905</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): password recovery, e-mail provider and renewal cancellation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">IAM, subscription, shared and global diagrams with the account e-mail, the password recoveries, the e-mail senders and cancel_​at_​period_​end.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​profile-and-notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28ef10c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): profile context, notifications and account changes</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​subscription-plan-seed</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0b8f807</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): subscription plan seed at startup</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">04/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-in-progress</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8bbd7e5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): batch started by its first raw material consumption</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">05/10/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.0.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c52d7c8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: add README and stop ignoring it</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">08/10/2026</td>
</tr>
</tbody>
</table>

#### 6.2.1.8. Software Deployment Evidence for Sprint Review

En esta sección, se mostrarán las evidencias guardadas y documentadas sobre el despliegue del software que nosotros
hemos incluido en el alcance de este primer sprint. Es importante documentar las acciones de despliegue para replicarlas
y/o mejorarlas en los siguientes sprints.

**Despliegue de la aplicación backend, incluyendo base de datos**:

Nombre del repositorio en la organización: qualitrack-platform

Previo a iniciar los pasos:

* Para el uso del servicio SMTP con Gmail, debes tener creado una contraseña de aplicacion en tu cuenta de correo a
  usar:

1) En myaccount.google.com, buscamos **Contraseñas de aplicaciones** o entramos
   a [Contraseñas de aplicaciones](https://myaccount.google.com/apppasswords):

2) Ingresas el nombre de la aplicación, en este caso, escribimos **iotech-qualitrack**:

<p class="apa-label">Figura 365</p>
<p class="apa-title">Previous Step 1 - Ingreso del nombre de la aplicación</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-previous-step-1.png" alt="Previous Step 1 - Ingreso del nombre de la aplicación" width="100%"></p>

3) Finalmente, mostrará la contraseña para la aplicación, que nos permitirá usar la cuenta de correo para las
   aplicaciones externas:

<p class="apa-label">Figura 366</p>
<p class="apa-title">Previous Step 2 - Contraseña de aplicación generada</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-previous-step-2.png" alt="Previous Step 2 - Contraseña de aplicación generada" width="100%"></p>

**Paso 1: Registro de proveedores en Azure:**

1) En [Portal de Azure](https://portal.azure.com/), buscamos en la barra de navegación **Suscripciones**:

<p class="apa-label">Figura 367</p>
<p class="apa-title">Step 1-1 - Búsqueda en el portal de Azure</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-1-1.png" alt="Step 1-1 - Búsqueda en el portal de Azure" width="100%"></p>

2) Seleccionamos la suscripción que tenemos:

<p class="apa-label">Figura 368</p>
<p class="apa-title">Step 1-2 - Selección de la suscripción</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-1-2.png" alt="Step 1-2 - Selección de la suscripción" width="100%"></p>

3) Vamos a Configuración y después Proveedores de Recursos:

<p class="apa-label">Figura 369</p>
<p class="apa-title">Step 1-3 - Proveedores de recursos</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-1-3.png" alt="Step 1-3 - Proveedores de recursos" width="100%"></p>

4) Seleccionamos los siguientes recursos: Microsoft.App, Microsoft.OperationalInsights, Microsoft.ContainerRegistry,
   Microsoft.DBforMySQL y Microsoft.ManagedIdentity y le damos a registrar.

<p class="apa-label">Figura 370</p>
<p class="apa-title">Step 1-4 - Registro de los proveedores de recursos</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-1-4.png" alt="Step 1-4 - Registro de los proveedores de recursos" width="100%"></p>

**Paso 2: Creación de grupo de recursos, identidad en GitHub y permisos:**

1) Buscamos **Grupos de recursos**:

<p class="apa-label">Figura 371</p>
<p class="apa-title">Step 2-1 - Búsqueda de grupos de recursos</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-1.png" alt="Step 2-1 - Búsqueda de grupos de recursos" width="100%"></p>

2) Le damos a Crear grupo de recursos:

<p class="apa-label">Figura 372</p>
<p class="apa-title">Step 2-2 - Creación del grupo de recursos</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-2.png" alt="Step 2-2 - Creación del grupo de recursos" width="100%"></p>

3) Ingresamos el nombre y la región del grupo de recursos a crear:

<p class="apa-label">Figura 373</p>
<p class="apa-title">Step 2-3 - Nombre y región del grupo de recursos</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-3.png" alt="Step 2-3 - Nombre y región del grupo de recursos" width="100%"></p>

4) Le damos a crear grupo de recursos:

<p class="apa-label">Figura 374</p>
<p class="apa-title">Paso 2: Creación de grupo de recursos, identidad en GitHub y permisos</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-4-part-1.png" alt="Step 2-4 - Confirmación de creación del grupo" width="100%"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-4-part-2.png" alt="Step 2-4 - Confirmación de creación del grupo" width="100%"></p>

<p class="apa-label">Figura 375</p>
<p class="apa-title">Step 2-5 - Grupo de recursos creado</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-5.png" alt="Step 2-5 - Grupo de recursos creado" width="100%"></p>

5) Ahora, vamos a **Identidades administradas**:

<p class="apa-label">Figura 376</p>
<p class="apa-title">Step 2-6 - Acceso a identidades administradas</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-6.png" alt="Step 2-6 - Acceso a identidades administradas" width="100%"></p>

6) Le damos a crear, seleccionamos nuestro grupo, el nombre y la región para la identidad:

<p class="apa-label">Figura 377</p>
<p class="apa-title">Step 2-7 - Datos de la identidad administrada</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-7.png" alt="Step 2-7 - Datos de la identidad administrada" width="100%"></p>

<p class="apa-label">Figura 378</p>
<p class="apa-title">Step 2-8 - Datos de la identidad administrada (región)</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-8.png" alt="Step 2-8 - Datos de la identidad administrada (región)" width="100%"></p>

7) Creamos la identidad administrada:

<p class="apa-label">Figura 379</p>
<p class="apa-title">Step 2-9 - Creación de la identidad administrada</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-9.png" alt="Step 2-9 - Creación de la identidad administrada" width="90%"></p>

8) Dentro de la identidad, vamos a Configuración y después Credenciales federadas:

<p class="apa-label">Figura 380</p>
<p class="apa-title">Step 2-10 - Credenciales federadas</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-10.png" alt="Step 2-10 - Credenciales federadas" width="100%"></p>

9) Agregaremos una credencial para Github Actions que nos permitirá realizar CI/CD con todos los valores que nos piden:

<p class="apa-label">Figura 381</p>
<p class="apa-title">Step 2-11 - Credencial para GitHub Actions</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-11.png" alt="Step 2-11 - Credencial para GitHub Actions" width="100%"></p>

10) Volvemos a grupos de recursos, entramos a Control de Acceso (IAM) y agregamos una asignación de roles con rol de
    **Colaborador**, en miembros, seleccionamos la credencial dentro de la identidad administrada:

<p class="apa-label">Figura 382</p>
<p class="apa-title">Step 2-12 - Asignación de rol Colaborador en IAM</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-12.png" alt="Step 2-12 - Asignación de rol Colaborador en IAM" width="100%"></p>

<p class="apa-label">Figura 383</p>
<p class="apa-title">Step 2-13 - Selección de la identidad como miembro</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-2-13.png" alt="Step 2-13 - Selección de la identidad como miembro" width="100%"></p>

**Paso 3: Registro de imagen de contenedor**

1) Buscamos y entramos a **Container registries** y creamos un registro, seleccionando nuestro grupo e ingresando un
   nombre con una región y un plan de precios y lo creamos:

<p class="apa-label">Figura 384</p>
<p class="apa-title">Step 3-1 - Búsqueda de Container registries</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-3-1.png" alt="Step 3-1 - Búsqueda de Container registries" width="100%"></p>

<p class="apa-label">Figura 385</p>
<p class="apa-title">Step 3-2 - Botón Crear en Container registries</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-3-2.png" alt="Step 3-2 - Botón Crear en Container registries" width="100%"></p>

<p class="apa-label">Figura 386</p>
<p class="apa-title">Step 3-3 - Datos básicos del registro de contenedor</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-3-3.png" alt="Step 3-3 - Datos básicos del registro de contenedor" width="100%"></p>

<p class="apa-label">Figura 387</p>
<p class="apa-title">Paso 3: Registro de imagen de contenedor</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-3-4-part-1.png" alt="Step 3-4 - Revisión y validación del registro de contenedor" width="100%"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-3-4-part-2.png" alt="Step 3-4 - Revisión y validación del registro de contenedor" width="100%"></p>

**Paso 4: Creación de la base de datos MySQL**

1) Buscamos y entramos a **Azure Database for MySQL servers**:

<p class="apa-label">Figura 388</p>
<p class="apa-title">Step 4-1 - Búsqueda de Azure Database for MySQL</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-1.png" alt="Step 4-1 - Búsqueda de Azure Database for MySQL" width="100%"></p>

2) Le damos a Crear y seleccionamos la opción **Servidor flexible**:

<p class="apa-label">Figura 389</p>
<p class="apa-title">Step 4-2 - Opción Servidor flexible</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-2.png" alt="Step 4-2 - Opción Servidor flexible" width="100%"></p>

3) En Datos básicos, seleccionamos nuestro grupo de recursos **iotech-qualitrack-rg**, ingresamos el nombre
   **iotech-qualitrack-mysql**, la región **Chile Central** y la versión **8.4**:

<p class="apa-label">Figura 390</p>
<p class="apa-title">iotech-qualitrack-mysql, la región Chile Central y la versión 8.4</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-3.png" alt="Step 4-3 - Datos básicos del servidor flexible" width="100%"></p>

4) En Carga de trabajo, seleccionamos **Desarrollo o aficionado** y verificamos que quede el tamaño **Burstable B1ms**
   con **20 GiB** de almacenamiento. Además, dejamos desactivada la opción de Alta disponibilidad:

<p class="apa-label">Figura 391</p>
<p class="apa-title">Step 4-4 - Proceso, almacenamiento y alta disponibilidad</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-4.png" alt="Step 4-4 - Proceso, almacenamiento y alta disponibilidad" width="100%"></p>

5) En Autenticación, seleccionamos únicamente **MySQL**, ingresamos el usuario **iotechadmin** y una contraseña segura.
   Es importante guardar esta contraseña, ya que no se puede recuperar después:

<p class="apa-label">Figura 392</p>
<p class="apa-title">Step 4-5 - Autenticación del servidor</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-5.png" alt="Step 4-5 - Autenticación del servidor" width="100%"></p>

6) En la pestaña Redes, seleccionamos como método de conectividad **Acceso público** y marcamos la opción **Permitir
   acceso público desde cualquier servicio de Azure dentro de Azure a este servidor**, lo que permitirá que nuestra
   Container App se conecte a la base de datos. Opcionalmente, podemos agregar nuestra IP actual si queremos conectarnos
   desde MySQL Workbench:

<p class="apa-label">Figura 393</p>
<p class="apa-title">Step 4-6 - Configuración de redes</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-6.png" alt="Step 4-6 - Configuración de redes" width="100%"></p>

7) Le damos a Revisar y crear, verificamos que la validación sea superada y creamos el servidor. Este proceso puede
   tardar varios minutos:

<p class="apa-label">Figura 394</p>
<p class="apa-title">Step 4-7 - Revisión de la configuración del servidor</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-7.png" alt="Step 4-7 - Revisión de la configuración del servidor" width="100%"></p>

<p class="apa-label">Figura 395</p>
<p class="apa-title">Step 4-8 - Implementación completada</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-8.png" alt="Step 4-8 - Implementación completada" width="100%"></p>

8) Cuando termine el despliegue, entramos al servidor, vamos a **Bases de datos** y le damos a Agregar:

<p class="apa-label">Figura 396</p>
<p class="apa-title">Step 4-9 - Lista de bases de datos del servidor</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-9.png" alt="Step 4-9 - Lista de bases de datos del servidor" width="100%"></p>

9) Ingresamos el nombre de la base de datos **iotech_qualitrack** y la guardamos:

<p class="apa-label">Figura 397</p>
<p class="apa-title">Step 4-10 - Creación de la base de datos iotech_qualitrack</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-10.png" alt="Step 4-10 - Creación de la base de datos iotech_qualitrack" width="100%"></p>

10) Finalmente, en **Información general**, copiamos el nombre del servidor, que termina en
    **.mysql.database.azure.com**, ya que lo usaremos más adelante para la configuración del back-end:

<p class="apa-label">Figura 398</p>
<p class="apa-title">Step 4-11 - Nombre del servidor en Información general</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-4-11.png" alt="Step 4-11 - Nombre del servidor en Información general" width="100%"></p>

**Paso 5: Creación en Container Apps con imagen temporal**

1) Creamos una aplicación contenedora de Container Apps, lo crearemos desde bash porque la creación mediante la GUI de
   Azure crea una versión que no admite secretos:

* Registramos las variables del nombre de grupo de recursos y región:

<p class="apa-label">Figura 399</p>
<p class="apa-title">Step 5-1 - Variables de grupo de recursos y región</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-5-1.png" alt="Step 5-1 - Variables de grupo de recursos y región" width="100%"></p>

* Creamos el entorno para la aplicación de contenedores en el grupo de recursos y región:

<p class="apa-label">Figura 400</p>
<p class="apa-title">Step 5-2 - Creación del entorno de Container Apps</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-5-2.png" alt="Step 5-2 - Creación del entorno de Container Apps" width="100%"></p>

<p class="apa-label">Figura 401</p>
<p class="apa-title">Step 5-3 - Entorno de Container Apps creado</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-5-3.png" alt="Step 5-3 - Entorno de Container Apps creado" width="100%"></p>

* Creamos la aplicación de contenedores dentro del entorno creado:

<p class="apa-label">Figura 402</p>
<p class="apa-title">Step 5-4 - Creación de la aplicación contenedora</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-5-4.png" alt="Step 5-4 - Creación de la aplicación contenedora" width="100%"></p>

**Paso 6: Agregación de identidad, permisos, secretos y variables**

1) Para la agregación de identidad, usaremos Shell:

* Obtener el ID de la identidad de la aplicación de contenedor dentro del grupo de recursos:

<p class="apa-label">Figura 403</p>
<p class="apa-title">Step 6-1 - Obtención del ID de la identidad de la aplicación</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-6-1.png" alt="Step 6-1 - Obtención del ID de la identidad de la aplicación" width="100%"></p>

* Asigna permisos para descargar imágenes de contenedores en el ACR:

<p class="apa-label">Figura 404</p>
<p class="apa-title">Step 6-2 - Asignación del rol AcrPull en el registro de contenedores</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-6-2.png" alt="Step 6-2 - Asignación del rol AcrPull en el registro de contenedores" width="100%"></p>

* Configura la identidad administrada por el sistema de la aplicación de contenedor:

<p class="apa-label">Figura 405</p>
<p class="apa-title">Step 6-3 - Configuración de la identidad del sistema en el registro</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-6-3.png" alt="Step 6-3 - Configuración de la identidad del sistema en el registro" width="100%"></p>

2) Para los secretos, ingresamos desde la aplicación de contenedor a seguridad, secretos y agregamos los secretos que
   necesitamos:

<p class="apa-label">Figura 406</p>
<p class="apa-title">Step 6-4 - Secretos de la aplicación contenedora</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-6-4.png" alt="Step 6-4 - Secretos de la aplicación contenedora" width="100%"></p>

3) Configuramos la entrada en Redes, entradas y cambiamos el puerto de entrada a 8080 (el que escucha Spring Boot):

<p class="apa-label">Figura 407</p>
<p class="apa-title">Step 6-5 - Configuración de la entrada en el puerto 8080</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-6-5.png" alt="Step 6-5 - Configuración de la entrada en el puerto 8080" width="100%"></p>

4) Ingresaremos las variables de entorno para la aplicación, en este caso, haremos referencia a los secretos para
   algunas variables de entorno:

<p class="apa-label">Figura 408</p>
<p class="apa-title">Step 6-6 - Variables de entorno de la aplicación</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-6-6.png" alt="Step 6-6 - Variables de entorno de la aplicación" width="100%"></p>

**Paso 7: Ingreso de secretos en el repositorio**

1) Entramos en nuestro repositorio, opciones, secretos y variables y agregamos los secretos de repositorio para conexión
   a Azure:

* Los datos AZURE_SUBSCRIPTION_ID y AZURE_TENANT_ID se consiguen con este comando:

```bash
az account show --query "{tenant:tenantId, subscription:id}" -o table
```

* El AZURE_CLIENT_ID es del paso 2

<p class="apa-label">Figura 409</p>
<p class="apa-title">Step 7-1 - Sección de secretos y variables de GitHub Actions</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-7-1.png" alt="Step 7-1 - Sección de secretos y variables de GitHub Actions" width="100%"></p>

<p class="apa-label">Figura 410</p>
<p class="apa-title">Step 7-2 - Secretos de repositorio para la conexión a Azure</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-7-2.png" alt="Step 7-2 - Secretos de repositorio para la conexión a Azure" width="100%"></p>

**Paso 8: Creación de rama en repositorio para CI-CD junto a Azure**

1) Creamos una nueva rama feature para la integración de workflows:

<p class="apa-label">Figura 411</p>
<p class="apa-title">Step 8-1 - Creación de la rama feature/ci-cd-azure</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-8-1.png" alt="Step 8-1 - Creación de la rama feature/ci-cd-azure" width="100%"></p>

2) Creamos los archivos deploy.yml y ci.yml dentro de .github/workflows

<p class="apa-label">Figura 412</p>
<p class="apa-title">Step 8-2 - Workflow deploy.yml</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-8-2.png" alt="Step 8-2 - Workflow deploy.yml" width="100%"></p>

<p class="apa-label">Figura 413</p>
<p class="apa-title">Step 8-3 - Workflow ci.yml</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-8-3.png" alt="Step 8-3 - Workflow ci.yml" width="100%"></p>

3) Hacemos push a la rama feature, creamos un PR, esperamos que el test de CI termine y hacemos merge:

<p class="apa-label">Figura 414</p>
<p class="apa-title">Step 8-4 - Pull request fusionado con el CI aprobado</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-8-4.png" alt="Step 8-4 - Pull request fusionado con el CI aprobado" width="100%"></p>

* Para que funcionen correctamente los workflows creados, deben restringir los merge sin previa creación de un PR.

**Paso 9: Creación de rama release versión 1.0.0**

1) Creamos nuestra rama release, en la versión 1.0.0 y la pasamos a remoto:

<p class="apa-label">Figura 415</p>
<p class="apa-title">Step 9-1 - Creación y push de la rama release/v1.0.0</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-9-1.png" alt="Step 9-1 - Creación y push de la rama release/v1.0.0" width="100%"></p>

2) Creamos nuestro PR hacia main:

* Previo a la creación del PR, verificamos que todo lo creado en Azure funcione correctamente.

<p class="apa-label">Figura 416</p>
<p class="apa-title">Step 9-2 - Creación del pull request hacia main</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-9-2.png" alt="Step 9-2 - Creación del pull request hacia main" width="100%"></p>

3) Esperamos a que las pruebas y el despliegue integrados en workflows terminen:

<p class="apa-label">Figura 417</p>
<p class="apa-title">Step 9-3 - Verificaciones del pull request en curso</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-9-3.png" alt="Step 9-3 - Verificaciones del pull request en curso" width="100%"></p>

<p class="apa-label">Figura 418</p>
<p class="apa-title">Step 9-4 - Verificaciones del pull request aprobadas</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-9-4.png" alt="Step 9-4 - Verificaciones del pull request aprobadas" width="100%"></p>

4) Después de aceptar y realizar el merge a main, esperamos a que termine el workflow de despliegue hacia Azure
   Container Apps que hemos creado:

* Posteriormente, se realizó un hotfix (**hotfix/deploy-image-flag**) hacia main para corregir la construcción de la
  imagen Docker en el workflow de despliegue. Este es el workflow que terminó correctamente:

<p class="apa-label">Figura 419</p>
<p class="apa-title">Step 9-6 - Workflow de despliegue completado</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-9-5.png" alt="Step 9-6 - Workflow de despliegue completado" width="100%"></p>

**Paso 10: Verificaciones y pasos finales**

1) Entramos a la aplicación del contenedor, dentro, entramos a revisiones y réplicas:

<p class="apa-label">Figura 420</p>
<p class="apa-title">Step 10-1 - Revisiones y réplicas de la aplicación contenedora</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-10-1.png" alt="Step 10-1 - Revisiones y réplicas de la aplicación contenedora" width="100%"></p>

2) Verificamos que podemos entrar a la documentación Swagger con el
   link: [Qualitrack Swagger Documentation](https://iotech-qualitrack-api.wonderfulocean-c1f38f8b.chilecentral.azurecontainerapps.io/swagger-ui/index.html)

<p class="apa-label">Figura 421</p>
<p class="apa-title">Step 10-2 - Documentación Swagger de la API desplegada</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-10-2.png" alt="Step 10-2 - Documentación Swagger de la API desplegada" width="100%"></p>

3) Verificamos la base de datos usando MySQL Workbench mediante una conexión remota y si existen las tablas:

<p class="apa-label">Figura 422</p>
<p class="apa-title">Step 10-3 - Conexión exitosa en MySQL Workbench</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-10-3.png" alt="Step 10-3 - Conexión exitosa en MySQL Workbench" width="100%"></p>

<p class="apa-label">Figura 423</p>
<p class="apa-title">Paso 10: Verificaciones y pasos finales</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-10-4-part-1.png" alt="Step 10-4 - Tablas de la base de datos iotech_qualitrack" width="48%" align="top"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-10-4-part-2.png" alt="Step 10-4 - Tablas de la base de datos iotech_qualitrack" width="48%" align="top"></p>

4) Etiquetamos la rama main con la nueva versión de lanzamiento:

<p class="apa-label">Figura 424</p>
<p class="apa-title">Step 10-5 - Lista de releases del repositorio</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-10-5.png" alt="Step 10-5 - Lista de releases del repositorio" width="100%"></p>

<p class="apa-label">Figura 425</p>
<p class="apa-title">Step 10-6 - Creación de la release v1.0.0</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-10-6.png" alt="Step 10-6 - Creación de la release v1.0.0" width="100%"></p>

<p class="apa-label">Figura 426</p>
<p class="apa-title">Step 10-7 - Release v1.0.0 publicada</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-10-7.png" alt="Step 10-7 - Release v1.0.0 publicada" width="100%"></p>

* También eliminamos las ramas release y hotfix, cumpliendo el estándar Gitflow

5) En nuestra aplicación de contenedores, en la sección aplicaciones, contenedores y variables de entorno quitamos
   SPRING_JPA_HIBERNATE_DDL_AUTO para evitar cambios de esquema:

<p class="apa-label">Figura 427</p>
<p class="apa-title">Step 10-8 - Variable SPRING_JPA_HIBERNATE_DDL_AUTO a eliminar</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-backend-db-deployment-step-10-8.png" alt="Step 10-8 - Variable SPRING_JPA_HIBERNATE_DDL_AUTO a eliminar" width="100%"></p>

**Despliegue de la aplicación web**

**Pasos previos**

1) Para el despliegue en producción, cambiamos la url base de nuestra api a la desplegada para que nuestra aplicación
   web funcione con nuestro backend en Azure:

<p class="apa-label">Figura 428</p>
<p class="apa-title">Frontend Previous Step 1-1 - URL base de la API en environment.ts</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-previous-step-1-1.png" alt="Frontend Previous Step 1-1 - URL base de la API en environment.ts" width="100%"></p>

2) Creamos un pull request hacia develop con el cambio de la configuración de producción:

<p class="apa-label">Figura 429</p>
<p class="apa-title">Frontend Previous Step 1-2 - Creación del pull request hacia develop</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-previous-step-1-2.png" alt="Frontend Previous Step 1-2 - Creación del pull request hacia develop" width="100%"></p>

3) Finalmente, el pull request fue fusionado en develop:

<p class="apa-label">Figura 430</p>
<p class="apa-title">Frontend Previous Step 1-3 - Pull request fusionado</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-previous-step-1-3.png" alt="Frontend Previous Step 1-3 - Pull request fusionado" width="100%"></p>

**Paso 1: Creación de proyecto en Firebase**

1) Creamos nuestro proyecto llamado **iotech-qualitrack** en Firebase:

<p class="apa-label">Figura 431</p>
<p class="apa-title">Frontend Step 1-1 - Nombre del proyecto en Firebase</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-1-1.png" alt="Frontend Step 1-1 - Nombre del proyecto en Firebase" width="100%"></p>

<p class="apa-label">Figura 432</p>
<p class="apa-title">Frontend Step 1-2 - Creación del proyecto con Google Analytics</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-1-2.png" alt="Frontend Step 1-2 - Creación del proyecto con Google Analytics" width="100%"></p>

**Paso 2: Inicializar Firebase en el repositorio**

1) Desde develop, creamos una rama feature para inicializar firebase

* Realizamos los siguientes comandos:

```bash
npm ci
npx firebase-tools login
npx firebase-tools init hosting
```

<p class="apa-label">Figura 433</p>
<p class="apa-title">Frontend Step 2-1 - Instalación de firebase-tools en el login</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-2-1.png" alt="Frontend Step 2-1 - Instalación de firebase-tools en el login" width="100%"></p>

2) Se crean 2 archivos: .firebaserc y firebase.json:

<p class="apa-label">Figura 434</p>
<p class="apa-title">Frontend Step 2-2 - Archivos creados</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-2-2.png" alt="Frontend Step 2-2 - Archivos creados" width="100%"></p>

3) Conectamos GitHub con Firebase:

<p class="apa-label">Figura 435</p>
<p class="apa-title">Frontend Step 2-3 - Inicialización de hosting con GitHub</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-2-3.png" alt="Frontend Step 2-3 - Inicialización de hosting con GitHub" width="100%"></p>

<p class="apa-label">Figura 436</p>
<p class="apa-title">Frontend Step 2-4 - Inicialización de hosting con GitHub completada</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-2-4.png" alt="Frontend Step 2-4 - Inicialización de hosting con GitHub completada" width="100%"></p>

4) Hacemos push a la rama feature y realizamos un PR a develop para el release.

<p class="apa-label">Figura 437</p>
<p class="apa-title">Frontend Step 2-4 - Pull request hacia develop con el workflow de despliegue</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-2-5.png" alt="Frontend Step 2-4 - Pull request hacia develop con el workflow de despliegue" width="100%"></p>

**Paso 3: Release y despliegue a Firebase**

1) Realizamos un release version 1.0.0 y realizamos un PR a main:

<p class="apa-label">Figura 438</p>
<p class="apa-title">Frontend Step 3-1 - Creación de la rama release/v1.0.0</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-3-1.png" alt="Frontend Step 3-1 - Creación de la rama release/v1.0.0" width="100%"></p>

<p class="apa-label">Figura 439</p>
<p class="apa-title">Frontend Step 3-2 - Pull request del release hacia main</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-3-2.png" alt="Frontend Step 3-2 - Pull request del release hacia main" width="100%"></p>

2) Esperamos a que el despliegue configurado en workflows termine:

<p class="apa-label">Figura 440</p>
<p class="apa-title">Frontend Step 3-3 - Despliegue en progreso en GitHub Actions</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-3-3.png" alt="Frontend Step 3-3 - Despliegue en progreso en GitHub Actions" width="100%"></p>

3) Cuando ya termino, accedemos al link de nuestra aplicación web:

<p class="apa-label">Figura 441</p>
<p class="apa-title">Frontend Step 3-4 - Despliegue completado en GitHub Actions</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-3-4.png" alt="Frontend Step 3-4 - Despliegue completado en GitHub Actions" width="100%"></p>

<p class="apa-label">Figura 442</p>
<p class="apa-title">Frontend Step 3-5 - Aplicación web desplegada en Firebase Hosting</p>

<p align="center"><img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-frontend-deployment-step-3-5.png" alt="Frontend Step 3-5 - Aplicación web desplegada en Firebase Hosting" width="100%"></p>

**Despliegue de la Landing Page**

Nombre del repositorio en la organización: qualitrack-landing-page

La Landing Page es un sitio estático (`index.html` y la carpeta `public`), por lo que se publica directamente desde su
repositorio con GitHub Pages.

**Paso 1: Publicación con GitHub Pages**

1) En el repositorio, vamos a Settings y después Pages. En Build and deployment seleccionamos **Deploy from a branch**,
   la rama **main** y la carpeta **/ (root)**, y guardamos:

<p class="apa-label">Figura 443</p>
<p class="apa-title">Configuración de GitHub Pages en el repositorio de la Landing Page</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-landing-deployment-step-1-1.jpg" alt="Configuración de GitHub Pages" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia el sitio publicado y su publicación desde la rama main y la carpeta raíz del repositorio.</p>

2) Con cada push a main, el workflow **pages-build-deployment** de GitHub Actions (GitHub, s.f.-a) publica el sitio:

<p class="apa-label">Figura 444</p>
<p class="apa-title">Ejecuciones del workflow pages-build-deployment en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-landing-deployment-step-1-2.jpg" alt="Workflow de publicación de la Landing Page" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra las publicaciones de la Landing Page realizadas desde la rama main.</p>

**Paso 2: Verificaciones**

1) Ingresamos a la Landing Page
   en [https://iotech-2620-8741.github.io/qualitrack-landing-page/](https://iotech-2620-8741.github.io/qualitrack-landing-page/)
   y recorremos sus secciones en inglés y en español:

<p class="apa-label">Figura 445</p>
<p class="apa-title">Landing Page publicada en GitHub Pages</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-landing-deployment-step-2-1.png" alt="Landing Page publicada" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia confirma que el sitio es accesible públicamente desde la URL de la organización.</p>

2) Verificamos que los botones Get started y los de cada plan lleven a la Web Application publicada en Firebase Hosting:

<p class="apa-label">Figura 446</p>
<p class="apa-title">Llamada a la acción de la Landing Page abierta en la Web Application</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/deployment-evidence/sprint-1-landing-deployment-step-2-2.png" alt="Enlace de la Landing Page a la Web Application" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra la conexión entre el sitio público y la aplicación desplegada.</p>

#### 6.2.1.9. Team Collaboration Insights during Sprint

Durante el Sprint 1 el equipo trabajó con GitFlow: cada funcionalidad se desarrolló en una rama `feature/*` creada desde
`develop`, se integró en `develop` con un merge sin fast-forward y las versiones estables se publicaron en `main`
mediante ramas `release/*` con su etiqueta. Los mensajes de commit siguen Conventional Commits.

Todos los integrantes del equipo participaron en la implementación de los productos del sprint, organizados según la
matriz de liderazgo y colaboración: cada líder desarrolló las funcionalidades de su aspecto y los colaboradores apoyaron
en la implementación de vistas, la integración con el RESTful API, la documentación del código y la revisión de los
cambios antes de integrarlos en `develop`.

**Landing Page.** En el repositorio de la Landing Page, los 24 commits de implementación del sprint fueron realizados
por Huapaya Galindo, Dyron (MaineMa). El trabajo se desarrolló en las ramas `feature/previous-landing-page` y
`feature/team-members` y `feature/landing-page`, que se integraron en `develop` y luego en `main`, e incluye la
estructura y estilos del sitio, el cambio de idioma con sus traducciones, las páginas legales y los perfiles del equipo.

<p class="apa-label">Figura 447</p>
<p class="apa-title">Analíticos de contribución del repositorio de la Landing Page en GitHub Insights</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/team-collaboration-insights/insights-landing-page.png" alt="GitHub Insights - Landing Page" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los commits realizados durante el sprint e integrados en la rama main.</p>

**Web Application.** Cada Bounded Context del core business fue desarrollado por su líder con el apoyo del resto del
equipo: Laboratory Management por Ruiz Madrid, Billy Jake; Inventory Management y Product Batch Management por Cutiri
Agüero, Fabrizio Alexander; Equipment Management por Guzmán Cabrejos, Yaku Mateo; Tracking & Telemetry por Torres
Apolinario, Giovany Smith; y Compliance & Alerting por Lopez Roman, Franco Mauricio. Los contextos de soporte
(Identity & Access Management, Payments & Subscriptions, Reporting & Audit y Profile) se trabajaron de forma
transversal, y la documentación del código con TSDoc se distribuyó entre los integrantes por módulo.

<p class="apa-label">Figura 448</p>
<p class="apa-title">Analíticos de contribución del repositorio de la Web Application en GitHub Insights</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/team-collaboration-insights/insights-web-app.png" alt="GitHub Insights - Web Application" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra la participación de los integrantes en la implementación de los módulos del sprint, con los commits integrados en la rama main.</p>

<p class="apa-label">Figura 449</p>
<p class="apa-title">Gráfico de red del repositorio de la Web Application</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-1/team-collaboration-insights/insights-web-app-network.png" alt="GitHub Network - Web Application" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia las ramas feature creadas desde develop y su integración mediante merges, siguiendo GitFlow.</p>

**Interpretación.** Los analíticos de contribución de GitHub contabilizan los commits integrados en la rama main de cada
repositorio, mientras que el gráfico de red muestra las ramas de funcionalidad en las que los integrantes desarrollaron
sus aspectos antes de integrarlos en `develop`. El uso de ramas `feature/*`, merges hacia `develop` y commits
convencionales permitió integrar el trabajo de cada miembro de forma ordenada y mantener un historial trazable de quién
implementó cada funcionalidad. Como oportunidad de mejora, el equipo se propone distribuir los commits de manera más
uniforme a lo largo del sprint y publicar en main con mayor frecuencia, evitando concentrar la integración del trabajo
en los días previos a la entrega.
