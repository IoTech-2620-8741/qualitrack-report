### 6.2.3. Sprint 3

En esta sección se detalla el proceso de trabajo realizado por el equipo durante el tercer y último sprint del proyecto QualiTrack.

Este sprint se centra en llevar QualiTrack a su versión final. Para ello se completan las funciones de los dispositivos (la luminosidad y la alarma de intrusión del Monitor de Ambiente y la cerradura con RFID del Monitor de Contenedor), se reemplaza la configuración manual del Edge por un dashboard para los técnicos de la estación, se muestran en la Web Application y la Mobile Application el estado de las cerraduras, la luminosidad de los ambientes y la recurrencia de las alertas, y se cierran las historias que quedaban en el Product Backlog: la sincronización entre el Edge y Cloud, los reportes, los avisos y las notificaciones push.

El trabajo mantiene la organización por bounded context del Sprint 2: cada integrante sigue a cargo de su contexto en todos los productos donde aparece (backend, web, móvil, edge o embedded).

#### 6.2.3.1. Sprint Planning 3

La reunión de Sprint Planning 3 se realizó al cierre del Sprint 2, con la participación de los nueve integrantes del equipo. Antes de definir el nuevo alcance, el equipo revisó lo entregado en el Sprint 2 y las observaciones recibidas, y a partir de esa revisión acordó los cambios en la forma de trabajo para esta iteración.

En la siguiente tabla se resumen los datos de la reunión, el resumen del sprint anterior, el objetivo del Sprint 3 y los story points comprometidos.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 125</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Sprint Planning 3</p>

<table>
<tr>
<td>Sprint #</td>
<td>Sprint 3</td>
</tr>
<tr>
<td colspan="2"><strong>Sprint Planning Background</strong></td>
</tr>
<tr>
<td>Date</td>
<td>2026-11-16</td>
</tr>
<tr>
<td>Time</td>
<td>05:00 PM (GMT-5)</td>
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
<td>Sprint 2 Review Summary</td>
<td>In Sprint 2 the team completed all 115 planned stories (219 story points) and 521 tasks. The Cloud REST API with the business bounded contexts was deployed on Azure, the Edge API was released as a Docker Compose service for the local station, the Embedded Apps of the Environment Monitor and the Container Monitor ran on the Modest IoT Nano Framework in Wokwi, the first version of the Mobile App was distributed with Firebase App Distribution, and the Web App and the Landing Page moved to new versions connected to the real services.

The instructor pointed out that the tasks of the sprint backlog were not all estimated between 4 and 8 hours, that some errors and missing artifacts flagged in earlier deliveries persisted, and that the report still had structure, spelling and grammar errors.</td>
</tr>
<tr>
<td>Sprint 2 Retrospective Summary</td>
<td>What went well: organizing the work by bounded context, so that each owner connected their context from the device to the apps; publishing every product with its tag and GitHub Release; and checking the whole flow with the devices simulated in Wokwi before the review.




What to improve: the tasks were estimated below the 4 to 8 hours each one should take, some observations of earlier deliveries were not fixed, the physical prototype of the devices was not built, the Container Monitor had no automated tests, and the report was not proofread before the delivery.




Actions for Sprint 3: split every story into tasks of 4 to 8 hours and keep their status up to date on the board; go through the observations of the earlier deliveries before closing the sprint; build the physical prototype and run the full flow with real devices; add automated tests to the Container Monitor; and proofread every section of the report before the final delivery.</td>
</tr>
<tr>
<td colspan="2"><strong>Sprint Goal & User Stories</strong></td>
</tr>
<tr>
<td>Sprint 3 Goal</td>
<td>
Our focus is on releasing the final version of QualiTrack as a complete IoT solution: the Environment Monitor measures the light of the room and sounds an intrusion alarm, the Container Monitor opens only with an authorized RFID tag, technicians link the Edge and register its nodes from a dashboard served over HTTPS, and the Web App and the Mobile App show the luminosity of each environment, the state of each container lock and the recurrence of alerts, with push notifications of deviations.




We believe it delivers to quality managers a timely warning, even away from the laboratory, when a container is left open, someone enters a dark room or a deviation comes back, and to technicians a local station they can set up without editing its settings or running commands.




This will be confirmed when a motion in a dark room, the opening of a container with an RFID tag and an out-of-range reading taken by the devices reach the Edge, are synchronized with the cloud and are shown in the Web App and as a push notification in the Mobile App, and when a technician links a new Edge and registers its nodes only from the dashboard.
</td>
</tr>
<tr>
<td>Sprint 3 Velocity</td>
<td>86</td>
</tr>
<tr>
<td>Sum of Story Points</td>
<td>86</td>
</tr>
</table>

#### 6.2.3.2. Aspect Leaders and Collaborators

Durante el Sprint 3 cada integrante mantuvo el bounded context que lideró en el Sprint 2, de modo que las funciones nuevas quedaron a cargo de quien ya conocía su contexto en todos los productos. La luminosidad del ambiente, la cerradura con RFID, la alarma de intrusión y el dashboard del Edge pertenecen a Tracking & Telemetry; la recurrencia de las alertas y las notificaciones push, a Compliance & Alerting; la regeneración de la API key del Edge Gateway y el límite de dispositivos IoT del plan, a Equipment Management; y los reportes, a Reporting & Audit. Tracking & Telemetry y Compliance & Alerting mantienen dos líderes cada uno por su carga de trabajo, y los contextos que no son core (IAM, Profile Management y Payments & Subscriptions) siguen con quien ya los venía trabajando.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 126</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Aspect Leaders and Collaborators del Sprint 3</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Team Member (Last Name, First Name) / GitHub User­name</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Tracking &amp; Tele­metry</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Com­pliance &amp; Alert­ing</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Product Batch Manage­ment</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Equip­ment Manage­ment</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Labor­atory Manage­ment</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Inven­tory Manage­ment</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Report­ing &amp; Audit</th>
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
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Cutiri Agüero, Fabrizio Alexander<br>(Fabrizio​Cutiri)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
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
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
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
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Montes Ramos, Henry Jaredt<br>(jahen17)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Ruiz Madrid, Billy Jake<br>(BJRM03)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Torres Apoli­nario, Giovany Smith<br>(giovanydevv)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">C</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Quiroz Caceres, Adrian Alonso<br>(Aqc1019)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">L</td>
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

#### 6.2.3.3. Sprint Backlog 3

El objetivo del Sprint 3 es llevar QualiTrack a su versión final: completar las funciones de los dispositivos, reemplazar la configuración manual del Edge por un dashboard para los técnicos de la estación, mostrar en la Web Application y la Mobile Application el estado de las cerraduras, la luminosidad de los ambientes y la recurrencia de las alertas, y cerrar las historias que quedaban en el Product Backlog. Para ello el equipo seleccionó 36 historias con 86 Story Points en el sprint QT Sprint 3 de Jira: las 20 historias que quedaban en el Product Backlog (50 Story Points) y 16 historias nuevas para las funciones del sprint (36 Story Points). Por tipo, son 15 Technical Stories del Cloud REST API (34 Story Points), 9 del Edge API (23 Story Points), 4 Maker Stories de las Embedded Applications (11 Story Points), 7 User Stories de la Web Application y la Mobile Application (15 Story Points) y 1 Spike Story (3 Story Points).

Como se acordó en la retrospectiva del Sprint 2, cada historia se descompuso en tareas de 4 a 8 horas según el producto donde se implementa: las Technical Stories del Cloud REST API en el modelo y el servicio de aplicación, el endpoint documentado en OpenAPI y sus pruebas; las del Edge API en la lógica del Edge Service y su prueba con nodos o Cloud simulados; las Maker Stories en el circuito en Wokwi, el firmware con las clases del framework y sus pruebas; las User Stories en la vista o pantalla, sus traducciones y sus pruebas; y la Spike Story en la investigación, la prueba de concepto y el registro de la decisión. Cada tarea quedó asignada según la matriz de liderazgo y colaboración, y su estado se siguió en el tablero de Jira con las columnas Tareas por hacer, En curso, En revisión y Finalizada.

<p class="apa-label">Figura 527</p>
<p class="apa-title">Historias del Sprint 3 en Jira</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/jira-sprint-3-board.jpg" alt="Sprint 3 en Jira" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia el sprint QT Sprint 3 del proyecto QualiTrack con sus 36 historias y 86 Story Points, organizadas por épica, con su estado y sus Story Points: el encabezado del sprint suma 81 Story Points finalizados, ninguno en curso y 5 por hacer, los de las dos historias de notificaciones push.</p>

**Enlace público al tablero:** [QT Sprint 3 - Jira](https://iotech-qualitrack.atlassian.net/jira/software/projects/QT/boards/1/backlog)

En total el sprint comprende 86 tareas y 460 horas estimadas. Al cierre del sprint, el 30 de noviembre de 2026, 34 historias (81 Story Points) se encuentran finalizadas en Jira, por lo que sus 81 tareas figuran en Done. Las historias TS85 y US87 de notificaciones push (5 Story Points) quedaron pendientes, con sus 5 tareas en To-do, porque el Cloud REST API y la Mobile Application aún no integran Firebase Cloud Messaging.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 127</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Sprint Backlog 3</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: fixed !important; font-size: 9pt;">
<colgroup><col style="width: 9%;"><col style="width: 14%;"><col style="width: 9%;"><col style="width: 13%;"><col style="width: 20%;"><col style="width: 11%;"><col style="width: 12%;"><col style="width: 12%;"></colgroup>
<thead>
<tr>
<th style="padding: 4px 5px;" colspan="8">Sprint # Sprint 3</th>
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
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Edge API: Tracking &amp; Telemetry</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS60</td><td style="padding: 4px 5px;" rowspan="2">Conservar registros pendientes en Edge</td><td style="padding: 4px 5px;">QT-46</td><td style="padding: 4px 5px;">Persistencia de pendientes en SQLite</td><td style="padding: 4px 5px;">Estado PENDING, SYNCED o REJECTED de cada lectura y acción en SQLite con Peewee.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-47</td><td style="padding: 4px 5px;">Pruebas de conservación</td><td style="padding: 4px 5px;">Las lecturas pendientes sobreviven al reinicio del contenedor en el volumen qualitrack-data.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS61</td><td style="padding: 4px 5px;" rowspan="3">Sincronizar telemetría ambiental pendiente con Cloud</td><td style="padding: 4px 5px;">QT-48</td><td style="padding: 4px 5px;">Envío de lecturas ambientales</td><td style="padding: 4px 5px;">Ciclo de sincronización que envía la calidad de aire, la luminosidad y el movimiento pendientes al Edge Gateway de Cloud.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-49</td><td style="padding: 4px 5px;">Respuestas de Cloud</td><td style="padding: 4px 5px;">Marcar como SYNCED lo aceptado y como REJECTED lo rechazado con 400, y reintentar ante fallas de red.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-50</td><td style="padding: 4px 5px;">Pruebas con Cloud simulado</td><td style="padding: 4px 5px;">Escenarios de aceptación, rechazo, duplicado y Cloud no disponible.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS62</td><td style="padding: 4px 5px;" rowspan="3">Sincronizar telemetría de contenedores pendiente con Cloud</td><td style="padding: 4px 5px;">QT-51</td><td style="padding: 4px 5px;">Envío de lecturas de contenedores</td><td style="padding: 4px 5px;">Temperatura, humedad, luminosidad y etiquetas RFID pendientes enviadas al dispositivo IoT de Cloud.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-52</td><td style="padding: 4px 5px;">Lotes y reintentos</td><td style="padding: 4px 5px;">Envío en lotes cortos y reintento de los pendientes en el siguiente ciclo.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-53</td><td style="padding: 4px 5px;">Pruebas con Cloud simulado</td><td style="padding: 4px 5px;">Lecturas aceptadas, rechazadas y repetidas de un monitor de contenedor.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS63</td><td style="padding: 4px 5px;" rowspan="3">Sincronizar eventos de actuación pendientes con Cloud</td><td style="padding: 4px 5px;">QT-54</td><td style="padding: 4px 5px;">Envío de acciones</td><td style="padding: 4px 5px;">Acciones de ventilación, enfriamiento y servo con su causa y resultado enviadas a Cloud.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-55</td><td style="padding: 4px 5px;">Trazabilidad de la causa</td><td style="padding: 4px 5px;">Métrica y estado que causaron cada acción, y acciones del servo sin causa cuando las abre una tarjeta.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-56</td><td style="padding: 4px 5px;">Pruebas de sincronización</td><td style="padding: 4px 5px;">Acciones EXECUTED y FAILED aceptadas por Cloud y conservadas si Cloud no responde.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS64</td><td style="padding: 4px 5px;" rowspan="3">Sincronizar configuraciones de Cloud hacia Edge</td><td style="padding: 4px 5px;">QT-57</td><td style="padding: 4px 5px;">Lectura de dispositivos y perfiles</td><td style="padding: 4px 5px;">Lectura de los dispositivos IoT asignados al Edge Gateway y de sus perfiles ambientales.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-58</td><td style="padding: 4px 5px;">Copia local de la configuración</td><td style="padding: 4px 5px;">Copia en SQLite de los perfiles para entregarlos a los nodos sin Internet.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-59</td><td style="padding: 4px 5px;">Pruebas de configuración</td><td style="padding: 4px 5px;">Perfil nuevo, perfil sin cambios y Cloud no disponible.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS107</td><td style="padding: 4px 5px;" rowspan="2">Recibir la luminosidad del dispositivo ambiental en Edge</td><td style="padding: 4px 5px;">QT-60</td><td style="padding: 4px 5px;">Validación de la luminosidad</td><td style="padding: 4px 5px;">Campo luminosity del dispositivo ambiental como número de 0 o más, con 400 si es negativo.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-61</td><td style="padding: 4px 5px;">Sincronización y pruebas</td><td style="padding: 4px 5px;">Envío de la métrica LUMINOSITY a Cloud y pruebas de lectura válida e inválida.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS108</td><td style="padding: 4px 5px;" rowspan="3">Vincular el Edge con su Edge Gateway desde un dashboard</td><td style="padding: 4px 5px;">QT-62</td><td style="padding: 4px 5px;">Vinculación y sesiones</td><td style="padding: 4px 5px;">Página de vinculación e inicio de sesión con DEVICE ID y API KEY, validados con Cloud antes de guardarlos.</td><td style="padding: 4px 5px;">8</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-63</td><td style="padding: 4px 5px;">Desvinculación ante 401</td><td style="padding: 4px 5px;">El Edge se desvincula y cierra las sesiones cuando Cloud rechaza su API KEY.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-64</td><td style="padding: 4px 5px;">HTTPS con Caddy y revisión</td><td style="padding: 4px 5px;">Servicio caddy en el puerto 443, ADR-0019 y ADR-0021, capas anticorrupción del dashboard y pruebas.</td><td style="padding: 4px 5px;">8</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS109</td><td style="padding: 4px 5px;" rowspan="2">Registrar los nodos desde el dashboard del Edge</td><td style="padding: 4px 5px;">QT-65</td><td style="padding: 4px 5px;">Lista de nodos asignados</td><td style="padding: 4px 5px;">Nodos que Cloud asigna al Edge con su tipo, estado y registro local (ADR-0020).</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-66</td><td style="padding: 4px 5px;">Registro y API key única</td><td style="padding: 4px 5px;">Registro de un nodo asignado con su API key mostrada una sola vez, y pruebas del rechazo de nodos no asignados.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS110</td><td style="padding: 4px 5px;" rowspan="2">Documentar el Edge API con OpenAPI</td><td style="padding: 4px 5px;">QT-67</td><td style="padding: 4px 5px;">Migración a flask-openapi3</td><td style="padding: 4px 5px;">Rutas del Edge API con sus modelos, respuestas y visores Swagger UI y ReDoc.</td><td style="padding: 4px 5px;">8</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-68</td><td style="padding: 4px 5px;">Revisión del contrato</td><td style="padding: 4px 5px;">Errores de registro y contrato OpenAPI restaurados después de la migración, con pruebas.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Cloud REST API: Tracking &amp; Telemetry</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS103</td><td style="padding: 4px 5px;" rowspan="2">Recibir la luminosidad del dispositivo ambiental mediante la API</td><td style="padding: 4px 5px;">QT-69</td><td style="padding: 4px 5px;">Métrica por tipo de dispositivo</td><td style="padding: 4px 5px;">LUMINOSITY aceptada para el dispositivo ambiental y el monitor de contenedor en MonitoredMetric.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-70</td><td style="padding: 4px 5px;">Evaluación y pruebas</td><td style="padding: 4px 5px;">Umbrales de luminosidad en el perfil del ambiente y pruebas de lectura, duplicado y alerta.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Cloud REST API: Equipment Management</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS104</td><td style="padding: 4px 5px;" rowspan="2">Regenerar la API key de un Edge Gateway mediante la API</td><td style="padding: 4px 5px;">QT-71</td><td style="padding: 4px 5px;">Endpoint de rotación</td><td style="padding: 4px 5px;">POST /api-key/rotations que devuelve la nueva clave una sola vez y anula la anterior, con 409 sin clave previa.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-72</td><td style="padding: 4px 5px;">Rechazo con motivo y pruebas</td><td style="padding: 4px 5px;">403 EDGE_GATEWAY_NOT_ALLOWED con el motivo para un Gateway no operativo o no ubicado, y pruebas.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Cloud REST API: Payments &amp; Subscriptions</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS106</td><td style="padding: 4px 5px;" rowspan="2">Limitar los dispositivos IoT según el plan mediante la API</td><td style="padding: 4px 5px;">QT-73</td><td style="padding: 4px 5px;">Límite del plan activo</td><td style="padding: 4px 5px;">Fachada de Subscription con el límite de dispositivos IoT y su lectura desde la ACL de Equipment.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-74</td><td style="padding: 4px 5px;">Rechazo y pruebas</td><td style="padding: 4px 5px;">409 al superar el límite, sin contar equipos de proceso ni Edge Gateways, con pruebas por plan.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Montes Ramos, Henry Jaredt</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Cloud REST API: Compliance &amp; Alerting</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS85</td><td style="padding: 4px 5px;" rowspan="3">Enviar notificaciones push de alertas</td><td style="padding: 4px 5px;">QT-75</td><td style="padding: 4px 5px;">Integración con Firebase Cloud Messaging</td><td style="padding: 4px 5px;">Credenciales del proyecto de Firebase y servicio de envío en Compliance &amp; Alerting.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">To-do</td></tr>
<tr><td style="padding: 4px 5px;">QT-76</td><td style="padding: 4px 5px;">Registro de dispositivos móviles</td><td style="padding: 4px 5px;">Endpoint para guardar y retirar el token de cada dispositivo del usuario.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">To-do</td></tr>
<tr><td style="padding: 4px 5px;">QT-77</td><td style="padding: 4px 5px;">Envío según preferencias y pruebas</td><td style="padding: 4px 5px;">Notificación de las alertas que cumplen las preferencias del usuario, con pruebas.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">To-do</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS86</td><td style="padding: 4px 5px;" rowspan="3">Enviar correos de alertas críticas</td><td style="padding: 4px 5px;">QT-78</td><td style="padding: 4px 5px;">Servicio de correo</td><td style="padding: 4px 5px;">Envío con Resend y SMTP como alternativa para las alertas críticas.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-79</td><td style="padding: 4px 5px;">Endpoint de envío</td><td style="padding: 4px 5px;">POST /email-notifications con 403, 404, 409 y 502 según el caso.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-80</td><td style="padding: 4px 5px;">Pruebas</td><td style="padding: 4px 5px;">Alerta crítica, alerta resuelta, alerta ajena y proveedor que rechaza el envío.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS89</td><td style="padding: 4px 5px;" rowspan="2">Consultar y leer avisos mediante la API</td><td style="padding: 4px 5px;">QT-81</td><td style="padding: 4px 5px;">Consulta de avisos</td><td style="padding: 4px 5px;">Avisos del usuario del más reciente al más antiguo y cantidad sin leer.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-82</td><td style="padding: 4px 5px;">Lectura de avisos y pruebas</td><td style="padding: 4px 5px;">Marcar como leído un aviso o todos, con 400 y 404 según el caso.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS90</td><td style="padding: 4px 5px;" rowspan="2">Configurar preferencias de notificación mediante la API</td><td style="padding: 4px 5px;">QT-83</td><td style="padding: 4px 5px;">Preferencias del usuario</td><td style="padding: 4px 5px;">Consulta y actualización de los canales y severidades que recibe cada usuario.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-84</td><td style="padding: 4px 5px;">Pruebas de preferencias</td><td style="padding: 4px 5px;">Preferencias por defecto, actualización válida y valores inválidos.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS105</td><td style="padding: 4px 5px;" rowspan="2">Registrar la recurrencia de una alerta</td><td style="padding: 4px 5px;">QT-85</td><td style="padding: 4px 5px;">Evento de recurrencia</td><td style="padding: 4px 5px;">DEVIATION_ALERT_RECURRED y aviso ALERT_RECURRED cuando una alerta abierta se desvía otra vez.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-86</td><td style="padding: 4px 5px;">Último valor y pruebas</td><td style="padding: 4px 5px;">Campo lastRecordedValue en los recursos de la alerta y pruebas de recurrencia.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Cloud REST API: Reporting &amp; Audit</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS93</td><td style="padding: 4px 5px;" rowspan="3">Calcular indicadores de desviaciones</td><td style="padding: 4px 5px;">QT-87</td><td style="padding: 4px 5px;">Tiempo dentro de rango</td><td style="padding: 4px 5px;">Cálculo ponderado por el tiempo entre lecturas evaluadas.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-88</td><td style="padding: 4px 5px;">Cantidad de desviaciones</td><td style="padding: 4px 5px;">Conteo de desviaciones por variable y severidad en el periodo.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-89</td><td style="padding: 4px 5px;">Pruebas de indicadores</td><td style="padding: 4px 5px;">Periodos sin lecturas, con lecturas en rango y con desviaciones.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS94</td><td style="padding: 4px 5px;" rowspan="3">Generar reporte ambiental con datos persistidos</td><td style="padding: 4px 5px;">QT-90</td><td style="padding: 4px 5px;">Consulta de datos del ambiente</td><td style="padding: 4px 5px;">Mediciones, desviaciones, alertas y actuaciones del periodo desde sus contextos.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-91</td><td style="padding: 4px 5px;">Documento del reporte</td><td style="padding: 4px 5px;">Reporte ambiental con sus indicadores y su huella.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-92</td><td style="padding: 4px 5px;">Pruebas del reporte</td><td style="padding: 4px 5px;">Reporte con datos y sin datos en el periodo.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">TS95</td><td style="padding: 4px 5px;" rowspan="3">Generar reporte de trazabilidad de lote</td><td style="padding: 4px 5px;">QT-93</td><td style="padding: 4px 5px;">Relaciones del lote</td><td style="padding: 4px 5px;">Materias primas, equipos, personal y contenedores del lote desde Product Batch.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-94</td><td style="padding: 4px 5px;">Documento de trazabilidad</td><td style="padding: 4px 5px;">Reporte con la línea de tiempo del lote.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-95</td><td style="padding: 4px 5px;">Pruebas de trazabilidad</td><td style="padding: 4px 5px;">Lote liberado, lote rechazado y lote inexistente.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS96</td><td style="padding: 4px 5px;" rowspan="2">Generar reporte de inventario</td><td style="padding: 4px 5px;">QT-96</td><td style="padding: 4px 5px;">Datos de inventario</td><td style="padding: 4px 5px;">Stock de materias primas y lotes de todo el laboratorio o de un ambiente.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-97</td><td style="padding: 4px 5px;">Documento y pruebas</td><td style="padding: 4px 5px;">Reporte de inventario con sus pruebas.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS97</td><td style="padding: 4px 5px;" rowspan="2">Generar reporte de mantenimiento</td><td style="padding: 4px 5px;">QT-98</td><td style="padding: 4px 5px;">Intervenciones de los equipos</td><td style="padding: 4px 5px;">Mantenimientos registrados por equipo en el periodo.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-99</td><td style="padding: 4px 5px;">Documento y pruebas</td><td style="padding: 4px 5px;">Reporte de mantenimiento con sus pruebas.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">TS98</td><td style="padding: 4px 5px;" rowspan="2">Exportar reportes en formato PDF</td><td style="padding: 4px 5px;">QT-100</td><td style="padding: 4px 5px;">Escritor de PDF</td><td style="padding: 4px 5px;">ReportDocumentWriter que genera el PDF de cada tipo de reporte.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-101</td><td style="padding: 4px 5px;">Descarga y pruebas</td><td style="padding: 4px 5px;">Contenido del reporte en /reports/{reportId}/content con sus pruebas.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="1">TS99</td><td style="padding: 4px 5px;" rowspan="1">Consultar reportes generados mediante la API</td><td style="padding: 4px 5px;">QT-102</td><td style="padding: 4px 5px;">Lista y detalle de reportes</td><td style="padding: 4px 5px;">Reportes del laboratorio con su tipo, periodo, autor y huella, con 403 y 404.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Web Application</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US109</td><td style="padding: 4px 5px;" rowspan="2">Configurar y consultar la luminosidad de un ambiente</td><td style="padding: 4px 5px;">QT-103</td><td style="padding: 4px 5px;">Catálogo de métricas por dispositivo</td><td style="padding: 4px 5px;">LUMINOSITY para el dispositivo ambiental y el monitor de contenedor, con su prueba.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-104</td><td style="padding: 4px 5px;">Perfil, monitoreo e historial</td><td style="padding: 4px 5px;">Umbrales de luminosidad del ambiente, lectura en su tarjeta y gráfico en el historial.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">US110</td><td style="padding: 4px 5px;" rowspan="3">Saber si un contenedor está abierto o cerrado</td><td style="padding: 4px 5px;">QT-105</td><td style="padding: 4px 5px;">Estado de la cerradura</td><td style="padding: 4px 5px;">Modelo ContainerLock con los movimientos SERVO_OPEN y SERVO_CLOSE de los últimos 7 días.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-106</td><td style="padding: 4px 5px;">Tarjeta y resumen</td><td style="padding: 4px 5px;">Estado abierto, cerrado o desconocido en cada contenedor y resumen sobre ellos, en inglés y español.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-107</td><td style="padding: 4px 5px;">Actualización y pruebas</td><td style="padding: 4px 5px;">Lectura cada 30 segundos con la pestaña visible y pruebas unitarias.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US111</td><td style="padding: 4px 5px;" rowspan="2">Regenerar la API key de un Edge Gateway</td><td style="padding: 4px 5px;">QT-108</td><td style="padding: 4px 5px;">Regeneración con confirmación</td><td style="padding: 4px 5px;">Acción de regenerar en el detalle del Edge Gateway, solo para el responsable de calidad.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Guzmán Cabrejos, Yaku Mateo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-109</td><td style="padding: 4px 5px;">Diálogo de la nueva clave</td><td style="padding: 4px 5px;">Diálogo que muestra la clave una sola vez y explica cómo vincular el Edge en su dashboard.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US112</td><td style="padding: 4px 5px;" rowspan="2">Conocer la recurrencia de una alerta</td><td style="padding: 4px 5px;">QT-110</td><td style="padding: 4px 5px;">Recurrencia en la Web Application</td><td style="padding: 4px 5px;">Aviso ALERT_RECURRED y última desviación en el detalle de la alerta.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-111</td><td style="padding: 4px 5px;">Recurrencia en la Mobile Application</td><td style="padding: 4px 5px;">Aviso de recurrencia, última desviación y filtro de alertas por luminosidad.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Mobile Application</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US87</td><td style="padding: 4px 5px;" rowspan="2">Recibir una notificación push por una desviación</td><td style="padding: 4px 5px;">QT-112</td><td style="padding: 4px 5px;">Registro del token del dispositivo</td><td style="padding: 4px 5px;">Firebase Messaging en la aplicación Flutter y envío del token al iniciar sesión.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">To-do</td></tr>
<tr><td style="padding: 4px 5px;">QT-113</td><td style="padding: 4px 5px;">Recepción de la notificación</td><td style="padding: 4px 5px;">Notificación de la alerta en primer y segundo plano que abre su detalle.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Lopez Roman, Franco Mauricio</td><td style="padding: 4px 5px;">To-do</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US88</td><td style="padding: 4px 5px;" rowspan="2">Recibir un correo ante una desviación crítica</td><td style="padding: 4px 5px;">QT-114</td><td style="padding: 4px 5px;">Plantilla del correo</td><td style="padding: 4px 5px;">Correo con la variable, el valor, el ambiente y el enlace a la alerta.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-115</td><td style="padding: 4px 5px;">Preferencia de correo</td><td style="padding: 4px 5px;">Activar o desactivar el correo de alertas críticas desde las preferencias.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Torres Apolinario, Giovany Smith</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">US113</td><td style="padding: 4px 5px;" rowspan="2">Recuperar la contraseña desde la aplicación móvil</td><td style="padding: 4px 5px;">QT-116</td><td style="padding: 4px 5px;">Solicitud del código</td><td style="padding: 4px 5px;">Pantalla de recuperación desde el inicio de sesión que pide el usuario o el correo.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-117</td><td style="padding: 4px 5px;">Restablecimiento y pruebas</td><td style="padding: 4px 5px;">Código y nueva contraseña con los mensajes de error, en inglés y español, y pruebas.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Huapaya Galindo, Dyron</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Embedded Applications</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">MS16</td><td style="padding: 4px 5px;" rowspan="3">Mantener el control local sin Internet</td><td style="padding: 4px 5px;">QT-118</td><td style="padding: 4px 5px;">Evaluación local del perfil</td><td style="padding: 4px 5px;">Los nodos siguen evaluando su último perfil sin Edge ni Cloud.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-119</td><td style="padding: 4px 5px;">Actuación sin conexión</td><td style="padding: 4px 5px;">LED, buzzer, ventilador y servo responden aunque falle el envío al Edge.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-120</td><td style="padding: 4px 5px;">Pruebas en Wokwi</td><td style="padding: 4px 5px;">Simulación con el Edge detenido y recuperación al volver la conexión.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="2">MS17</td><td style="padding: 4px 5px;" rowspan="2">Medir la luminosidad del ambiente</td><td style="padding: 4px 5px;">QT-121</td><td style="padding: 4px 5px;">Sensor BH1750</td><td style="padding: 4px 5px;">Chip de Wokwi y lectura con DigitalLightIntensitySensor del framework 1.3.0.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-122</td><td style="padding: 4px 5px;">Promedio y envío</td><td style="padding: 4px 5px;">Promedio de 10 muestras enviado con la calidad de aire, fallo del sensor y pruebas de host.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">MS18</td><td style="padding: 4px 5px;" rowspan="3">Activar la alarma de intrusión en la oscuridad</td><td style="padding: 4px 5px;">QT-123</td><td style="padding: 4px 5px;">Vigilancia en la oscuridad</td><td style="padding: 4px 5px;">PIR armado solo por debajo de 50 lux y movimiento enviado al Edge.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-124</td><td style="padding: 4px 5px;">Sirena y LED</td><td style="padding: 4px 5px;">Sirena de bomberos de 600 a 1500 Hz y LED rojo parpadeando mientras haya movimiento.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-125</td><td style="padding: 4px 5px;">Pruebas y guía de estilo</td><td style="padding: 4px 5px;">Pruebas de host de la alarma y actualización de la guía de estilo del dispositivo.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Cutiri Agüero, Fabrizio Alexander</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">MS19</td><td style="padding: 4px 5px;" rowspan="3">Abrir el contenedor con una tarjeta RFID autorizada</td><td style="padding: 4px 5px;">QT-126</td><td style="padding: 4px 5px;">Lector RFID y servo en Wokwi</td><td style="padding: 4px 5px;">Lector RC522 y servo SG90 con las clases del framework.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-127</td><td style="padding: 4px 5px;">Apertura y cierre</td><td style="padding: 4px 5px;">Tarjeta autorizada que abre y cierra, cierre a los 2 minutos y acciones SERVO_OPEN y SERVO_CLOSE.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Baca Camargo, Vitaly Arturo</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-128</td><td style="padding: 4px 5px;">Acceso denegado y revisión</td><td style="padding: 4px 5px;">LED rojo y buzzer ante una tarjeta desconocida, pantalla de acceso y revisión del firmware.</td><td style="padding: 4px 5px;">5</td><td style="padding: 4px 5px;">Ruiz Madrid, Billy Jake</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;" colspan="8"><strong>Spike Stories</strong></td></tr>
<tr><td style="padding: 4px 5px;" rowspan="3">SP08</td><td style="padding: 4px 5px;" rowspan="3">Evaluación de persistencia offline y sincronización Edge-Cloud</td><td style="padding: 4px 5px;">QT-129</td><td style="padding: 4px 5px;">Investigar alternativas</td><td style="padding: 4px 5px;">Comparar el almacenamiento temporal en SQLite y la sincronización posterior.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-130</td><td style="padding: 4px 5px;">Prueba de concepto</td><td style="padding: 4px 5px;">Lecturas guardadas con Cloud detenido y sincronizadas sin duplicados al volver.</td><td style="padding: 4px 5px;">6</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
<tr><td style="padding: 4px 5px;">QT-131</td><td style="padding: 4px 5px;">Documentar la decisión</td><td style="padding: 4px 5px;">Decisión registrada en los ADR de sincronización del Edge Service.</td><td style="padding: 4px 5px;">4</td><td style="padding: 4px 5px;">Quiroz Caceres, Adrian Alonso</td><td style="padding: 4px 5px;">Done</td></tr>
</tbody>
</table>

#### 6.2.3.4. Development Evidence for Sprint Review

En este sprint el equipo completó las funciones de los dispositivos y las conectó de punta a punta: el Monitor de Ambiente mide la luz de la sala y activa una alarma de intrusión, el Monitor de Contenedor abre su cerradura solo con una tarjeta RFID autorizada, el Edge Service se vincula con su Edge Gateway y registra sus nodos desde un dashboard servido por HTTPS, y el Cloud REST API, la Web Application y la Mobile Application muestran la luminosidad de los ambientes, el estado de las cerraduras y la recurrencia de las alertas.

- **Web Application (v2.6.0 a v2.10.1):** se agregaron la creación de lotes desde la lista y la confirmación de su liberación con el nombre del lote, las sugerencias de variables monitoreadas en el formulario de parámetros BPM, los umbrales de monitoreo en el detalle de cada dispositivo IoT, la configuración y el historial de la luminosidad del ambiente, el estado abierto o cerrado de la cerradura de cada contenedor y el detalle del personal con su perfil y su actividad. También se reorganizaron las tarjetas del monitoreo sin espacios vacíos, se corrigieron los hallazgos de una prueba de punta a punta (recurrencia de alertas, regeneración de la API key del Edge Gateway, uso de dispositivos IoT del plan y perfil vacío) y los textos de la API key pasaron a indicar el dashboard del Edge.
- **Cloud REST API (v2.1.0 a v2.2.1):** el dispositivo ambiental puede enviar su luminosidad y el perfil del ambiente la evalúa; el registro de auditoría de un lote lista los consumos de materia prima; una alerta abierta que vuelve a desviarse después de normalizarse se registra como recurrente y se notifica otra vez; la API key de un Edge Gateway se puede regenerar y un Gateway que no puede conectarse recibe el motivo; el registro de dispositivos IoT respeta el límite del plan activo; y un perfil ambiental sin umbrales se rechaza. La versión 2.2.1 deja de crear restricciones CHECK sobre las columnas de los enums, que rechazaban los eventos de recurrencia de las alertas.
- **Mobile Application (v1.1.0 y v1.2.0):** se reorganizó la sección de telemetría con interruptores y tarjetas de lectura, se agregaron el filtro de alertas por variable (incluida la luminosidad), el aviso de recurrencia y la última desviación de una alerta, la recuperación de contraseña desde el inicio de sesión y un botón con etiqueta para abrir los filtros, y se unificaron con QualiTrack Web los nombres de los estados y acciones de las alertas, las unidades y los tipos de equipo, junto con el nuevo ícono de la aplicación.
- **Edge API (v1.1.0 a v2.0.0):** el documento OpenAPI se genera con flask-openapi3 y se publica con Swagger UI y otros visores; el Edge acepta la luminosidad del dispositivo ambiental y registra el motivo con el que Cloud rechaza al Gateway. En la versión 2.0.0 se agregó el dashboard para los técnicos de la estación, servido por HTTPS con Caddy, desde el que se vincula el Edge con su Edge Gateway, se registran los nodos que Cloud le asigna y se desvincula el Edge, que además se desvincula solo cuando Cloud rechaza su API key (ADR-0019 a ADR-0021).
- **Embedded Applications:** los dos nodos pasaron a la versión 1.3.0 del Modest IoT Nano Framework. El Monitor de Ambiente (v1.1.0 y v1.2.0) corrigió las fallas del sensor de calidad de aire, agregó el sensor de luz BH1750, que solo arma la vigilancia de movimiento con la sala a oscuras, y la alarma de intrusión con una sirena y el LED rojo parpadeando, y lee completa la configuración que entrega el Edge. El Monitor de Contenedor (v1.1.0 a v1.2.2) se simula en Wokwi con el lector RFID y el servo, abre y cierra la cerradura con una tarjeta autorizada e indica el acceso concedido o denegado, y enciende el ventilador cuando la temperatura pasa a advertencia o a crítica, primero por PWM con un servo indicador de su velocidad y desde la versión 1.2.0 con el actuador de relé del framework, como en su ejemplo SmartFactoryAlarm; la versión 1.2.2 ajusta la pantalla OLED a las franjas de color del panel y muestra completo el identificador del contenedor.

La Landing Page no tuvo cambios en este periodo: sigue publicada la versión 2.0.0 del cierre del Sprint 2. Las siguientes tablas presentan los 279 commits realizados en los repositorios de la organización desde el inicio del Sprint 3 (16 de noviembre de 2026) hasta su cierre (30 de noviembre de 2026), ordenados por fecha, junto con la rama en la que se realizaron: 69 de la Web Application, 21 del Cloud REST API, 43 de la Mobile Application, 71 del Edge API, 29 de la Embedded Application del Monitor de Ambiente y 46 de la Embedded Application del Monitor de Contenedor.

**Web Application** ([IoTech-2620-8741/qualitrack-web-app](https://github.com/IoTech-2620-8741/qualitrack-web-app))

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 128</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de la Web Application en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-create-and-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">361dd72</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(batches): extract the batch summary from the batch detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The product, environment, quantity and dates of a batch move to the batch-summary component, so the release and reject forms can show the same summary. The detail looks the same.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-create-and-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c43b6ed</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(batches): add New Batch action to production batches header</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Production Batches offers New Batch to operators and quality managers, also when the laboratory has no batches yet. It opens /​batches/​new, the same form as from a product, which here also asks for…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-create-and-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5812325</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(batches): keep batch number hint from overlapping quantity label</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Below about 1280 px the hint of the batch number takes two lines and was drawn over the Quantity label. Its field now grows to fit it.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-create-and-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1a5ab59</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(batches): show batch summary in release and reject forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The release and reject forms show the batch number with its status, and the summary of the detail: product, environment, quantity and start date. The back link names the batch, and the reject form…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-create-and-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">79c3306</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(batches): confirm release and rejection in a dialog naming the batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Neither a release nor a rejection can be undone, so before sending it the form asks on a dialog titled with the batch number, which also shows the product and the quantity; the confirm button names…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-create-and-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23ce7e4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #112</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​bpm-parameter-form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6ebb06a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(bpm-config): suggest monitored variables and autofill their unit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The parameter name offers the variables Quali​Track monitors (temperature, humidity, air quality and luminosity) in the language of the user, and picking one fills in its unit, so the same variable is…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​bpm-parameter-form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8d476aa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(bpm-config): show equipment name in parameter form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The form names the equipment whose range is being set, with its model and serial number, and its back link names it too; opened directly, it loads the equipment.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​bpm-parameter-form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1f530aa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(bpm-config): label actions Add parameter and Register</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The button of the BPM Config tab read "+ Parameter Name", the label of a field; it now reads Add parameter. The form registers the parameter, so its button reads Register, like the other register…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​bpm-parameter-form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">245c3b5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #113</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eaf7737</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): accept MAC addresses and reject malformed ones in device registration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The serial number of an Io​T device refused a MAC address such as 24:6F:28:AA:10:01, the example of the field itself, and took a malformed one such as 20.7B.30.33.Z5.99 as a serial number. A…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">91689ef</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): replace Edge jargon in device registration copy</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The subtitle and the identifier hint of the device form said "the identity Edge uses to recognise it"; they now say that the readings of the device arrive with its identifier.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e800805</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): ask for the environment when registering equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Like the Io​T device and Edge Gateway forms, the equipment form offers the environment where the equipment is installed, optional, and locates it right after registering it. If locating fails, the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2b1bed2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): preselect the current environment in the location form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The location form of the equipment detail started empty although the equipment was already in an environment; it now starts on that environment, and stays on the new one after a move.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b737558</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): explain what is missing on Move and Register change</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Move and Register change were disabled without saying why. They stay usable and say what is missing: an environment, an environment other than the current one, or the new status. The environment…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d9df8b4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): title register screens like their menu entries</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The forms were titled New Equipment and New Io​T Device while the side menu, the list buttons and the browser tab say Register Equipment and Register Io​T Device.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7140bda</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #114</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dc409d8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #115</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​hints-and-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d49d3f5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(ra): tell what is missing before generating and label the preview action</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Generate PDF and the preview stayed disabled until a batch, an equipment or a period was chosen, without saying so. A line beside them now says which one is missing. The preview was an icon whose…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​hints-and-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eca1d91</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): explain usable stock and physical balance columns</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Each stock column of the raw material table has a help button whose tooltip says what it counts: the usable stock is the remaining balance of released receipts that have not expired, and the physical…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​hints-and-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22e1784</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(inventory): rename Previous balances and New material actions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The button that opens the import of balances from before Inventory read Previous balances; it now reads Import previous balances. New material reads Register material, the title of the form it opens.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​hints-and-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">908546e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(laboratory): show staff emails under the name and rename Add Staff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">At 1024 px the email column was so narrow that emails broke in the middle of a name (andrea.salaza /​ r@senkalab.te /​ st). The email now goes under the name, wrapping only before its @, which frees a…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​hints-and-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">441b9e9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(shared): reserve the side menu width from the first render</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Opening an inner page directly or reloading it drew the content at the left edge and then slid it right while the side menu opened, so titles and labels were cut under the menu for a moment, longer…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​hints-and-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29f8e29</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #116</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.6.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b88d6b3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.6.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">81d76c3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): open environmental profiles on the environment of the link</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e445b4f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): read the monitoring profile of Io​T devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">472c576</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): show monitoring thresholds instead of BPM limits on Io​T devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4db8838</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(bpm-config): stop suggesting monitored variables as process parameters</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1183839</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(bpm-config): point Io​T devices to their thresholds instead of the form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4713583</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(equipment): add the monitoring profile to the frontend diagram</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">92dd3ac</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): show not configured only for a device without a profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">abe5a22</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #119</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.7.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e526eac</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.7.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3de2abc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): clear the BPM limits of the previous equipment while the next ones load</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">18ecfb4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): read the thresholds of a moved device before its maintenance history</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">773f95c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): drop a late profile error once another equipment is open</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">153f637</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): say when an environmental profile has no thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4c4483b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(bpm-config): show the form only once the equipment is known</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b4ea524</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(equipment): check the status and message of a failed profile read</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4ba69bd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): pin the preferred environment when a link is outside the laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5961120</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(equipment): describe the limits each kind of equipment shows in its detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3c019ea</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #122</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">841e428</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): configure and chart the luminosity of the environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The environmental device reports the luminosity of the room since the platform 2.1.0 and the Environment Monitor 1.1.0. Each metric of the catalog now lists every device type that reports it, so the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c8f3b15</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): show the luminosity of the room on the environment card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The environment card of the monitoring view lists its readings like the container cards, so it shows the latest luminosity next to the air quality, and drops a duplicated documentation block of the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7be775f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the luminosity of the environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​monitoring-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">35308a8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): lay the monitoring cards out without empty space</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Each container monitor becomes a full-width row whose readings, RFID tag and last action sit side by side instead of five stacked boxes, and the readings of the last row grow to fill the width at any…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​monitoring-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d3e7880</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the layout of the monitoring view</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.8.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9364180</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.8.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d24d981</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(ca): show an alert that deviates again and its latest deviation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The platform notifies ALERT_​RECURRED when the condition of an open alert had returned to normal and deviated again, and returns the value of the latest deviation (last​Recorded​Value). The bell tells…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dae0301</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): regenerate the API key of an Edge Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A key was generated only once, so a station that lost it needed a new Gateway. The detail of a Gateway that already has a key offers to regenerate it: after a confirmation that the current key stops…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7db72f6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(ra): show the Io​T devices of the laboratory against its plan</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The platform refuses an Io​T device beyond the allowance of the plan (Standard Lab: 5). The subscription card of the dashboard shows the Io​T devices against that allowance ("6 of 5") and warns when no…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">564f15b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): do not save a profile without thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Saving the thresholds with no metric enabled created a profile version without thresholds, which the devices ignore. The editor now asks for at least one metric, and the platform refuses an empty set…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ed4614c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the fixes of the end-to-end test (#127)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.9.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">39e7c37</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.9.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-lock-state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1081300</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): read the lock of a container from its servo actions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Container​Lock tells whether the lock is open, closed or unknown from the last SERVO_​OPEN or SERVO_​CLOSE the node executed, what opened it (an RFID tag or a rule) and a movement that failed after it…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-lock-state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">19f2d45</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): show whether each container is open in the monitoring view</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Each container card shows its lock from the actions of the last 7 days, so a fan action after an opening no longer hides it, and the open containers and the unknown locks are named above them. The…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-lock-state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fbee763</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): add the lock of the containers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">81e430f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): show the photo of each staff member beside their name</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A new staff avatar shows the photo of the member, or their initials when there is none. The profile store downloads each photo once per session and releases them when another person signs in. Only…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d434576</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): gather profile and activity in the staff detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">- The staff detail shows the photo, name, job title and e-mail, the access, status and activity summary, the profile for the quality manager, and the activity history, instead of linking to two other…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fc75286</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(routes): expect the staff profile and activity to open the staff detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The former addresses of the profile and the activity of a staff member now redirect to their detail in Laboratory; the spec loads the profile routes to check it.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail-boundaries</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">119fb5f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(laboratory): read the profile and activity of the staff through its own layers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The staff detail read the profile and photo through the Profile store and the activity through the Reporting &amp; Audit store, and the staff list used an avatar of Profile, which broke the rule that a…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail-boundaries</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7e166d7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(profile,ra): remove the staff profile and activity left without use</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">With the staff detail reading them through Laboratory, nothing used the staff profile and photo of the Profile store and API, nor the staff activity of the Reporting &amp; Audit store, its audit log call…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail-boundaries</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b71a553</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(diagrams): show the staff detail and its anti-corruption layers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Laboratory gains the profile and activity layers, the avatar and the detail with its filters; Profile and Reporting &amp; Audit lose the staff pages and their code, and note the redirects to the detail.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail-boundaries</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d514b40</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): add the staff detail and its anti-corruption layers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.10.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d7b7210</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.10.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Package and lockfile versions 2.10.0 and the dated changelog.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​edge-gateway-dashboard-texts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6264a3f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): point the Edge Gateway API key texts to the Edge dashboard</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Since Quali​Track Edge Service 2.0.0 the Edge no longer reads CLOUD_​DEVICE_​ID and CLOUD_​API_​KEY from its .env: a technician links it in its dashboard with the fields DEVICE ID and API KEY. The API key…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​edge-gateway-dashboard-texts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">69d63ad</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): add the Edge Gateway API key texts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.10.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201f194</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.10.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Package and lockfile versions 2.10.1 and the dated changelog.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
</tbody>
</table>

**Cloud REST API (Backend)** ([IoTech-2620-8741/qualitrack-platform](https://github.com/IoTech-2620-8741/qualitrack-platform))

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 129</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits del Cloud REST API en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">276d9fa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): accept luminosity from the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">56fe713</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover the luminosity of the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5951a05</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover the luminosity synchronized by an edge gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d6b111e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(tracking): document luminosity in the environment telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a54ae6b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover the luminosity rules of the container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2a2d7fb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #43</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">68edcbe</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​backend-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c5f0997</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(ra): list the raw material usages in the audit log of a batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​backend-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">537d020</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(ra): correct the Javadoc that did not match the code</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​backend-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">81e9b65</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #46</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.1.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d47d3c9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.1.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e9ddb68</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(ca): notify an alert that deviates again after its condition returned to normal</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A new deviation joined the open alert without any notice when the condition had already returned to normal, and the alert kept showing the value it was opened with. The deviation now recurs the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">10872c6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(iam): replace the API key of an Edge Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A key could be generated only once, so a station that lost it needed a new Gateway. POST /​laboratories/​{laboratory​Id}/​edge-gateways/​{equipment​Id} /​api-key/​rotations returns a new key once (no-store)…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">829db19</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(iam): tell a Gateway with a valid key why it cannot connect</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A Gateway in maintenance, out of service, inactive or without an environment got 401 Invalid Edge Gateway credentials, although its key was right. The API key filter now answers 403…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b3ef588</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): limit the Io​T devices of a laboratory to its plan</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The plan equipment allowance (Standard Lab: 5, Enterprise: unlimited) was shown but never applied. Registering an environmental device or a container monitor beyond the allowance of the active plan…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">980a518</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): refuse a profile without thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Saving an empty set of thresholds created a profile version with none: the devices ignore it and keep applying the previous one, while the cloud evaluated nothing. The thresholds of an environment or…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a3682ec</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the fixes of the end-to-end test (#49)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">98d1d56</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​enum-check-constraints</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">53ca69f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(shared): create no CHECK constraint on the values of enum columns</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Hibernate wrote every enum column with CHECK (column IN (...)), or BETWEEN 0 AND n for an ordinal, and ddl-auto never updates them. The platform 2.2.0 added DEVIATION_​ALERT_​RECURRED and…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​enum-check-constraints</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d6ec387</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the enum CHECK constraints fix (#52)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.2.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">660ef9b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.2.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30/11/2026</td>
</tr>
</tbody>
</table>

**Mobile Application** ([IoTech-2620-8741/qualitrack-mobile-application](https://github.com/IoTech-2620-8741/qualitrack-mobile-application))

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 130</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de la Mobile Application en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cb41ab1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): choose the device from a card and show the readings with their range</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7455411</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(tracking): remove the deviations list from the telemetry dashboard</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-lecture-card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dd4be3c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(common): share the range bar of the readings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-lecture-card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5540801</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(compliance): draw each alert against the range of its device's profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-lecture-card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">20a2ab9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(command-center): draw the home alerts with the shared range bar</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-lecture-card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9d10aac</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): read each telemetry reading on its own</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-dashboard-view-switch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9385d13</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(command-center): erase the tittles for the view switch icons</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-telemetry-section-into-switches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1b9da33</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): switch between the current readings and the live stream</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">18/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-telemetry-section-into-switches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">373dbb7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(command-center): name the icons of the home view switch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">18/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​compliance-alerts-filters</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">609d754</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(compliance): filter the alerts by variable</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">18/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-recurrence</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29e42c6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(compliance): tell an alert that deviates again and its latest deviation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The platform 2.2.0 notifies ALERT_​RECURRED when the condition of an open alert had returned to normal and deviated again, and returns the value of the latest deviation (last​Recorded​Value). The…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-recurrence</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d073083</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(compliance): filter the alerts by luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The variable filter of the alerts offered air quality, humidity and temperature only, so the luminosity alerts of the containers, and of the environment since the platform 2.1.0, could not be…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-recurrence</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ad6d57b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(i18n): remove the unused string of the connected devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-recurrence</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bf76181</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: check the API mapping against the platform 2.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-recurrence</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bdb4721</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(i18n): check the placeholders with a string the app uses</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-recurrence</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7d48505</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: add the changelog and the license of the app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">CHANGELOG.md follows Keep a Changelog with the versions 0.1.0 and 1.0.0 and the unreleased changes, and LICENSE.md is the proprietary license of Io​Tech, as in the other Quali​Track repositories. The…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a38465e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Version 1.1.0 (build 2) in pubspec.yaml and the About screen, and the dated changelog.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​launcher-icon</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a83133b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(app): use the Quali​Track shield as the launcher icon</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The default Flutter icon is replaced by the Quali​Track shield on a white adaptive background, taken from the test environment app (Experimentos c22c595). Only the generated Android resources come…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-material-names</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">348d465</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(inventory): give the material name two lines and put the stock badge under the code</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alerts-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7d592e1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(compliance): name the date of the alert detail header and show how long the alert is open</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alerts-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e769d91</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(compliance): say what the deviations count of an alert card counts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alerts-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">19eb400</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(compliance): give the location of an alert card two lines</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alerts-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ed41968</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(compliance): show the latest deviation of an alert only in its technical inspection</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Since 1.1.0 the technical inspection shows the latest deviation of an incident with its value and time, so the header no longer repeats its date: it keeps how long an open alert has been open. The…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-vocabulary</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a110dbb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(i18n): name the alert states and actions as Quali​Track Web does</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4ba8680</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(command-center): call the pending and in-progress batches open instead of awaiting QA</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7c6cef4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(command-center): say what to check for the devices that require review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">047fac4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): say what to check when a device requires review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8bb7f91</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): show how long ago a device last communicated</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">78cc369</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(command-center): keep the whole review hint with large text</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​translated-values</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fc2359e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(i18n): show the quantity unit "units" in the language of the app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​translated-values</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cad451b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): name the known equipment types in the language of the app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​translated-values</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a55574d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(inventory): show each stock quantity whole in Spanish</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​filter-button</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2566310</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(common): open the list filters from a labeled button in the summary card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​filter-button</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f023904</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(common): remove the filter FAB menu that covered the lists</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​filter-button</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e44ff5f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(common): let screen readers choose a filter in the sheet</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​filter-button</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">60ff4a0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(common): show the whole filter name beside the Filter button</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​shorter-texts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0efbe74</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(i18n): shorten the Spanish batch search hint and maintenance tab</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​password-recovery</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2111026</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(iam): request a password recovery code and reset the password through the API</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​password-recovery</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c4f32f2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(iam): recover the password from the sign-in screen</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​password-recovery</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5923b8c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: translate the API mapping into English</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The routes, fields and codes stay as they are; only the prose, the headings and the table notes change language.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​password-recovery</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">795342b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: map the password recovery endpoints the app now uses</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The app recovers the password from the sign-in screen, so password-recovery-requests and password-resets move from the endpoints the app does not use to the iam rows, with their bodies and answers as…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">62e803f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5dcf9a4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ci: verify the pull requests into main</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The ruleset of main and develop requires the verify check, but the workflow only ran for feature pull requests into develop, so a release pull request into main waited for it forever. It now runs for…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
</tbody>
</table>

**Edge API (Edge Service)** ([IoTech-2620-8741/qualitrack-edge-service](https://github.com/IoTech-2620-8741/qualitrack-edge-service))

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 131</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits del Edge API en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">78cbd56</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): accept luminosity from the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9f5c6b4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover the luminosity of the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7a93dfb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(tracking): document luminosity in the environment readings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eaae261</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(requirements): add flask-openapi for enhanced API documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e7f9a39</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): integrate flask-openapi for IAM route documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0255b04</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): update health check route to use flask-openapi for improved documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c1e10ad</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(api): refactor device enrollment route to use flask-openapi for improved API documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">10bf650</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): enhance tracking routes with flask-openapi tags for improved documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">aff1b37</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): migrate Flask app to use Open​API for enhanced API structure and documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0162b88</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sync): apply the metric rule of the cloud in the fake cloud</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ed32bd5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): reject a luminosity that is not a number</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">396fb51</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(tracking): keep device_​types as the only rule of who reports a metric</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bdcd433</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(tracking): name the luminosity in the environment reading texts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9890646</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover an action caused by the luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2c1d6ca</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sync): send every metric of the environmental device in the synchronization test</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e755faa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): check that an invalid reading stores nothing</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">291a602</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(tracking): name the node types that report the luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">75e3cb5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(tracking): state the luminosity type and the update order</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07aebaf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sync): check that the Edge reports only what the cloud accepts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8993e3d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): reject a negative luminosity of the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">40f46b8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(deps): update flask-openapi to version 4.2.0 in requirements.txt</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d428cfc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): update Open​API integration with security schemes and enhanced documentation options</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b1d3596</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(app): update Open​API integration with security schemes and enhanced documentation options</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dd34d4b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): implement sign-in endpoint with request validation and error handling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f32689d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): implement health check endpoint with detailed response model</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">abbc2cc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): enhance device enrollment endpoint with improved request and response models</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2e8ce76</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): implement endpoints for environmental and container readings, and actuation events</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ae3c5b9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): enhance telemetry request models and improve validation for environmental and container readings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dfe7913</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): improve request validation and error handling for device enrollment and sign-in endpoints</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e4e2e18</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(app): add validation error callback to keep the error contract</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Replace the default 422 of flask_​openapi3 with the project's 400/​401 responses per bounded context. Add docstrings to the new helpers.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bf3b4f3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(iam): show sign-in request body in Swagger</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Declare the typed body parameter so flask_​openapi3 documents and validates it. Move the 415 check to a before_​request hook and add docstrings.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e7b0c81</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(sync): show enroll request body in Swagger</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Declare the typed body parameter, remove manual JSON parsing, move the 415 check to a before_​request hook and add docstrings.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7af3400</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): show telemetry request bodies in Swagger</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Declare the typed body parameter in the three POST endpoints, remove the manual _​parse helper, move the 415 check to a before_​request hook and add docstrings.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">af98903</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(sync): answer the enrollment with its typed errors and keep no-store</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The enrollment caught every exception and guessed the status from the message or from the cached registry: a cached node of another type, without environment or not operational got 409 instead of…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5587a2b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(app): document the validation errors as 400 instead of 422</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The validation callback never answers 422, but flask-openapi3 documented a 422 response on every route. validation_​error_​status=400 keeps the routes' own 400 schema. The imports are grouped and split…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">20078d7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(interfaces): restore the story references of the routes</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The routes keep the names the Requirements Traceability Matrix cites (sign_​in_​device, check_​health) and their docstrings name the stories (TS53-TS59), ADR-0017 and ADR-0018 again; flask-openapi3…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">48b936b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: document the Open​API viewers and the APIBlueprints</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The README lists flask-openapi3 and where the Open​API document and its viewers are served; the class diagram shows the APIBlueprints and create_​app returning Open​API.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1feb17a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the Open​API document of the routes (#42, #45)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6bb6cb8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): set the version of the Open​API document to 1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">699d3c6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​gateway-refusal-reason</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5300d51</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(shared): log the reason the cloud gives for a refused Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The platform answers 403 with the reason when a Gateway with a valid key may not connect (in maintenance, out of service, inactive or not placed in an environment). The cloud session now adds that…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​gateway-refusal-reason</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fb57709</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): regenerate a lost API key and the 403 of a Gateway that cannot connect</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​gateway-refusal-reason</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c89c26b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the reason of a refused Gateway (#48)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13b5713</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): set the version of the Open​API document to 1.1.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cf65948</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.1.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">87ccba5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared): let the cloud session take, drop and report the Gateway credentials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fde5386</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared): wait for the Gateway link before synchronizing and report it</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">570fe79</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(shared): keep the synchronization thread alive when the link check fails</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0e8a28c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared)!: start the Edge without the credentials of its Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">BREAKING CHANGE: CLOUD_​DEVICE_​ID and CLOUD_​API_​KEY are no longer read; link the Edge Gateway in the dashboard.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01be7cb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): order the unreleased sections as Keep a Changelog</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f5d7c02</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(sync): keep the link of the Edge with its Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c5d2d89</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(sync): link the Edge with its Gateway and drop the link the cloud rejects</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a3176cf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(adr): record the link of the Edge from the dashboard</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">65d427a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(sync): expose the Gateway rejection time as a read-only property</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ec68807</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(dashboard): sign in operators with the credentials of the Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f6173eb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): never bring back a session that was signed out</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">533f78d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(dashboard): link the Edge and sign in from a single page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2cb4bac</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): let browsers send the origin of the dashboard forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0cd21c4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(dashboard): register the nodes and unlink the Edge from the dashboard</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7b27f36</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: record the registration of the nodes and the dashboard context</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f6aa16f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">build​(docker): serve the dashboard over HTTPS through Caddy</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e862519</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ci: check the dashboard over HTTPS and the nodes on port 5000</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">af0a843</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(adr): record the HTTPS dashboard behind Caddy</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13b8dda</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(sync): stop sending the key of a link that another process dropped</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">41034ee</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): never bring back the sessions of a dropped link</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e8fe8fd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ci: send a dashboard form through Caddy</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4f9581b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: fix the cloud URL setting and record the link in the health contract</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">874be21</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(dashboard): reach Sync and IAM only through anti-corruption layers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The dashboard imported the application services and errors of Sync and the Device​Type of Tracking, and its web layer took the services of IAM, Sync and Shared from app.extensions, against rule E3 of…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">38288b5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): keep no API KEY in the sessions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Each operator session kept the DEVICE ID and the API KEY of the Gateway in memory only to check, on every request, that the link had not changed. The moment of the link already tells it: Sync gives…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">63ac516</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): let the session cookie work over plain HTTP in development</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The session cookie was always Secure, so in development, where the dashboard answers over plain HTTP on the address of the station, the browser dropped it and the operator could not sign in except on…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v2.0.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">de2f817</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(release): prepare v2.0.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Version 2.0.0 of the Open​API document and the dated changelog, with the pull request of the dashboard in its entries and a summary of the major version.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
</tbody>
</table>

**Embedded Application (Environment Monitor)** ([IoTech-2620-8741/qualitrack-embedded-environment-monitor](https://github.com/IoTech-2620-8741/qualitrack-embedded-environment-monitor))

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 132</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de la Embedded Application del Monitor de Ambiente en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c991be9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(sensors): add BH1750 light sensor, send luminosity and watch motion only in the dark</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">21d595d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sensors): cover the luminosity, the BH1750 faults and the motion watch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">92b9f17</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: document the BH1750 light sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2be815f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sensors): cover the luminosity, the BH1750 faults and the motion watch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">69f1fb2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">build​(wokwi): add the Wokwi chips API header of the BH1750 chip</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ea58d02</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">build​(wokwi): add the BH1750 custom chip compiled to Web​Assembly</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f93fe38</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">build​(wokwi): add wokwi.toml to run the simulator from CLion and VS Code</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​air-quality-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30d6463</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(air-quality-sensor): add air quality sensor fault and recovery coverage</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​air-quality-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dea5a7f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(air-quality-sensor): prevent stale air quality readings during sensor faults</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​air-quality-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">676ba7f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(air-quality): verify air quality reporting during sensor faults</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​air-quality-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5752a80</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(air-quality): stop air quality alarms during sensor faults</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​air-quality-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">aad6371</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(air-quality): verify air quality alarm handling during sensor faults</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​air-quality-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fc623f8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(device): extract scheduler and network timing constants</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​framework-1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b752b8a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(framework): run the node on the Modest Io​T Nano Framework 1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The framework 1.3.0 compiles on the ESP32 cores 3.x and 4.x again. Since 1.2.0, Telemetry​Package asks for write​(Telemetry​Writer&amp;) instead of serialize​(Json​Document&amp;), so Environment​Reading writes its…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​framework-1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">90f3c8c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test: build the host tests against the framework 1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">run_​all.sh downloads the framework v1.3.0 and also links Json​Telemetry​Writer, Json​Parser and Diagnostics​Telemetry​Package, which Device and Http​Gateway​Client need since 1.2.0. The fake Arduino.h of…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​framework-1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dd1c03d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ci: compile the sketch with the framework 1.3.0 and Arduino​Json</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​framework-1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eb5240f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): build, simulate and test the node with the framework 1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​framework-1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">abd2f9c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the move to the framework 1.3.0 (#9)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26f1e18</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: describe the readings sent during an MQ-135 fault</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​light-sensor-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6b30f92</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the light sensor (#10) and the MQ-135 fault fixes (#8)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​light-sensor-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">00c6d19</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): name the Edge 1.1.0 and the luminosity thresholds of the profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b3db930</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​long-edge-configuration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f8402f7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(sketch): read the configuration of the Edge whole with the HTTPClient of the core</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The Http​Gateway​Client of the framework keeps 511 bytes of a response. The configuration of an environment with the air quality and luminosity thresholds is longer (589 bytes from an Edge in…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​long-edge-configuration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d594d41</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(edge-configuration): apply a configuration longer than the response buffer of the framework</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​long-edge-configuration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">245c251</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): explain why the node reads its configuration with the HTTPClient of the core</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​long-edge-configuration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">217fa50</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the configuration read whole (#15)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​motion-siren</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">11deccf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(alarm): sound a siren and blink the LED red on a motion in the dark</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A motion in the dark now starts an intrusion alarm instead of a single 3 k​Hz beep: the buzzer sounds a fire-truck siren (600 to 1500 Hz and back every two seconds, in 100 ms steps) and the RGB LED…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​motion-siren</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7a39f8d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: describe the intrusion alarm</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6c1fb42</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
</tbody>
</table>

**Embedded Application (Container Monitor)** ([IoTech-2620-8741/qualitrack-embedded-container-monitor](https://github.com/IoTech-2620-8741/qualitrack-embedded-container-monitor))

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 133</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de la Embedded Application del Monitor de Contenedor en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9ae759a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore: remove unused diagram.json file</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cd7da12</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat: add initial diagram.json for Wokwi simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f5c7f78</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat: add wokwi.toml configuration for simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d769b60</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(gitignore): add  Container​Monitor/​build,  Container​Monitor/​secrets.h  and .vscode/​</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2e456d9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat: add wokwi-api.h header file for Wokwi simulation API</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">73283ae</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat: add bh1750.chip.wasm binary file for Wokwi simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2654ef2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat: enhance Wokwi API with string handling and memory read functions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2044cfc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: update CHANGELOG for Wokwi simulation enhancements and README improvements to 1.0.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a0c35f9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: update README with Wokwi simulation instructions and configuration details</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ca5a690</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat: update bh1750.chip.wasm binary for Wokwi simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f3aeae0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: pin the ESP32 core to 3.3.13</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8df949b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): move the Wokwi simulation to Unreleased</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f4d4552</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(gitignore): drop rules already covered by build/​ and **/​secrets.h</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​wokwi-simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">65b1887</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): add the bash command to rebuild the BH1750 chip</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Both commands now pass -O2 -s, which rebuilds the versioned wokwi/​bh1750.chip.wasm byte for byte with wasi-sdk 34; without them the build keeps the debug sections (63 KB instead of 7 KB).</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​add-RFID</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">33a5791</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(diagram): add RFID component and update connections</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​add-RFID</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5082b29</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(secrets): add additional authorized RFID tag to the configuration to simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​add-RFID</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c973ab7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(servo): add Monitor​Servo for Wokwi compatibility</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">- Created a local servo wrapper using the ESP32Servo library to ensure the servo moves correctly in the Wokwi simulator. It remains fully compatible with real ESP32 hardware.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​add-RFID</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c108f48</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(servo): integrate Monitor​Servo for enhanced locking mechanism</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​fan-driver</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1b71727</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(fan): drive the fan with PWM at half speed for ventilation and full speed for cooling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​fan-driver</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">408cb08</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(fan): show the fan speed on a servo with the Rules​Engine of the framework v1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​rfid-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2768e5d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(servo): keep the Servo​Motor of the framework for the lock</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Monitor​Servo needed ESP32Servo, which libraries.txt did not list, so the project no longer compiled in Wokwi ("ESP32Servo.h: No such file or directory"). The Servo​Motor of the framework with the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​rfid-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">283b424</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(diagram): power the servo from VIN and authorize the Blue Card by its UID</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The SG90 of the container takes 5 V (README and report 5.6), so the servo is powered from VIN again; Wokwi does not need 3V3. The Blue Card of the MFRC522 gets the authorized UID DE:AD:BE:EF in…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​rfid-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b296c0f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): try the tags with the MFRC522 reader of the Wokwi circuit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​rfid-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c49075d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the RFID reader of the Wokwi circuit (#6, #7)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​framework-1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d636714</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(framework): run the node on the Modest Io​T Nano Framework 1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The framework 1.3.0 compiles on the ESP32 cores 3.x and 4.x again, and it changed three things the sketch used since 1.0.0: - Telemetry​Package asks for write​(Telemetry​Writer&amp;) instead of…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​framework-1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e2b7ac8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): build and simulate the node with the framework 1.3.0 and Arduino​Json</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​framework-1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bad43a9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the move to the framework 1.3.0 (#8)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​fan-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ab2ee2f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: wrap the fan notes of the README and number the fan changes (#9)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Two README paragraphs of #9 went past 120 characters, and the note on the fan pin no longer cites report section 5.6 for GPIO 12, since the report moves to GPIO 26 as well. The changelog entries of…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e83b36d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">84135e2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): say that the Edge API keeps its fields in 1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​relay-actuator</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a40b6c0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(relay): replace pwm fan control with relay actuation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​relay-actuator</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6692836</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(wokwi): add ventilation relay to wokwi simulation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​relay-actuator</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cc0050d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(fan): switch the fan with the relay actuator as active high</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Wokwi has no fan, so the relay module stands in for it: drop the pnp transistor attribute, which made the relay close while the Relay​Actuator kept the fan off, and label the module as the fan. Report…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​relay-actuator</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9ab6b8c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(fan): describe the on and off fan and its relay in Wokwi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The README and the changelog still described the PWM speeds and the fan gauge servo on GPIO 32.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​relay-actuator</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e6d0ff9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): add the pull request number of the relay fan</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rfid-lock-toggle</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">57dec67</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat: implement RFID lock toggle functionality and feedback mechanism</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rfid-lock-toggle</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8c5269c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(lock): close the lock only with the tag that opened it</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">- Any authorized tag acknowledges the alarm in CRITICAL again, also the one that closes the lock (US74). - Another authorized tag keeps the lock open and restarts its time, but does not take the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​rfid-lock-toggle</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">58603b9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(lock): describe the closing by tag and the opening timeout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e52a1c7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4ef47c7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): close the lock 2 minutes after the last tag in 1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​license-product-name</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4ee11d0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(license): name the Container Monitor as the software product</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">LICENSE.md was copied from the Environment Monitor and kept its product name.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.2.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bbb191c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.2.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​fix-oled-color-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">55c80c5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(oled): fit the layout to the SSD1306 panel</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The top 16 rows of the panel are yellow and the rest blue, so the TEMP line, drawn from row 13, was split between both colors. The header and its separator now stay in rows 0-15 and the data lines…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​oled-readability</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9290380</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(oled): keep the whole container id and drop the lux unit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The header cut the identifier at 13 characters, so ESP32-CTN-MPA1 showed as ESP32-CTN-MPA. It is now shown whole, and the overall state is shortened to WARN or CRIT only when both do not fit in the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​oled-readability</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d9f07f1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the screen fixes of #20 and #21</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-container-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.2.2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">51adc6c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.2.2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30/11/2026</td>
</tr>
</tbody>
</table>

#### 6.2.3.5. Testing Suite Evidence for Sprint Review

En el Sprint 3 las suites de pruebas automatizadas crecieron con las funciones del sprint y se siguen ejecutando en GitHub Actions en cada pull request hacia develop y main, de modo que ningún cambio se integra si alguna prueba falla. Al cierre del sprint las cinco suites se encuentran aprobadas:

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 134</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Suites de prueba por producto del Sprint 3</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Producto</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Repositorio</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Herramientas</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Archivos de prueba</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Pruebas ejecutadas en CI</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Pruebas nuevas en el sprint</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Cloud REST API</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><a href="https://github.com/IoTech-2620-8741/qualitrack-platform/tree/develop/src/test/java/com/iotech/qualitrack/platform">qualitrack-platform</a></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">JUnit 5, Spring Boot Test, MockMvc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">48 archivos</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">238</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Web Application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><a href="https://github.com/IoTech-2620-8741/qualitrack-web-app/tree/develop/src/app">qualitrack-web-app</a></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Vitest con Angular TestBed</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">138 archivos <code>.spec.ts</code></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">964</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">94</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mobile Application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><a href="https://github.com/IoTech-2620-8741/qualitrack-mobile-application/tree/develop/test">qualitrack-mobile-application</a></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">flutter_test, bloc_test</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24 archivos</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">311</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">137</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Edge API</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><a href="https://github.com/IoTech-2620-8741/qualitrack-edge-service/tree/develop/tests">qualitrack-edge-service</a></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">unittest de Python</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">21 módulos</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">222</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">95</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Embedded Application (Environment Monitor)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><a href="https://github.com/IoTech-2620-8741/qualitrack-embedded-environment-monitor/tree/develop/tests">qualitrack-embedded-environment-monitor</a></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Pruebas en el host con g++ y fakes del Modest IoT Nano Framework</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5 suites</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">45</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22</td>
</tr>
</tbody>
</table>

Las pruebas nuevas del Cloud REST API verifican con MockMvc y una base de datos de prueba la luminosidad del dispositivo ambiental, la regeneración de la API key de un Edge Gateway, el rechazo con motivo de un Gateway que no puede conectarse, el límite de dispositivos IoT del plan y la recurrencia de las alertas, y desde la versión 2.2.1 que las columnas de los enums no tengan restricciones CHECK que rechacen sus valores nuevos. En el Edge API la mayor parte de las pruebas nuevas cubren el dashboard: la vinculación con Cloud simulado, las sesiones, la protección contra peticiones de otros sitios y el registro de nodos. En la Web Application y la Mobile Application verifican las nuevas vistas y estados, y las correcciones de usabilidad de las evaluaciones heurísticas del AV2. En la Embedded Application del Monitor de Ambiente se agregaron dos suites, LightSensor e IntrusionAlarm, que compilan el sketch real con los fakes del framework y verifican el sensor de luz y la alarma de intrusión sin el ESP32.

La Embedded Application del Monitor de Contenedor todavía no tiene pruebas automatizadas: cada cambio del sprint se verificó compilando el sketch con arduino-cli y ejecutándolo en la simulación de Wokwi con el lector RFID, el servo y el ventilador.

**Cloud REST API.** La siguiente tabla relaciona cada clase de prueba que cambió en el sprint con su tipo, su Bounded Context, los comportamientos nuevos que verifica (con el número de métodos de prueba) y las historias del sprint que soporta.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 135</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Clases de prueba del Cloud REST API en el Sprint 3</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Clase de prueba</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Tipo</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Bounded Context</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Comportamientos nuevos verificados (métodos de prueba)</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Historias relacionadas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Ca​Command​Service​Impl​Test</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance &amp; Alerting</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a deviation after the condition normalized recurs the alert with its own value; a worse deviation after the condition normalized only escalates the alert (2)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS105</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Equipment​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Equipment Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">the plan limits the iot devices of the laboratory; edge gateway key is replaced and a gateway in maintenance is told why it cannot connect; edge gateway synchronizes the luminosity of the environmental device (3)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS103, TS104, TS106</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Environmental​Profile​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Unitaria</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking &amp; Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">the luminosity is the only metric both devices report (1)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS103</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking​Integration​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking &amp; Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">the environmental device reports luminosity (1)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS103</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Enum​Columns​Schema​Tests</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Integración</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">enum columns have no check constraint; the enum columns still store their names (2)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS105</td>
</tr>
</tbody>
</table>

**Edge API.** Cada módulo de prueba simula los nodos o Cloud según el caso, con una base SQLite temporal. La siguiente tabla relaciona los módulos que cambiaron en el sprint con los comportamientos nuevos que verifican y sus historias.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 136</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Módulos de prueba del Edge API en el Sprint 3</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Módulo de prueba</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Comportamientos nuevos verificados (pruebas)</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Historias relacionadas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​api</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">documents every route of the edge; documents the validation errors as 400 not 422; documents the allowed device types of the enrollment (3)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS110</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​cli</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cloud sync asks to link the edge first (1)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS108</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​cloud_​http</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">the environmental device reports what the cloud accepts (1)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS107</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​cloud_​session</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">tells the reason the cloud gives for a refused gateway; an unlinked session sends nothing; sets and clears the credentials; (+2 más) (5)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS104, TS108</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​config</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dashboard port defaults to 8000 and must be valid; production needs a dashboard port apart from port (2)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS108</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​dashboard_​access</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a session expires after 30 idle minutes; a session ends after 8 hours even when used; the first sign in links the edge; (+7 más) (10)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS108</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​dashboard_​web</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">first visit asks to link the edge; links the edge and signs in; in development a plain http sign in gets a cookie without secure; (+17 más) (20)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS108, TS109</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​health</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">is degraded while the edge is not linked; an enabled edge starts unlinked (2)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS108</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​sync_​boundary</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">no context depends on the dashboard; the dashboard uses no infrastructure of other contexts; the dashboard reaches other contexts only from its integration layer (3)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS108</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​sync_​link</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a link accepts only its own credentials; a link needs its device id and api key; the api key stays out of the repr; (+16 más) (19)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS108</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​sync_​registry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">skips the cycle while the edge is not linked; a failing link check skips the cycle without raising; stops the cycle once the edge is unlinked; (+3 más) (6)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS61–TS64, TS109</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​tracking_​domain</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">both node types report the luminosity (1)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS107</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test_​tracking_​telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">environment readings carry the luminosity of the room (1)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS107</td>
</tr>
</tbody>
</table>

**Web Application.** Las pruebas se agrupan por Bounded Context, siguiendo la estructura de carpetas de la aplicación. La tabla cuenta los archivos de prueba agregados o modificados en el sprint y sus pruebas nuevas.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 137</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Pruebas de la Web Application por Bounded Context en el Sprint 3</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Bounded Context</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Archivos</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Pruebas nuevas</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Comportamientos verificados (ejemplos)</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Historias relacionadas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Tracking &amp; Telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">31</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">reads the lock of a container from the actions of the last 7 days; keeps the last action of the last 24 hours; does not know the lock of a container that is not reporting; (+28 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US109, US110</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Equipment Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">31</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">keeps the latest profile when an earlier one answers late; drops the error of an earlier profile load that fails late; drops a late profile error once another equipment is opened; (+28 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US111, TS106 y mejoras de US48–US59</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Laboratory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">reads the profile with its photo, without the photo when there is none or it fails; downloads each photo of a list once and releases them when another person signs in; tries a failed photo again on the next view; (+14 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US108</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Reporting &amp; Audit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">shows the IoT devices against the allowance of the plan; warns when the laboratory reached the IoT devices its plan allows; never warns for a plan without limit; (+2 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">TS106 y mejoras de US98–US105</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Compliance &amp; Alerting</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">is the value and time of the latest deviation of an incident with several; does not exist for a single deviation or an alert stored without that value; shows the latest deviation of an incident with several; (+1 más)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US112</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Product Batch Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">names the batch in the title and in the confirm button; on /batches/new opens the last environment used and registers the batch in the chosen product; offers New Batch to the people who register batches, also when there are none yet</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mejoras de US75–US86</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Inventory Management</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">explains what each stock column counts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mejoras de US37–US47</td>
</tr>
</tbody>
</table>

**Mobile Application.** Las pruebas siguen las capas de la aplicación Flutter. La tabla relaciona los archivos que cambiaron en el sprint con los comportamientos nuevos que verifican.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 138</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Pruebas de la Mobile Application en el Sprint 3</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Archivo de prueba</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Capa</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Comportamientos nuevos verificados (pruebas)</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Historias relacionadas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">application/​use_​cases_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">loadAlertThresholds gives every alert the range of its metric, reading each device once (1)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US112</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">infrastructure/​infrastructure_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">infrastructure</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">requests a password recovery code without the token; resets the password with the code (2)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US113</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation/​bloc_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">asks for the code, then resets the password; stays on the step and shows the error when the code is wrong; a variable narrows the alerts and their counts; (+4 más) (7)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US112, US113</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">widget/​widgets_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">widget</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">offers to recover the password and opens the recovery screen; asks for the account and sends it; says neutrally where the code went and asks for its 6 digits; (+18 más) (21)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">US113 y mejoras de usabilidad</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation/​telemetry_​dashboard_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a device that requires review says what to check; switches between the current readings and their live stream; offers no switch when no reading can be charted; (+2 más) (5)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mejoras de US60–US74</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation/​range_​bar_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">places the zones from critical to normal and back, and the value among them; keeps a value beyond the critical bound on the bar, in its last zone; starts at zero when there is no lower bound and the value is not negative; (+4 más) (7)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mejoras de US60–US74</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation/​equipment_​detail_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">shows how long ago a device last communicated; a device that never communicated still says so; the Spanish maintenance tab is short enough not to be cut; (+1 más) (4)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mejoras de US58</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation/​equipment_​list_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">filters from the summary card on a small phone; names a known equipment type in Spanish (2)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mejoras de US48–US59</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation/​inventory_​screen_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">filters the stock from the summary card; opens the filter from a labeled button above the list and leaves no FAB; screen readers can choose a filter in the sheet; (+5 más) (8)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mejoras de US37–US47</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation/​batch_​list_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">presentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">shows the quantity unit "units" in Spanish, in the singular for one; the Spanish search hint fits its field; the filter sheet filters by status and lists each count (3)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mejoras de US75–US86</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">widget/​home_​layout_​test.dart</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">widget</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">calls the pending and in-progress batches open, not awaiting QA; the open batches take one line in Spanish; says what to check for the devices that require review; (+5 más) (8)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mejoras de usabilidad</td>
</tr>
</tbody>
</table>

**Embedded Application (Environment Monitor).** Cada suite es un programa que compila el sketch con los fakes del framework y se ejecuta en el host. Las suites LightSensor e IntrusionAlarm son nuevas en el sprint; EdgeConfiguration agregó la lectura de una configuración larga del Edge.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 139</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Suites de prueba de la Embedded Application del Monitor de Ambiente en el Sprint 3</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Suite</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Comportamientos verificados (pruebas)</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Historias relacionadas</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">LightSensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">the luminosity is sent with the air quality; the luminosity is the average of the last ten samples; motion readings do not carry the luminosity; (+7 más) (10)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">MS17, MS18</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">IntrusionAlarm</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">the siren wails like a fire truck; the led blinks red until the motion ends; the alarm outlasts the lights; (+2 más) (5)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">MS18</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">EdgeConfiguration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">setup sends the api key as a bearer token; sign in posts the device id; a rejected sign in is retried every thirty seconds; (+7 más) (10)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">MS15</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">EdgeReadings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">calibration sends the first reading; a change of state is sent at once; the air quality is sent every minute; (+6 más) (9)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">MS02, MS05, MS17</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">AirQualityAlarm</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">calibration turns the led from blue to green; air quality is not classified during calibration; warning turns the led yellow with a single beep; (+8 más) (11)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">MS01, MS03, MS04, MS16</td>
</tr>
</tbody>
</table>

<p class="apa-label">Figura 528</p>
<p class="apa-title">Ejecución de la suite del Cloud REST API en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/testing-evidence/backend-tests-ci.jpg" alt="Pruebas de Cloud REST API en GitHub Actions" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el workflow de integración continua del pull request de la versión 2.2.0, que ejecuta con Maven las 236 pruebas unitarias y de integración, todas aprobadas.</p>

<p class="apa-label">Figura 529</p>
<p class="apa-title">Ejecución de la suite de la Web Application en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/testing-evidence/web-tests-ci.jpg" alt="Pruebas de Web Application en GitHub Actions" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los 138 archivos y las 964 pruebas de Vitest aprobados antes de compilar la versión 2.10.1.</p>

<p class="apa-label">Figura 530</p>
<p class="apa-title">Ejecución de la suite de la Mobile Application en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/testing-evidence/mobile-tests-ci.jpg" alt="Pruebas de Mobile Application en GitHub Actions" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra las 311 pruebas de Flutter aprobadas en el pull request de la versión 1.2.0, después del análisis estático con flutter analyze.</p>

<p class="apa-label">Figura 531</p>
<p class="apa-title">Ejecución de la suite del Edge API en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/testing-evidence/edge-tests-ci.jpg" alt="Pruebas de Edge API en GitHub Actions" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra las 222 pruebas de unittest aprobadas en el pull request de la versión 2.0.0 y, en la lista de jobs, la prueba del despliegue con Docker Compose y Caddy (docker) y la imagen para la Raspberry Pi 4 (docker-arm64) también aprobadas.</p>

<p class="apa-label">Figura 532</p>
<p class="apa-title">Ejecución de la suite de la Embedded Application del Monitor de Ambiente en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/testing-evidence/embedded-tests-ci.jpg" alt="Pruebas de Embedded Application del Monitor de Ambiente en GitHub Actions" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el workflow CI de la versión 1.2.0 en develop, con el job de pruebas en el host (5 suites y 45 pruebas aprobadas) y la compilación del sketch para el ESP32 DevKit v1, ambos aprobados.</p>

Commits relacionados con las pruebas en este sprint (113):

**qualitrack-platform**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 140</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de pruebas de qualitrack-platform en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">56fe713</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover the luminosity of the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5951a05</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover the luminosity synchronized by an edge gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a54ae6b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover the luminosity rules of the container monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​backend-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c5f0997</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(ra): list the raw material usages in the audit log of a batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e9ddb68</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(ca): notify an alert that deviates again after its condition returned to normal</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A new deviation joined the open alert without any notice when the condition had already returned to normal, and the alert kept showing the value it was opened with. The deviation now recurs the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">829db19</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(iam): tell a Gateway with a valid key why it cannot connect</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A Gateway in maintenance, out of service, inactive or without an environment got 401 Invalid Edge Gateway credentials, although its key was right. The API key filter now answers 403…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b3ef588</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): limit the Io​T devices of a laboratory to its plan</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The plan equipment allowance (Standard Lab: 5, Enterprise: unlimited) was shown but never applied. Registering an environmental device or a container monitor beyond the allowance of the active plan…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">980a518</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): refuse a profile without thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Saving an empty set of thresholds created a profile version with none: the devices ignore it and keep applying the previous one, while the cloud evaluated nothing. The thresholds of an environment or…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​enum-check-constraints</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">53ca69f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(shared): create no CHECK constraint on the values of enum columns</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Hibernate wrote every enum column with CHECK (column IN (...)), or BETWEEN 0 AND n for an ordinal, and ddl-auto never updates them. The platform 2.2.0 added DEVIATION_​ALERT_​RECURRED and…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30/11/2026</td>
</tr>
</tbody>
</table>

**qualitrack-web-app**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 141</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de pruebas de qualitrack-web-app en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-create-and-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c43b6ed</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(batches): add New Batch action to production batches header</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Production Batches offers New Batch to operators and quality managers, also when the laboratory has no batches yet. It opens /​batches/​new, the same form as from a product, which here also asks for…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​batch-create-and-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">79c3306</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(batches): confirm release and rejection in a dialog naming the batch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Neither a release nor a rejection can be undone, so before sending it the form asks on a dialog titled with the batch number, which also shows the product and the quantity; the confirm button names…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​bpm-parameter-form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">6ebb06a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(bpm-config): suggest monitored variables and autofill their unit</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The parameter name offers the variables Quali​Track monitors (temperature, humidity, air quality and luminosity) in the language of the user, and picking one fills in its unit, so the same variable is…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​bpm-parameter-form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8d476aa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(bpm-config): show equipment name in parameter form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The form names the equipment whose range is being set, with its model and serial number, and its back link names it too; opened directly, it loads the equipment.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eaf7737</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): accept MAC addresses and reject malformed ones in device registration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The serial number of an Io​T device refused a MAC address such as 24:6F:28:AA:10:01, the example of the field itself, and took a malformed one such as 20.7B.30.33.Z5.99 as a serial number. A…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e800805</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): ask for the environment when registering equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Like the Io​T device and Edge Gateway forms, the equipment form offers the environment where the equipment is installed, optional, and locates it right after registering it. If locating fails, the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2b1bed2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): preselect the current environment in the location form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The location form of the equipment detail started empty although the equipment was already in an environment; it now starts on that environment, and stays on the new one after a move.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b737558</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): explain what is missing on Move and Register change</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Move and Register change were disabled without saying why. They stay usable and say what is missing: an environment, an environment other than the current one, or the new status. The environment…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​hints-and-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d49d3f5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(ra): tell what is missing before generating and label the preview action</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Generate PDF and the preview stayed disabled until a batch, an equipment or a period was chosen, without saying so. A line beside them now says which one is missing. The preview was an icon whose…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​hints-and-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eca1d91</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(inventory): explain usable stock and physical balance columns</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Each stock column of the raw material table has a help button whose tooltip says what it counts: the usable stock is the remaining balance of released receipts that have not expired, and the physical…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​hints-and-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">908546e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(laboratory): show staff emails under the name and rename Add Staff</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">At 1024 px the email column was so narrow that emails broke in the middle of a name (andrea.salaza /​ r@senkalab.te /​ st). The email now goes under the name, wrapping only before its @, which frees a…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">16/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">81d76c3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): open environmental profiles on the environment of the link</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e445b4f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): read the monitoring profile of Io​T devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">472c576</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): show monitoring thresholds instead of BPM limits on Io​T devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4db8838</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(bpm-config): stop suggesting monitored variables as process parameters</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1183839</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(bpm-config): point Io​T devices to their thresholds instead of the form</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment-monitoring-thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">92dd3ac</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): show not configured only for a device without a profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">3de2abc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): clear the BPM limits of the previous equipment while the next ones load</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">18ecfb4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): read the thresholds of a moved device before its maintenance history</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">773f95c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): drop a late profile error once another equipment is open</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">153f637</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): say when an environmental profile has no thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4c4483b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(bpm-config): show the form only once the equipment is known</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b4ea524</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(equipment): check the status and message of a failed profile read</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​equipment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4ba69bd</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): pin the preferred environment when a link is outside the laboratory</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">23/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">841e428</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): configure and chart the luminosity of the environment</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The environmental device reports the luminosity of the room since the platform 2.1.0 and the Environment Monitor 1.1.0. Each metric of the catalog now lists every device type that reports it, so the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c8f3b15</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): show the luminosity of the room on the environment card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The environment card of the monitoring view lists its readings like the container cards, so it shows the latest luminosity next to the air quality, and drops a duplicated documentation block of the…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​monitoring-layout</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">35308a8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): lay the monitoring cards out without empty space</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Each container monitor becomes a full-width row whose readings, RFID tag and last action sit side by side instead of five stacked boxes, and the readings of the last row grow to fill the width at any…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d24d981</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(ca): show an alert that deviates again and its latest deviation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The platform notifies ALERT_​RECURRED when the condition of an open alert had returned to normal and deviated again, and returns the value of the latest deviation (last​Recorded​Value). The bell tells…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dae0301</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(equipment): regenerate the API key of an Edge Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A key was generated only once, so a station that lost it needed a new Gateway. The detail of a Gateway that already has a key offers to regenerate it: after a confirmation that the current key stops…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7db72f6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(ra): show the Io​T devices of the laboratory against its plan</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The platform refuses an Io​T device beyond the allowance of the plan (Standard Lab: 5). The subscription card of the dashboard shows the Io​T devices against that allowance ("6 of 5") and warns when no…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">564f15b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): do not save a profile without thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Saving the thresholds with no metric enabled created a profile version without thresholds, which the devices ignore. The editor now asks for at least one metric, and the platform refuses an empty set…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-lock-state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1081300</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): read the lock of a container from its servo actions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Container​Lock tells whether the lock is open, closed or unknown from the last SERVO_​OPEN or SERVO_​CLOSE the node executed, what opened it (an RFID tag or a rule) and a movement that failed after it…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​container-lock-state</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">19f2d45</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): show whether each container is open in the monitoring view</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Each container card shows its lock from the actions of the last 7 days, so a fan action after an opening no longer hides it, and the open containers and the unknown locks are named above them. The…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">81e430f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): show the photo of each staff member beside their name</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A new staff avatar shows the photo of the member, or their initials when there is none. The profile store downloads each photo once per session and releases them when another person signs in. Only…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d434576</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(laboratory): gather profile and activity in the staff detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">- The staff detail shows the photo, name, job title and e-mail, the access, status and activity summary, the profile for the quality manager, and the activity history, instead of linking to two other…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fc75286</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(routes): expect the staff profile and activity to open the staff detail</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The former addresses of the profile and the activity of a staff member now redirect to their detail in Laboratory; the spec loads the profile routes to check it.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail-boundaries</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">119fb5f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(laboratory): read the profile and activity of the staff through its own layers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The staff detail read the profile and photo through the Profile store and the activity through the Reporting &amp; Audit store, and the staff list used an avatar of Profile, which broke the rule that a…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-web-app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​staff-detail-boundaries</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7e166d7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(profile,ra): remove the staff profile and activity left without use</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">With the staff detail reading them through Laboratory, nothing used the staff profile and photo of the Profile store and API, nor the staff activity of the Reporting &amp; Audit store, its audit log call…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
</tbody>
</table>

**qualitrack-mobile-application**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 142</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de pruebas de qualitrack-mobile-application en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cb41ab1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): choose the device from a card and show the readings with their range</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-lecture-card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dd4be3c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(common): share the range bar of the readings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-lecture-card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5540801</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(compliance): draw each alert against the range of its device's profile</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-lecture-card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">20a2ab9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(command-center): draw the home alerts with the shared range bar</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">17/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-telemetry-section-into-switches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1b9da33</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(tracking): switch between the current readings and the live stream</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">18/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​refactor-telemetry-section-into-switches</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">373dbb7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(command-center): name the icons of the home view switch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">18/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​compliance-alerts-filters</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">609d754</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(compliance): filter the alerts by variable</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">18/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-recurrence</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29e42c6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(compliance): tell an alert that deviates again and its latest deviation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The platform 2.2.0 notifies ALERT_​RECURRED when the condition of an open alert had returned to normal and deviated again, and returns the value of the latest deviation (last​Recorded​Value). The…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-recurrence</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d073083</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(compliance): filter the alerts by luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The variable filter of the alerts offered air quality, humidity and temperature only, so the luminosity alerts of the containers, and of the environment since the platform 2.1.0, could not be…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-recurrence</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bdb4721</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(i18n): check the placeholders with a string the app uses</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​inventory-material-names</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">348d465</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(inventory): give the material name two lines and put the stock badge under the code</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alerts-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7d592e1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(compliance): name the date of the alert detail header and show how long the alert is open</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alerts-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e769d91</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(compliance): say what the deviations count of an alert card counts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alerts-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">19eb400</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(compliance): give the location of an alert card two lines</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alerts-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ed41968</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(compliance): show the latest deviation of an alert only in its technical inspection</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Since 1.1.0 the technical inspection shows the latest deviation of an incident with its value and time, so the header no longer repeats its date: it keeps how long an open alert has been open. The…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​alert-vocabulary</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a110dbb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(i18n): name the alert states and actions as Quali​Track Web does</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">4ba8680</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(command-center): call the pending and in-progress batches open instead of awaiting QA</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7c6cef4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(command-center): say what to check for the devices that require review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">047fac4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): say what to check when a device requires review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8bb7f91</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): show how long ago a device last communicated</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​review-state-clarity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">78cc369</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(command-center): keep the whole review hint with large text</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​translated-values</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fc2359e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(i18n): show the quantity unit "units" in the language of the app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​translated-values</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cad451b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(equipment): name the known equipment types in the language of the app</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​translated-values</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a55574d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(inventory): show each stock quantity whole in Spanish</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​filter-button</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2566310</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(common): open the list filters from a labeled button in the summary card</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​filter-button</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e44ff5f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(common): let screen readers choose a filter in the sheet</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​filter-button</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">60ff4a0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(common): show the whole filter name beside the Filter button</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​shorter-texts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0efbe74</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(i18n): shorten the Spanish batch search hint and maintenance tab</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​password-recovery</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2111026</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(iam): request a password recovery code and reset the password through the API</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-mobile-application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​password-recovery</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c4f32f2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(iam): recover the password from the sign-in screen</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
</tbody>
</table>

**qualitrack-edge-service**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 143</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de pruebas de qualitrack-edge-service en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9f5c6b4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover the luminosity of the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0162b88</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sync): apply the metric rule of the cloud in the fake cloud</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ed32bd5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): reject a luminosity that is not a number</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">396fb51</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(tracking): keep device_​types as the only rule of who reports a metric</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">9890646</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): cover an action caused by the luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2c1d6ca</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sync): send every metric of the environmental device in the synchronization test</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e755faa</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(tracking): check that an invalid reading stores nothing</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">07aebaf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sync): check that the Edge reports only what the cloud accepts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">8993e3d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): reject a negative luminosity of the environmental device</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">af98903</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(sync): answer the enrollment with its typed errors and keep no-store</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The enrollment caught every exception and guessed the status from the message or from the cached registry: a cached node of another type, without environment or not operational got 409 instead of…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5587a2b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(app): document the validation errors as 400 instead of 422</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The validation callback never answers 422, but flask-openapi3 documented a 422 response on every route. validation_​error_​status=400 keeps the routes' own 400 schema. The imports are grouped and split…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​gateway-refusal-reason</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5300d51</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(shared): log the reason the cloud gives for a refused Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The platform answers 403 with the reason when a Gateway with a valid key may not connect (in maintenance, out of service, inactive or not placed in an environment). The cloud session now adds that…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">87ccba5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared): let the cloud session take, drop and report the Gateway credentials</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fde5386</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared): wait for the Gateway link before synchronizing and report it</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">570fe79</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(shared): keep the synchronization thread alive when the link check fails</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0e8a28c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(shared)!: start the Edge without the credentials of its Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">BREAKING CHANGE: CLOUD_​DEVICE_​ID and CLOUD_​API_​KEY are no longer read; link the Edge Gateway in the dashboard.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f5d7c02</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(sync): keep the link of the Edge with its Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c5d2d89</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(sync): link the Edge with its Gateway and drop the link the cloud rejects</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ec68807</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(dashboard): sign in operators with the credentials of the Gateway</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f6173eb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): never bring back a session that was signed out</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">533f78d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(dashboard): link the Edge and sign in from a single page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2cb4bac</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): let browsers send the origin of the dashboard forms</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0cd21c4</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(dashboard): register the nodes and unlink the Edge from the dashboard</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">13b8dda</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(sync): stop sending the key of a link that another process dropped</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">41034ee</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): never bring back the sessions of a dropped link</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">874be21</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(dashboard): reach Sync and IAM only through anti-corruption layers</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The dashboard imported the application services and errors of Sync and the Device​Type of Tracking, and its web layer took the services of IAM, Sync and Shared from app.extensions, against rule E3 of…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">38288b5</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): keep no API KEY in the sessions</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Each operator session kept the DEVICE ID and the API KEY of the Gateway in memory only to check, on every request, that the link had not changed. The moment of the link already tells it: Sync gives…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">63ac516</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(dashboard): let the session cookie work over plain HTTP in development</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The session cookie was always Secure, so in development, where the dashboard answers over plain HTTP on the address of the station, the browser dropped it and the operator could not sign in except on…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
</tbody>
</table>

**qualitrack-embedded-environment-monitor**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 144</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de pruebas de qualitrack-embedded-environment-monitor en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">21d595d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sensors): cover the luminosity, the BH1750 faults and the motion watch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​light-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2be815f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(sensors): cover the luminosity, the BH1750 faults and the motion watch</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​air-quality-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30d6463</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(air-quality-sensor): add air quality sensor fault and recovery coverage</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​air-quality-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">676ba7f</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(air-quality): verify air quality reporting during sensor faults</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​air-quality-sensor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">aad6371</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(air-quality): verify air quality alarm handling during sensor faults</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​framework-1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">90f3c8c</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test: build the host tests against the framework 1.3.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">run_​all.sh downloads the framework v1.3.0 and also links Json​Telemetry​Writer, Json​Parser and Diagnostics​Telemetry​Package, which Device and Http​Gateway​Client need since 1.2.0. The fake Arduino.h of…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​long-edge-configuration</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d594d41</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">test​(edge-configuration): apply a configuration longer than the response buffer of the framework</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">27/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-embedded-environment-monitor</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​motion-siren</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">11deccf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(alarm): sound a siren and blink the LED red on a motion in the dark</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">A motion in the dark now starts an intrusion alarm instead of a single 3 k​Hz beep: the buzzer sounds a fire-truck siren (600 to 1500 Hz and back every two seconds, in 100 ms steps) and the RGB LED…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
</tbody>
</table>

#### 6.2.3.6. Execution Evidence for Sprint Review

En este sprint QualiTrack completó el flujo de punta a punta de sus dispositivos. El Monitor de Ambiente mide la luz de la sala y, con la luz apagada, envía el movimiento al Edge y activa la alarma de intrusión; el Monitor de Contenedor abre su cerradura solo con una tarjeta RFID autorizada y avisa cada apertura y cierre. El Edge Service, en su versión 2.0.0, se vincula con su Edge Gateway y registra sus nodos desde un dashboard, sin editar su configuración. La Web Application, en su versión 2.10.1, muestra la luminosidad de cada ambiente, el estado de la cerradura de cada contenedor, la recurrencia de las alertas y el uso de dispositivos IoT del plan.

La revisión del sprint verificó estos flujos en un entorno local con los datos del laboratorio de demostración SENKA LAB: el Cloud REST API 2.2.0 sobre una copia de su base de datos, la Web Application 2.10.1, el Edge Service 2.0.0 y los dos nodos ESP32 simulados en Wokwi, conectados al Edge como en una estación real. Las capturas siguientes muestran ese recorrido: la vinculación del Edge, la configuración de la luminosidad, la apertura de un contenedor con la tarjeta RFID, la alerta de luminosidad que recurre y el movimiento detectado con la sala a oscuras.

- **Landing Page:** [https://iotech-2620-8741.github.io/qualitrack-website/](https://iotech-2620-8741.github.io/qualitrack-website/)
- **Web Application:** [https://qualitrack-iotech.web.app](https://qualitrack-iotech.web.app)
- **Cloud REST API (Swagger UI):** [QualiTrack Swagger Documentation](https://iotech-qualitrack-api.wonderfulocean-c1f38f8b.chilecentral.azurecontainerapps.io/swagger-ui/index.html)
- **Mobile Application:** [IoTech-2620-8741/qualitrack-mobile-application](https://github.com/IoTech-2620-8741/qualitrack-mobile-application)
- **Edge Service:** [IoTech-2620-8741/qualitrack-edge-service](https://github.com/IoTech-2620-8741/qualitrack-edge-service)
- **Embedded Application del Monitor de Ambiente:** [IoTech-2620-8741/qualitrack-embedded-environment-monitor](https://github.com/IoTech-2620-8741/qualitrack-embedded-environment-monitor) · [proyecto en Wokwi](https://wokwi.com/projects/480697842499374081)
- **Embedded Application del Monitor de Contenedor:** [IoTech-2620-8741/qualitrack-embedded-container-monitor](https://github.com/IoTech-2620-8741/qualitrack-embedded-container-monitor) · [proyecto en Wokwi](https://wokwi.com/projects/480802699328400385)

**Edge Service**

<p class="apa-label">Figura 533</p>
<p class="apa-title">Inicio de sesión del dashboard del Edge</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/edge-dashboard-sign-in.jpg" alt="Edge Service - Dashboard sign in" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia que el técnico de la estación vincula el Edge, y luego inicia sesión, con el DEVICE ID y la API KEY de su Edge Gateway, que el Edge valida con Cloud antes de guardarlos.</p>

<p class="apa-label">Figura 534</p>
<p class="apa-title">Estado del Edge recién vinculado</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/edge-dashboard-status-unregistered.jpg" alt="Edge Service - Nodes to register" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia el Edge Gateway EDGE-001 vinculado, su salud, la hora de la última sincronización y los dos nodos que Cloud le asigna en el ambiente ALM-MP-01, listos para registrarse desde el dashboard.</p>

<p class="apa-label">Figura 535</p>
<p class="apa-title">Nodos registrados en el Edge</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/edge-dashboard-status.jpg" alt="Edge Service - Registered nodes" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia el Monitor de Contenedor y el Monitor de Ambiente registrados en el Edge, que desde ese momento autentican sus lecturas con su propia API key.</p>

**Web Application**

<p class="apa-label">Figura 536</p>
<p class="apa-title">Detalle de un Edge Gateway</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/web-edge-gateway-api-key.jpg" alt="Web Application - Edge Gateway API key" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia la API key ya generada del Edge Gateway y la opción de regenerarla cuando la estación la pierde, solo para el responsable de calidad y supervisión.</p>

<p class="apa-label">Figura 537</p>
<p class="apa-title">Perfil ambiental del almacén de materias primas</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/web-environment-luminosity-profile.jpg" alt="Web Application - Luminosity thresholds" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia el rango de luminosidad configurado junto a la calidad de aire (normal hasta 300 lux y crítico desde 500 lux), que el Edge entrega al dispositivo ambiental en la versión 2 del perfil.</p>

<p class="apa-label">Figura 538</p>
<p class="apa-title">Monitoreo del almacén de materias primas</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/web-monitoring-lock-open.jpg" alt="Web Application - Monitoring with an open container" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia la luminosidad del ambiente en estado crítico (716,7 lux) junto a la calidad de aire, y el aviso que nombra los contenedores abiertos sobre la lista de contenedores.</p>

<p class="apa-label">Figura 539</p>
<p class="apa-title">Contenedor abierto con una tarjeta RFID</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/web-monitoring-container-open.jpg" alt="Web Application - Container opened with an RFID tag" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia la cerradura del Contenedor MP-A1 abierta con una tarjeta RFID y desde cuándo, la etiqueta leída (DE:AD:BE:EF) y la apertura del servo como última acción automática.</p>

<p class="apa-label">Figura 540</p>
<p class="apa-title">Alerta de luminosidad que recurre</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/web-alert-recurrence.jpg" alt="Web Application - Recurring alert" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia la alerta abierta por la luminosidad del ambiente, que volvió a la normalidad y se desvió otra vez: el detalle muestra la última desviación (735 lux) y las dos desviaciones del incidente.</p>

<p class="apa-label">Figura 541</p>
<p class="apa-title">Historial de la luminosidad del ambiente</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/web-history-luminosity.jpg" alt="Web Application - Luminosity history" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia las lecturas del dispositivo ambiental frente a los límites normal y crítico: la luz sobre el límite crítico, su regreso a la normalidad, la nueva desviación que hizo recurrir la alerta y la sala a oscuras.</p>

<p class="apa-label">Figura 542</p>
<p class="apa-title">Movimiento detectado con la sala a oscuras</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/web-monitoring-intrusion.jpg" alt="Web Application - Motion in the dark" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia la luminosidad en 0 lux y el movimiento que el Monitor de Ambiente envió al activar la alarma de intrusión, mientras el resumen indica que todos los contenedores están cerrados.</p>

<p class="apa-label">Figura 543</p>
<p class="apa-title">Uso de dispositivos IoT del plan</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/execution-evidence/web-dashboard-plan-iot.jpg" alt="Web Application - IoT devices of the plan" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia en el panel de control que el laboratorio usa los 5 dispositivos IoT que permite el plan Standard Lab y el aviso para cambiar de plan antes de registrar otro.</p>

#### 6.2.3.7. Services Documentation Evidence for Sprint Review

En el Sprint 3 la documentación de los servicios acompañó las funciones del sprint. El Cloud REST API, en su versión 2.2.1, documenta en Swagger UI 134 operaciones: una nueva, la regeneración de la API key de un Edge Gateway, y ocho que cambiaron para la luminosidad del ambiente, la recurrencia de las alertas, el límite de dispositivos IoT del plan y el motivo con el que se rechaza a un Edge Gateway. El Edge API pasó a generar su documento OpenAPI con flask-openapi3 (luolingchun, s.f.) en la TS110: sus siete operaciones se publican con Swagger UI, ReDoc y otros visores en `/openapi/` de cada estación, con sus modelos, ejemplos y respuestas de error; antes solo se describían en el README. El dashboard del Edge (`/dashboard/`) son páginas HTML para los técnicos y no forma parte del contrato con los nodos, por lo que se documenta en el README y en los ADR-0019 a ADR-0021.

- **Documentación desplegada del Cloud REST API (Swagger UI):** [QualiTrack Swagger Documentation](https://iotech-qualitrack-api.wonderfulocean-c1f38f8b.chilecentral.azurecontainerapps.io/swagger-ui/index.html)
- **Especificación OpenAPI del Cloud REST API:** `/v3/api-docs` del mismo servidor
- **Repositorio del Cloud REST API:** [IoTech-2620-8741/qualitrack-platform](https://github.com/IoTech-2620-8741/qualitrack-platform)
- **Documentación del Edge API:** `/openapi/swagger` y `/openapi/openapi.json` de cada estación; [README](https://github.com/IoTech-2620-8741/qualitrack-edge-service#readme) y [Architecture Decision Records](https://github.com/IoTech-2620-8741/qualitrack-edge-service/blob/develop/docs/adrs.md)
- **Repositorio del Edge API:** [IoTech-2620-8741/qualitrack-edge-service](https://github.com/IoTech-2620-8741/qualitrack-edge-service)

Las siguientes tablas presentan las operaciones del Cloud REST API que se agregaron o cambiaron en el sprint, por Bounded Context, con su verbo HTTP, la sintaxis de llamada, sus parámetros y los códigos de respuesta (con el recurso devuelto en las respuestas exitosas). Las rutas parten de `/api/v1`.

**Edge Gateways**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 145</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Edge Gateways documentados en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​edge-gateways/​{equipment​Id}/​api-key/​rotations</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Replace Edge Gateway API key <em>(nuevo: devuelve la nueva API key una sola vez y anula la anterior)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratory​Id (path), equipment​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Issued​Edge​Gateway​Api​Key), 401, 403, 404, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​edge-gateways/​{device​Id}/​iot-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get Edge Gateway IoT devices <em>(cambio: 403 con el motivo si el Gateway no está operativo o no está ubicado)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">X-API-Key (header), device​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Edge​Gateway​Iot​Device[]), 401, 403</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​edge-gateways/​{gateway​Id}/​iot-devices/​{iot​Device​Id}/​telemetry-measurements</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Record IoT telemetry from an Edge Gateway <em>(cambio: acepta LUMINOSITY del dispositivo ambiental)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">X-API-Key (header), gateway​Id (path), iot​Device​Id (path), body: Record​Measurement​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Measurement), 200 (Measurement), 400, 401, 403</td>
</tr>
</tbody>
</table>

**Equipment Management**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 146</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Equipment Management documentados en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​devices/​environmental-devices</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register an environmental device <em>(cambio: 409 cuando el plan activo no permite otro dispositivo IoT)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratory​Id (path), body: Register​Iot​Device​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Response), 400, 403, 409</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​laboratories/​{laboratory​Id}/​devices/​container-monitors</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Register a container monitor <em>(cambio: 409 cuando el plan activo no permite otro dispositivo IoT)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratory​Id (path), body: Register​Iot​Device​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Equipment​Response), 400, 403, 409</td>
</tr>
</tbody>
</table>

**Tracking & Telemetry**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 147</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Tracking &amp; Telemetry documentados en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>PUT</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​environmental-profile/​thresholds</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Save the thresholds of the environment <em>(cambio: acepta umbrales de LUMINOSITY y rechaza un perfil sin umbrales con 400)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratory​Id (path), environment​Id (path), body: Update​Thresholds​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Environmental​Profile), 400, 403</td>
</tr>
</tbody>
</table>

**Compliance & Alerting**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 148</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints de Compliance &amp; Alerting documentados en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​deviation-alerts/​{alert​Id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get a deviation alert <em>(cambio: lastRecordedValue, el valor de la última desviación)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">alert​Id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Deviation​Alert​Detail​Response), 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​laboratories/​{laboratory​Id}/​environments/​{environment​Id}/​deviation-alerts</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the deviation alerts of an environment <em>(cambio: lastRecordedValue de cada alerta)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">laboratory​Id (path), environment​Id (path), status (query, opcional), severity (query, opcional), device​Id (query, opcional), active (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Deviation​Alert​Response[]), 400, 403, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​users/​me/​notifications</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Get the notifications of the authenticated user <em>(cambio: avisos ALERT_RECURRED de las alertas que recurren)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">unread (query, opcional), limit (query, opcional)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Notification[]), 400</td>
</tr>
</tbody>
</table>

**Edge API.** La siguiente tabla presenta las siete operaciones del documento OpenAPI del Edge API 2.0.0. Todas, salvo `/api/v1/health` y el registro de prueba `/api/v1/devices/enroll`, piden la API key del nodo en el encabezado `X-API-Key` o como token Bearer, declarados como esquemas de seguridad del documento.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 149</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Endpoints del Edge API 2.0.0</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​api/​v1/​auth/​sign-in</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Authenticate a registered device <em>(documentado en OpenAPI)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Sign​In​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Sign​In​Response), 400, 401, 415</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​api/​v1/​configurations/​{device_​id}</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Read the configuration for a device <em>(documentado en OpenAPI)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">device_​id (path)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Configuration​Response), 400, 401, 404</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​api/​v1/​control/​actuation-events</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Submit an actuation event <em>(documentado en OpenAPI)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Actuation​Event​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Actuation​Event​Response), 201 (Actuation​Event​Response), 400, 401, 403, 409, 415</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​api/​v1/​devices/​enroll</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Enroll a device from the cached cloud registry <em>(documentado en OpenAPI)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Enroll​Device​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">201 (Enroll​Response), 400, 403, 409, 415</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>GET</strong> /​api/​v1/​health</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Check Edge health <em>(cambio: cloud_sync.linked, degraded mientras el Edge no está vinculado)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Health​Response), 503</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​api/​v1/​monitoring/​container-readings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Submit container-monitor readings <em>(documentado en OpenAPI)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Container​Reading​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Readings​Response), 201 (Readings​Response), 400, 401, 403, 409, 415</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;"><strong>POST</strong> /​api/​v1/​monitoring/​environment-readings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Submit environmental readings <em>(cambio: luminosity del dispositivo ambiental)</em></td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">body: Environment​Reading​Request</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">200 (Readings​Response), 201 (Readings​Response), 400, 401, 403, 409, 415</td>
</tr>
</tbody>
</table>

<p class="apa-label">Figura 544</p>
<p class="apa-title">Regeneración de la API key de un Edge Gateway en la documentación desplegada del Cloud REST API</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/services-documentation/swagger-cloud-rotation.jpg" alt="Swagger UI - Edge Gateway API key rotation" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia la operación nueva del sprint con su descripción, sus parámetros de ruta y la respuesta 201 con la nueva API key, que se devuelve una sola vez.</p>

<p class="apa-label">Figura 545</p>
<p class="apa-title">Lecturas del dispositivo ambiental en la documentación OpenAPI del Edge API</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/services-documentation/swagger-edge-environment-readings.jpg" alt="Swagger UI - Edge environment readings" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta vista evidencia el cuerpo de la solicitud con la calidad de aire, la luminosidad y el movimiento del nodo, generado por flask-openapi3 a partir de los modelos del Edge.</p>

Commits relacionados con la documentación de los servicios en este sprint (37):

**qualitrack-platform**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 150</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de documentación de qualitrack-platform en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d6b111e</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(tracking): document luminosity in the environment telemetry</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​tracking</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2a2d7fb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #43</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​backend-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">81e9b65</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record #46</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">26/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​e2e-findings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a3682ec</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the fixes of the end-to-end test (#49)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-platform</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​enum-check-constraints</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d6ec387</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the enum CHECK constraints fix (#52)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">30/11/2026</td>
</tr>
</tbody>
</table>

**qualitrack-edge-service**

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 151</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Commits de documentación de qualitrack-edge-service en el Sprint 3</p>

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
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​environment-luminosity</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7a93dfb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(tracking): document luminosity in the environment readings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">22/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">eaae261</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(requirements): add flask-openapi for enhanced API documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e7f9a39</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): integrate flask-openapi for IAM route documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">0255b04</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): update health check route to use flask-openapi for improved documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c1e10ad</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">refactor​(api): refactor device enrollment route to use flask-openapi for improved API documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">10bf650</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): enhance tracking routes with flask-openapi tags for improved documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">aff1b37</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): migrate Flask app to use Open​API for enhanced API structure and documentation</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">24/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">40f46b8</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">chore​(deps): update flask-openapi to version 4.2.0 in requirements.txt</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">d428cfc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(api): update Open​API integration with security schemes and enhanced documentation options</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">b1d3596</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(app): update Open​API integration with security schemes and enhanced documentation options</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dd34d4b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): implement sign-in endpoint with request validation and error handling</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">f32689d</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): implement health check endpoint with detailed response model</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">abbc2cc</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): enhance device enrollment endpoint with improved request and response models</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">2e8ce76</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): implement endpoints for environmental and container readings, and actuation events</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ae3c5b9</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): enhance telemetry request models and improve validation for environmental and container readings</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">dfe7913</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(service): improve request validation and error handling for device enrollment and sign-in endpoints</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e4e2e18</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feat​(app): add validation error callback to keep the error contract</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Replace the default 422 of flask_​openapi3 with the project's 400/​401 responses per bounded context. Add docstrings to the new helpers.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">bf3b4f3</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(iam): show sign-in request body in Swagger</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Declare the typed body parameter so flask_​openapi3 documents and validates it. Move the 415 check to a before_​request hook and add docstrings.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">e7b0c81</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(sync): show enroll request body in Swagger</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Declare the typed body parameter, remove manual JSON parsing, move the 415 check to a before_​request hook and add docstrings.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​flask-openapi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">7af3400</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(tracking): show telemetry request bodies in Swagger</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Declare the typed body parameter in the three POST endpoints, remove the manual _​parse helper, move the 415 check to a before_​request hook and add docstrings.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">af98903</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(sync): answer the enrollment with its typed errors and keep no-store</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The enrollment caught every exception and guessed the status from the message or from the cached registry: a cached node of another type, without environment or not operational got 409 instead of…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">5587a2b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix​(app): document the validation errors as 400 instead of 422</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The validation callback never answers 422, but flask-openapi3 documented a 422 response on every route. validation_​error_​status=400 keeps the routes' own 400 schema. The imports are grouped and split…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">20078d7</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(interfaces): restore the story references of the routes</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The routes keep the names the Requirements Traceability Matrix cites (sign_​in_​device, check_​health) and their docstrings name the stories (TS53-TS59), ADR-0017 and ADR-0018 again; flask-openapi3…</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">48b936b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs: document the Open​API viewers and the APIBlueprints</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">The README lists flask-openapi3 and where the Open​API document and its viewers are served; the class diagram shows the APIBlueprints and create_​app returning Open​API.</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​flask-openapi-review</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">1feb17a</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the Open​API document of the routes (#42, #45)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">699d3c6</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.1.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">25/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​gateway-refusal-reason</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fb57709</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(readme): regenerate a lost API key and the 403 of a Gateway that cannot connect</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">fix/​gateway-refusal-reason</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">c89c26b</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): record the reason of a refused Gateway (#48)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">release/​v1.1.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">cf65948</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): release 1.1.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">28/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">01be7cb</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(changelog): order the unreleased sections as Keep a Changelog</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">a3176cf</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(adr): record the link of the Edge from the dashboard</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Io​Tech-2620-8741/​qualitrack-edge-service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">feature/​dashboard-sync-shared</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">af0a843</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">docs​(adr): record the HTTPS dashboard behind Caddy</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">—</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">29/11/2026</td>
</tr>
</tbody>
</table>

#### 6.2.3.8. Software Deployment Evidence for Sprint Review

En el Sprint 3 cada producto siguió publicándose de forma automática al integrar una versión en la rama `main`, con su etiqueta y su GitHub Release: la Web Application en Firebase Hosting, el Cloud REST API en Azure Container Apps y la Mobile Application en Firebase App Distribution. El cambio principal del sprint fue el despliegue del Edge Service: en la versión 2.0.0 la estación local agrega un proxy Caddy (Caddy, s.f.) que sirve el dashboard por HTTPS, y las credenciales del Edge Gateway dejan de escribirse en la configuración para ingresarse desde ese dashboard. La Landing Page no cambió y mantiene la versión 2.0.0 publicada al cierre del Sprint 2.

<p class="apa-label" style="break-after: avoid; page-break-after: avoid;">Tabla 152</p>
<p class="apa-title" style="break-after: avoid; page-break-after: avoid;">Versiones desplegadas en el Sprint 3</p>

<table style="display: table !important; width: 100% !important; max-width: 100% !important; table-layout: auto !important; font-size: 9pt;">
<thead>
<tr>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Producto</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Versión desplegada</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Destino</th>
<th style="padding: 4px 5px; overflow-wrap: break-word;">Mecanismo</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Landing Page</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">v2.0.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">GitHub Pages</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Workflow <code>Deploy to GitHub Pages</code> al integrar en <code>main</code></td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Web Application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">v2.10.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Firebase Hosting</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Workflow <code>Deploy to Firebase Hosting on merge</code> al integrar en <code>main</code> (v2.6.0 a v2.10.1)</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Cloud REST API</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">v2.2.1</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Azure Container Apps y Azure Database for MySQL</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Workflow <code>Deploy to Azure Container Apps</code> al integrar en <code>main</code> (v2.1.0 a v2.2.1)</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Edge Service</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">v2.0.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Estación local (Raspberry Pi 4)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Docker Compose con Gunicorn y Caddy (HTTPS); imagen arm64 construida en CI</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Mobile Application</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">v1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Firebase App Distribution (Android)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Workflow <code>Build APK and distribute</code> al publicar una etiqueta <code>vX.Y.Z</code> en <code>main</code> (v1.1.0 y v1.2.0)</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Embedded Application (Environment Monitor)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">v1.2.0</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ESP32 DevKit v1 de cada ambiente; simulación en Wokwi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Carga del sketch con Arduino IDE o arduino-cli; GitHub Release por versión</td>
</tr>
<tr>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Embedded Application (Container Monitor)</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">v1.2.2</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">ESP32 DevKit v1 de cada contenedor; simulación en Wokwi</td>
<td style="padding: 4px 5px; overflow-wrap: break-word;">Carga del sketch con Arduino IDE o arduino-cli; GitHub Release por versión</td>
</tr>
</tbody>
</table>

**Despliegue del Cloud REST API.** El pipeline del Sprint 1 publicó las versiones 2.1.0, 2.1.1, 2.2.0 y 2.2.1. Como la base de datos de producción usa `ddl-auto=none`, sus cambios se aplicaron con scripts que se ejecutan una sola vez y comprueban su resultado: antes de la versión 2.2.0 se agregó la columna `deviation_alerts.last_recorded_value`, que guarda el valor de la última desviación de una alerta, y antes de la 2.2.1 se eliminaron las restricciones CHECK que Hibernate había creado sobre las columnas de los enums, que rechazaban los eventos de recurrencia de las alertas.

<p class="apa-label">Figura 546</p>
<p class="apa-title">Workflow de despliegue del Cloud REST API en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/deployment-evidence/deploy-backend-azure.jpg" alt="Despliegue del Cloud REST API en Azure" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra la ejecución que publicó la versión 2.2.1 en Azure Container Apps al integrar su pull request en main, con el resultado Success.</p>

**Despliegue de la Web Application.** Cada versión integrada en `main` se compila con `npm ci && npm run build` y se publica en el sitio `qualitrack-iotech` de Firebase Hosting. En este sprint se publicaron las versiones 2.6.0 a 2.10.1.

<p class="apa-label">Figura 547</p>
<p class="apa-title">Workflow de despliegue de la Web Application en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/deployment-evidence/deploy-web-firebase.jpg" alt="Despliegue de la Web Application en Firebase Hosting" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra la publicación de la versión 2.10.1 en el sitio de producción de Firebase Hosting al integrar su pull request en main.</p>

**Despliegue de la Mobile Application.** Al publicar la etiqueta de cada versión, el workflow compila el APK de producción y lo distribuye a los testers con Firebase App Distribution. En este sprint se distribuyeron las versiones 1.1.0 y 1.2.0.

<p class="apa-label">Figura 548</p>
<p class="apa-title">Workflow de compilación y distribución de la Mobile Application en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/deployment-evidence/deploy-mobile-apk.jpg" alt="Distribución de la Mobile Application" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra la ejecución de la versión 1.2.0, que compiló el APK y lo publicó en Firebase App Distribution.</p>

**Despliegue del Edge Service.** El Edge Service se ejecuta en la estación local de cada instalación, una Raspberry Pi 4 con Docker Engine. Desde la versión 2.0.0, `docker-compose.yml` levanta dos servicios: `qualitrack-edge`, el Edge API sobre Gunicorn, que atiende a los nodos por HTTP en el puerto 5000 y conserva su base SQLite en el volumen `qualitrack-data`; y `caddy`, que sirve el dashboard por HTTPS en el puerto 443 con certificados de su propia autoridad local (ADR-0021). Los pasos de despliegue son:

1. Copiar `.env.production` con `CLOUD_SYNC_ENABLED=true`, la URL `https` del Cloud REST API (`CLOUD_API_URL`) y la dirección de la estación (`EDGE_HOSTNAME`). Las credenciales del Edge Gateway ya no son parte de esta configuración.
2. Levantar los servicios con `docker compose up -d --build`. El Edge queda en estado `degraded` hasta vincularse, mientras sigue recibiendo y guardando las lecturas de los nodos.
3. Exportar el certificado raíz de Caddy con `docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./qualitrack-edge-root.crt` e instalarlo en el navegador de cada técnico.
4. Abrir `https://<EDGE_HOSTNAME>/dashboard/` y vincular el Edge con el DEVICE ID y la API KEY que la Web Application muestra al registrar el Edge Gateway; el Edge los valida con Cloud antes de guardarlos (ADR-0019).
5. Registrar desde el dashboard los nodos que Cloud asigna al Edge Gateway y escribir en el firmware de cada uno la API key que el dashboard muestra una sola vez (ADR-0020).

Una estación que actualiza desde la versión 1.x copia antes los valores de `CLOUD_DEVICE_ID` y `CLOUD_API_KEY` de su `.env.production`, porque después de actualizarla solo vuelve a sincronizar cuando se vincula con ellos en el dashboard. El workflow de integración continua reproduce este despliegue en cada pull request: levanta el Edge y Caddy con Docker Compose, comprueba el dashboard por HTTPS y la recepción de lecturas, y construye la imagen para la arquitectura arm64 de la Raspberry Pi 4.

<p class="apa-label">Figura 549</p>
<p class="apa-title">Integración continua del Edge Service en GitHub Actions</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/deployment-evidence/deploy-edge-ci.jpg" alt="Prueba del despliegue del Edge Service" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los jobs de la versión 2.0.0 aprobados: las pruebas (test), el despliegue con Docker Compose y Caddy (docker) y la imagen para la Raspberry Pi 4 (docker-arm64).</p>

<p class="apa-label">Figura 550</p>
<p class="apa-title">GitHub Release de la versión 2.0.0 del Edge Service</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/deployment-evidence/deploy-edge-release.jpg" alt="GitHub Release v2.0.0 del Edge Service" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra la versión integrada en main con su etiqueta, que agrega el dashboard de la estación servido por HTTPS.</p>

**Despliegue de las Embedded Applications.** El firmware de cada nodo sigue siendo un único sketch de Arduino, ahora sobre la versión 1.3.0 del Modest IoT Nano Framework, que se carga en el ESP32 DevKit v1 de cada ambiente o contenedor. Los pasos de despliegue son:

1. Instalar en Arduino IDE (Arduino, s.f.-b) el core ESP32 de Espressif, versión 3.x (Espressif Systems, s.f.), y, desde el Library Manager, `Modest-IoT-Nano-Framework` 1.3.0 (Velásquez Núñez, 2026) y ArduinoJson (Blanchon, s.f.); en Wokwi, las mismas librerías se declaran con su versión en `libraries.txt`, y el BH1750, que Wokwi no incluye, se simula con un chip personalizado (Wokwi, s.f.-a).
2. Copiar `secrets.example.h` como `secrets.h` (ignorado por Git) con la red Wi-Fi, la URL del Edge, el identificador del nodo y la API key que el dashboard del Edge le entregó al registrarlo; en el Monitor de Contenedor, también las etiquetas RFID del personal autorizado.
3. Compilar y cargar el sketch, y comprobar en el monitor serie que el Edge acepta el nodo y que aplica la versión vigente de su perfil.

En este sprint se publicaron las versiones 1.1.0 y 1.2.0 del Monitor de Ambiente, con el sensor de luz y la alarma de intrusión, y las versiones 1.1.0, 1.2.0, 1.2.1 y 1.2.2 del Monitor de Contenedor, con la cerradura RFID, el ventilador por relé y los ajustes de su pantalla OLED; los proyectos de Wokwi se actualizaron con cada versión.

<p class="apa-label">Figura 551</p>
<p class="apa-title">GitHub Release de la versión 1.2.0 de la Embedded Application del Monitor de Ambiente</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/deployment-evidence/deploy-env-release.jpg" alt="GitHub Release v1.2.0 del Monitor de Ambiente" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra la versión que agrega la alarma de intrusión con la sala a oscuras.</p>

<p class="apa-label">Figura 552</p>
<p class="apa-title">GitHub Release de la versión 1.2.2 de la Embedded Application del Monitor de Contenedor</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/deployment-evidence/deploy-container-release.jpg" alt="GitHub Release v1.2.2 del Monitor de Contenedor" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra la última versión publicada del firmware, con la cerradura RFID, el ventilador por relé y la pantalla OLED ajustada a las franjas de color del panel.</p>

#### 6.2.3.9. Team Collaboration Insights during Sprint

Durante el Sprint 3 el equipo mantuvo GitFlow y Conventional Commits: cada funcionalidad se desarrolló en una rama `feature/*` o `fix/*` creada desde `develop` y se integró mediante un pull request con las pruebas de integración continua aprobadas, y cada versión pasó a `main` con una rama `release/*`, su etiqueta y su GitHub Release, para luego sincronizarse con `develop`. Las revisiones de los pull requests de cada integrante se resolvieron en ramas `fix/*` propias del revisor sobre la rama revisada, de modo que los cambios de cada autor conservan su autoría. Cada Bounded Context mantuvo a su responsable del Sprint 2 en todos los productos donde aparece.

Las siguientes capturas muestran, para cada repositorio con cambios en el sprint, los contribuidores de GitHub Insights desde la semana en que empezó el sprint, la del 15 de noviembre, hasta su cierre el 30 de noviembre de 2026 (GitHub agrupa los commits por semanas que empiezan en domingo), que cuenta los commits integrados en `main` sin los commits de merge, y el Network graph, que muestra las ramas de trabajo que se integran en `develop` y las versiones que pasan a `main`. La Landing Page no tuvo commits en el sprint.

**Web Application** ([IoTech-2620-8741/qualitrack-web-app](https://github.com/IoTech-2620-8741/qualitrack-web-app))

<p class="apa-label">Figura 553</p>
<p class="apa-title">Contribuidores del repositorio de la Web Application en GitHub Insights durante el Sprint 3</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-contributors-web-app.jpg" alt="GitHub Contributors - Web Application" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los commits por semana integrados en main desde la semana del 15 hasta el 30 de noviembre de 2026 y los integrantes que los realizaron.</p>

<p class="apa-label">Figura 554</p>
<p class="apa-title">Network graph del repositorio de la Web Application</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-network-web-app.jpg" alt="GitHub Network graph - Web Application" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el flujo de GitFlow en los commits más recientes: las ramas de trabajo que se integran en develop y las versiones que pasan de develop a main.</p>

**Cloud REST API (Backend)** ([IoTech-2620-8741/qualitrack-platform](https://github.com/IoTech-2620-8741/qualitrack-platform))

<p class="apa-label">Figura 555</p>
<p class="apa-title">Contribuidores del repositorio del Cloud REST API en GitHub Insights durante el Sprint 3</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-contributors-platform.jpg" alt="GitHub Contributors - Cloud REST API (Backend)" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los commits por semana integrados en main desde la semana del 15 hasta el 30 de noviembre de 2026 y los integrantes que los realizaron.</p>

<p class="apa-label">Figura 556</p>
<p class="apa-title">Network graph del repositorio del Cloud REST API</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-network-platform.jpg" alt="GitHub Network graph - Cloud REST API (Backend)" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el flujo de GitFlow en los commits más recientes: las ramas de trabajo que se integran en develop y las versiones que pasan de develop a main.</p>

**Mobile Application** ([IoTech-2620-8741/qualitrack-mobile-application](https://github.com/IoTech-2620-8741/qualitrack-mobile-application))

<p class="apa-label">Figura 557</p>
<p class="apa-title">Contribuidores del repositorio de la Mobile Application en GitHub Insights durante el Sprint 3</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-contributors-mobile-application.jpg" alt="GitHub Contributors - Mobile Application" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los commits por semana integrados en main desde la semana del 15 hasta el 30 de noviembre de 2026 y los integrantes que los realizaron.</p>

<p class="apa-label">Figura 558</p>
<p class="apa-title">Network graph del repositorio de la Mobile Application</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-network-mobile-application.jpg" alt="GitHub Network graph - Mobile Application" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el flujo de GitFlow en los commits más recientes: las ramas de trabajo que se integran en develop y las versiones que pasan de develop a main.</p>

**Edge API (Edge Service)** ([IoTech-2620-8741/qualitrack-edge-service](https://github.com/IoTech-2620-8741/qualitrack-edge-service))

<p class="apa-label">Figura 559</p>
<p class="apa-title">Contribuidores del repositorio del Edge Service en GitHub Insights durante el Sprint 3</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-contributors-edge-service.jpg" alt="GitHub Contributors - Edge API (Edge Service)" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los commits por semana integrados en main desde la semana del 15 hasta el 30 de noviembre de 2026 y los integrantes que los realizaron.</p>

<p class="apa-label">Figura 560</p>
<p class="apa-title">Network graph del repositorio del Edge Service</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-network-edge-service.jpg" alt="GitHub Network graph - Edge API (Edge Service)" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el flujo de GitFlow en los commits más recientes: las ramas de trabajo que se integran en develop y las versiones que pasan de develop a main.</p>

**Embedded Application (Environment Monitor)** ([IoTech-2620-8741/qualitrack-embedded-environment-monitor](https://github.com/IoTech-2620-8741/qualitrack-embedded-environment-monitor))

<p class="apa-label">Figura 561</p>
<p class="apa-title">Contribuidores del repositorio de la Embedded Application del Monitor de Ambiente en GitHub Insights durante el Sprint 3</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-contributors-embedded-environment-monitor.jpg" alt="GitHub Contributors - Embedded Application (Environment Monitor)" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los commits por semana integrados en main desde la semana del 15 hasta el 30 de noviembre de 2026 y los integrantes que los realizaron.</p>

<p class="apa-label">Figura 562</p>
<p class="apa-title">Network graph del repositorio de la Embedded Application del Monitor de Ambiente</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-network-embedded-environment-monitor.jpg" alt="GitHub Network graph - Embedded Application (Environment Monitor)" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el flujo de GitFlow en los commits más recientes: las ramas de trabajo que se integran en develop y las versiones que pasan de develop a main.</p>

**Embedded Application (Container Monitor)** ([IoTech-2620-8741/qualitrack-embedded-container-monitor](https://github.com/IoTech-2620-8741/qualitrack-embedded-container-monitor))

<p class="apa-label">Figura 563</p>
<p class="apa-title">Contribuidores del repositorio de la Embedded Application del Monitor de Contenedor en GitHub Insights durante el Sprint 3</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-contributors-embedded-container-monitor-1.jpg" alt="GitHub Contributors - Embedded Application (Container Monitor)" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los commits por semana integrados en main desde la semana del 15 hasta el 30 de noviembre de 2026 y los integrantes con más commits.</p>

<p class="apa-label">Figura 564</p>
<p class="apa-title">Contribuidores del repositorio de la Embedded Application del Monitor de Contenedor en GitHub Insights durante el Sprint 3 (continuación)</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-contributors-embedded-container-monitor-2.jpg" alt="GitHub Contributors - Embedded Application (Container Monitor) (continuación)" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra los demás integrantes con sus commits integrados en main.</p>

<p class="apa-label">Figura 565</p>
<p class="apa-title">Network graph del repositorio de la Embedded Application del Monitor de Contenedor</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-vi/sprint-3/team-collaboration-insights/insights-network-embedded-container-monitor.jpg" alt="GitHub Network graph - Embedded Application (Container Monitor)" width="100%">
</div>

<p class="apa-note"><em>Nota.</em> Esta evidencia muestra el flujo de GitFlow en los commits más recientes: las ramas de trabajo que se integran en develop y las versiones que pasan de develop a main.</p>
