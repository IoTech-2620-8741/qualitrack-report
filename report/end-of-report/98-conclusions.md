# Conclusiones
## Conclusiones y recomendaciones

QualiTrack se planteó para cerrar la brecha descrita en el Lean UX Problem Statement (sección 1.2.2.1): en los
laboratorios y almacenes farmacéuticos, el monitoreo de las condiciones ambientales, la detección de una desviación, la
respuesta ante ella y su registro ocurren en procesos separados, lo que alarga el tiempo entre la aparición de una
condición irregular y la acción que la atiende. Al cierre del proyecto, la solución integra en un solo flujo dos
dispositivos IoT, el Edge Service de la estación local, el Cloud REST API y las aplicaciones web y móvil, construidos
en tres sprints y publicados en su versión final. Las conclusiones se presentan según las ocho hipótesis de la sección
1.2.2.3, con lo que se construyó para cada una y la evidencia obtenida; las recomendaciones recogen lo que todavía falta
validar.

**Hipótesis 1 — Dispositivo IoT de monitoreo ambiental.** Se construyeron dos dispositivos sobre ESP32 y el ModestIoT
Nano Framework: el Monitor de Ambiente mide la temperatura, la humedad, la calidad del aire, la luminosidad y el
movimiento, y el Monitor de Contenedor mide la temperatura, la humedad y la luminosidad y registra con su lector RFID
quién lo abre. Ambos envían sus lecturas sin intervención del personal y se comprobaron en simulación con Wokwi, de
punta a punta hasta la Web Application. En la entrevista de validación, el analista de control de calidad valoró saber
en pocos segundos si el laboratorio está bien y consideró que la plataforma le ahorraría tiempo frente a sus formatos
físicos y archivos Excel, lo que apoya la hipótesis. La reducción de los registros manuales todavía debe medirse con
los dispositivos físicos en un laboratorio.

**Hipótesis 2 — Control automático mediante actuadores.** Ante una desviación, los dispositivos actúan sin esperar a
una persona: el Monitor de Contenedor enciende su ventilador en ventilación o en enfriamiento según la severidad,
cambia el color de su LED y hace sonar su buzzer en estado crítico, y el Monitor de Ambiente activa una alarma de
intrusión cuando detecta movimiento con la sala a oscuras. Cada acción se envía al Edge con la métrica y el estado que
la causaron. Lo más importante por aprender, según el Lean UX Canvas, era si los usuarios confían en que el dispositivo
actúe solo: el analista entrevistado no manifestó incomodidad con ninguna acción automática y valoró que los equipos
corrijan el problema de forma autónoma, por lo que la aceptación de la hipótesis quedó validada. El tiempo de primera
respuesta aún debe medirse en un piloto.

**Hipótesis 3 — Procesamiento local de reglas.** Las reglas se evalúan en el propio microcontrolador con el RulesEngine
del framework y los umbrales del perfil que el nodo lee del Edge, con histéresis para no alternar de estado en el borde
de un límite. Si el Edge no responde o el nodo aún no tiene su perfil, sigue evaluando las lecturas y actuando con su
perfil por defecto, de modo que la detección y la primera respuesta no dependen de la red. La hipótesis se cumple en la
simulación; falta comprobarla ante interrupciones reales de la conexión.

**Hipótesis 4 — Edge Service con almacenamiento temporal.** El Edge Service de la estación local guarda en SQLite cada
lectura y cada acción de los nodos y las sincroniza con el Cloud REST API; mientras la nube no las acepta, las conserva
y vuelve a enviarlas. Esto se observó en las pruebas del Sprint 3: cuando la nube rechazó por un error las lecturas que
causaban la recurrencia de una alerta, el Edge las mantuvo pendientes y las reenvió sin perder datos hasta que el error
se corrigió. Desde su versión 2.0.0, el Edge también sigue recibiendo y guardando las lecturas mientras espera su
vinculación con el Gateway, lo que sostiene la hipótesis.

**Hipótesis 5 — Configuración de parámetros y respuestas automáticas.** Los responsables de calidad definen desde la
Web Application los umbrales de cada ambiente, incluida la luminosidad, y las reglas de actuación de sus dispositivos en
perfiles versionados, además de los parámetros BPM de los equipos de proceso. Los nodos leen del Edge la versión
vigente de su perfil y la aplican sin cambiar su firmware. En la entrevista de validación, el analista se sintió seguro
configurando por sí mismo los perfiles ambientales, lo que apoya la hipótesis.

**Hipótesis 6 — Monitoreo web con historial y alertas.** La Web Application reúne el estado actual de cada ambiente y
contenedor, con sus lecturas, su luminosidad y el estado de su cerradura, junto con el historial de mediciones, las
alertas con su recurrencia y las acciones ejecutadas por los dispositivos. El analista entrevistado iniciaría su turno
revisando solo el dashboard, entendió sin explicación el gráfico de desviaciones y prefirió el gráfico de picos para
ubicar la fecha exacta en que una variable salió de especificación. Las evaluaciones según heurísticas encontraron 14
problemas de usabilidad en la aplicación web, y la mayoría se corrigió en el Sprint 3. La hipótesis se considera
validada.

**Hipótesis 7 — Aplicación móvil y notificaciones.** La Mobile Application muestra en su inicio las alertas y los
dispositivos en línea, la telemetría de cada dispositivo frente a su rango y el detalle de cada alerta, y se distribuye
con Firebase App Distribution. La respuesta del analista fue favorable: reemplazaría con ella la pantalla fija de la que
hoy depende y la usaría fuera del horario laboral para monitorear cada cierto tiempo. Sin embargo, las notificaciones
push de las desviaciones (TS85 y US87) no se completaron, por lo que la hipótesis está validada solo en parte: el acceso
remoto al estado de las áreas se logró, pero la atención oportuna de una alerta sin abrir la aplicación todavía no.

**Hipótesis 8 — Trazabilidad y reportes ambientales.** QualiTrack conserva en orden cronológico las mediciones, las
desviaciones, las alertas y sus recurrencias, las acciones automáticas, las atenciones del personal y los registros de
auditoría, y el generador de reportes los reúne en reportes PDF. El analista consideró completo el historial de alertas
y señaló que, ante una auditoría, presentaría el reporte PDF impreso, lo que apoya la hipótesis.

En conjunto, de los tres criterios de éxito del Problem Statement, el primero, que una desviación active una respuesta
automática sin intervención manual, se comprobó en la simulación. Los otros dos, que el personal deje los registros
manuales y consulte el historial directamente desde QualiTrack, dependen de un piloto con los dispositivos físicos. Del
mismo modo, los Business Outcome Assumptions de la sección 1.2.2.2 (los clientes piloto, la conversión a la suscripción
y el costo del dispositivo) quedan por validar con laboratorios reales.

## Recomendaciones

- **Piloto con dispositivos físicos (hipótesis 1 a 4):** construir los dos dispositivos e instalar el Edge Service en
  una Raspberry Pi 4 en un laboratorio piloto, para medir la reducción de los registros manuales, el tiempo de primera
  respuesta y el comportamiento de los nodos y del Edge ante interrupciones reales de la red.
- **Notificaciones push (hipótesis 7):** completar TS85 y US87 y validar con responsables de calidad que la notificación
  de una desviación les llegue a tiempo cuando no están en el laboratorio.
- **Sugerencias de la validación (hipótesis 6 y 8):** diferenciar por colores en los gráficos cuándo una variable se
  acerca a su límite y cuándo sale de especificación, e incluir el gráfico de picos en los reportes PDF, como propuso el
  analista entrevistado.
- **Capacidad del contenedor (hipótesis 1):** revisar las dimensiones del Monitor de Contenedor frente a los volúmenes de
  un lote farmacéutico, la principal inquietud de la entrevista de validación.
- **Usabilidad (hipótesis 6 y 7):** corregir los problemas pendientes de las evaluaciones según heurísticas, como la
  edición de los parámetros BPM en la aplicación web y el orden de las alertas en la aplicación móvil.
- **Más validación (todas las hipótesis):** ampliar las entrevistas de validación a más usuarios de ambos segmentos, en
  especial al personal operativo, y validar con un auditor el reporte PDF como evidencia de cumplimiento BPM.
- **Modelo de negocio:** contrastar en los pilotos los Business Outcome Assumptions, en especial la conversión de los
  pilotos a la suscripción mensual y el costo del dispositivo por área de S/ 300 o menos.

## Video About-the-Team

<div align="center">
  <a href="https://shorturl.at/vze0n">
    <p class="apa-label">Figura 553</p>
    <p class="apa-title">Video About-the-Team de IoTech</p>

    <img src="../assets/img/end-of-report/video-about-the-team.jpg" alt="Video About-the-Team de IoTech" width="100%">
  </a>
</div>

<br>

El video About the Team presenta al equipo **IoTech** y el aporte de cada integrante al desarrollo de **QualiTrack**
durante el Sprint 2. Tiene una duración de 10 minutos y 11 segundos, está en formato Full HD (1920 × 1080) y su
narración está en español.

Cada integrante aparece identificado con su nombre y explica, en primera persona, en qué productos trabajó y qué
construyó:

1. **Ruiz Madrid, Billy Jake.** Unificó el encabezado y el pie de página de la Landing Page y dejó el inglés como idioma
   por defecto. Organizó cada Bounded Context de la aplicación web según Domain-Driven Design, corrigió los módulos de
   alertas y reportes y completó la misma estructura en el backend, conectando los contextos mediante fachadas y capas
   ACL. Publicó las correcciones de usabilidad de la aplicación móvil y programó el firmware del Monitor de Ambiente
   (calidad de aire y movimiento, LED RGB y buzzer), probado en Wokwi. Destaca que en IoT el acuerdo entre capas debe
   ser exacto, porque un solo dato mal enviado hace que se rechace una lectura.
2. **Baca Camargo, Vitaly Arturo.** Participó como desarrollador frontend y UX: investigó a los usuarios mediante
   entrevistas y el análisis de competidores, diseñó las interfaces en Figma y organizó los diseños web y móvil por
   flujos de usuario, con sus escenarios exitosos y alternativos. También compartió prototipos para validar la
   navegación antes de implementarla.
3. **Cutiri Agüero, Fabrizio Alexander.** Se encargó del Bounded Context Inventory Management en la aplicación móvil, la
   aplicación web y el backend (registro de lotes de materia prima y su consumo en la producción de lotes). Configuró la
   autenticación del Edge Service y creó los endpoints del backend para que el Edge genere su API key, obtenga sus
   dispositivos IoT y registre sus mediciones. Además, actualizó el frontend de Angular 21 a Angular 22 y refactorizó los
   estilos de la Landing Page.
4. **Lopez Roman, Franco Mauricio.** Trabajó el Bounded Context Product Batch Management en la aplicación web, la
   aplicación móvil y el Edge Service: vistas de lotes, filtros por rango de fechas y componentes compartidos. Diseñó
   flujos de tareas en Figma y guió las entrevistas de validación con operadores de laboratorio.
5. **Torres Apolinario, Giovany Smith.** Desarrolló junto con Dyron Huapaya el Bounded Context Compliance: en el backend,
   las alertas de cumplimiento y su historial. Mejoró la presentación de los datos en la aplicación web y los títulos de
   las pantallas de la aplicación móvil, desarrolló la parte inicial del Edge Service y su conexión con la nube, y apoyó
   el diseño de la aplicación embebida en Wokwi.
6. **Montes Ramos, Henry Jaredt.** En el Edge Service mejoró la validación de la URL de conexión con la API en la nube
   (protocolo, host y puerto) y añadió pruebas para rechazar direcciones mal formadas. En la aplicación web agregó pruebas
   del manejo centralizado de errores del API. Actualizó las imágenes del equipo en la Landing Page y en el reporte, y
   revisó las correcciones pendientes de la aplicación móvil.
7. **Huapaya Galindo, Dyron.** Contribuyó con mejoras en los repositorios del reporte, el sitio web, la aplicación web, el
   backend y la aplicación móvil, organizadas por objetivos del Sprint 2, y lideró el despliegue de la aplicación web, el
   backend y la aplicación móvil.
8. **Guzmán Cabrejos, Yaku Mateo.** Trabajó el Bounded Context Equipment Management (equipos de laboratorio y
   dispositivos IoT de cada ambiente) en el backend, el Edge Service, la aplicación web y la aplicación móvil. También se
   encargó de IAM y Profiles en la aplicación web y de la arquitectura de la solución en el modelo C4.
9. **Quiroz Caceres, Adrian Alonso.** Rediseñó las interfaces de la aplicación web y de la aplicación móvil, y apoyó al
   resto del equipo en el desarrollo de los demás Bounded Contexts.
   
En su intervención, Yaku Guzmán resume además la forma de trabajo del equipo: coordinar antes de modificar el trabajo
de un compañero y revisar los cambios entre todos antes de integrarlos, lo que permitió avanzar en paralelo y cumplir
los objetivos de cada sprint. Como aprendizaje del curso, destaca haber construido una solución IoT completa, desde el
sensor hasta la nube, en un equipo de nueve personas.

**Enlace del video About-the-Team:** [https://shorturl.at/vze0n](https://shorturl.at/vze0n)
