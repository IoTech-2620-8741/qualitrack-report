# Capítulo V: Solution UI/UX Design

En este capítulo se detallan las decisiones de diseño de producto para la plataforma QualiTrack y su respectiva Landing
Page. Se establecen las guías de estilo visuales, la arquitectura de la información y los criterios que aseguran una
experiencia de usuario (UX) intuitiva y profesional, alineada a las exigencias de la industria farmacéutica y entidades
regulatorias como la DIGEMID.

## 5.1. Style Guidelines

### 5.1.1. General Style Guidelines

El diseño visual de la plataforma **QualiTrack** se rige por una estética limpia, tecnológica y de alta precisión,
reflejando el compromiso de **IoTech** con la integridad de datos en la manufactura farmacéutica. El objetivo es
proyectar un entorno de confianza y profesionalismo que minimice la carga cognitiva del usuario al monitorear variables
críticas.

En este capítulo, detallaremos cada uno de los elementos visuales y de estilo que guían el desarrollo de la aplicación
QualiTrack, siempre siguiendo los principios de Diseño de Experiencia de Usuario (UX) e Interfaz de Usuario (UI) para
garantizar la máxima usabilidad y accesibilidad.

**Branding**

El logotipo principal de QualiTrack está compuesto por un isotipo que integra múltiples elementos semánticos de nuestro
dominio técnico: El Escudo y la Cerradura representan la seguridad inquebrantable, la inmutabilidad de los registros y
el cumplimiento regulatorio frente a DIGEMID. El check central Simboliza la aprobación de calidad (BPM) y la liberación
de lotes de producción. Los Nodos de Circuitos evocan la automatización industrial y la conexión directa a los equipos
mediante telemetría IoT. Y finalmente la tipografía del logo el nombre divide sus conceptos utilizando el azul
tecnológico para la calidad y el verde de cumplimiento para la trazabilidad.

<p class="apa-label">Figura 167</p>
<p class="apa-title">QualiTrack Logo</p>

<p align="center">
  <img src="../../assets/img/main-content/chapter-v/style-guidelines/qualitrack.png" alt="QualiTrack Logo" width="100%">
</p>

**Typography**

La tipografía empleada en QualiTrack será **Rubik**, con sus variantes Light, Regular, Medium, SemiBold, Bold y
ExtraBold. La elección de Rubik se basa en su estética moderna y profesional, que se equilibra con una excelente
legibilidad de datos numéricos en diversas resoluciones y dispositivos (móviles, tabletas, pantallas industriales).
Además, su disponibilidad a través de Google Fonts asegura una carga eficiente y consistente.

La jerarquía tipográfica se establece de la siguiente manera para garantizar claridad y ritmo visual:

* **Títulos principales (H1/Sección heading):** 5rem (aprox. 50px) en escritorio, 4.5rem (aprox. 45px) en móvil.
* **Subtítulos (H2/Sub-headings):** 3rem (aprox. 30px) en escritorio.
* **Títulos de componentes (H3/H4):** 2rem (aprox. 20px) a 2.5rem (aprox. 25px).
* **Cuerpo del texto (p):** 1.6rem (aprox. 16px) con un interlineado de 1.6.
* **Botones y etiquetas (span):** 1.4rem (aprox. 14px) a 1.8rem (aprox. 18px).

<p class="apa-label">Figura 168</p>
<p class="apa-title">Rubik Typography Guide</p>

<p align="center">
  <img src="../../assets/img/main-content/chapter-v/style-guidelines/stylefont.png" alt="Rubik Typography Guide" width="100%">
</p>

Esta distribución garantiza un contraste óptimo entre el texto y el fondo, superando un ratio mínimo de 4.5:1 según las
WCAG 2.1 AA para una accesibilidad superior en entornos de laboratorio.

**Colors**

Nuestra paleta de colores ha sido cuidadosamente seleccionada para evocar sensaciones de pulcritud, profesionalismo
tecnológico y control. Se ha distribuido en tres categorías principales:

**Paleta principal**: Colores que definen la identidad de QualiTrack y se usan en elementos clave.

* **Primario (Verde Azulado / Teal QualiTrack):** var (--primary-color | #0D9488) (referencia principal).
* **Secundario (Azul Pizarra Oscuro):** var (--secondary-color | #0F172A) (para texto principal y elementos
  interactivos).
* **Terciario (Gris Pizarra):** var (--tertiary-color | #64748B) (para texto secundario y detalles).
* **Fondo Claro:** var (--bg-light) (fondos de secciones).
* **Fondo Blanco:** var (--white) (fondos de tarjetas y elementos principales).

**Paleta de Soporte**: Colores complementarios que añaden profundidad y contraste.

* **Gris Neutro:** Para bordes sutiles, líneas divisorias y fondos de alternancia.

**Colores Funcionales**: Reservados para comunicar estados específicos al usuario.

* **Éxito:** Verde (#4CAF50) para confirmaciones y acciones exitosas.
* **Error:** Rojo (#F44336) para alertas y mensajes de error.
* **Advertencia:** Amarillo (#FFC107) para notificaciones y avisos importantes.

<p class="apa-label">Figura 169</p>
<p class="apa-title">QualiTrack Color Palette</p>

<p align="center">
  <img src="../../assets/img/main-content/chapter-v/style-guidelines/color-pallete.png" alt="QualiTrack Color Palette" width="100%">
</p>

Esta combinación cromática refleja los valores de nuestra marca y busca transmitir al público (laboratorios e
instituciones como DIGEMID) una imagen de rigor científico, seguridad y trazabilidad inmutable.

**Spacing**

El espaciado en QualiTrack sigue un sistema de espaciado modular y consistente para garantizar un ritmo visual armonioso
y una jerarquía clara en toda la interfaz. La consistencia en el espaciado ayuda a reducir la carga cognitiva del
usuario y mejora la legibilidad de los reportes técnicos.

* **Espaciado Básico:** Usamos un espaciado base en el sistema de grid. Este valor es la unidad mínima y se multiplica
  para crear espacios más grandes.
* **Margen Interno (Padding) Generoso:** Las secciones principales de la página utilizan un padding vertical de 5rem
  (50px) para crear pausas visuales claras. Los contenedores de tarjetas o elementos secundarios usan padding más
  pequeños, como 3rem a 4rem (30px - 40px), para agrupar el contenido de forma lógica.
* **Espacio entre Elementos:** El espaciado entre elementos relacionados, como las tarjetas de planes o el bloque de
  características (features), varía entre 3rem (30px) y 5rem (50px). Esto mantiene una densidad de información adecuada
  sin abrumar visualmente al usuario frente a las métricas.
* **Line Height del Texto:** El interlineado del texto (line-height) está configurado en 1.6, lo que facilita la lectura
  de párrafos largos y evita que las líneas de datos se sientan demasiado juntas.

**Tono de Comunicación**

La voz y el tono de QualiTrack están diseñados para ser tan confiables y precisos como nuestra telemetría IoT. Nuestro
objetivo es conectar con Jefes de Calidad e Inspectores Públicos de manera altamente profesional y técnica.

* **Tono: Formal y corporativo,** con un enfoque en la precisión. Buscamos proyectar autoridad y dominio sobre
  normativas regulatorias (BPM, Data Integrity), manteniendo la seriedad que exigen los laboratorios farmacéuticos.
* **Actitud: Resolutiva y segura.** El 90% de nuestra comunicación es orientada a la eficiencia y reducción de errores (
  "Eliminación del error humano", "Trazabilidad Inmutable"), mientras que el 10% restante es persuasiva, especialmente
  en los llamados a la acción para solicitar demos.
* **Lenguaje: Técnico y directo.** No evitamos la jerga de la industria, ya que nuestro usuario final la utiliza a
  diario (ej. LIMS, DIGEMID, Autoclaves, Telemetría). Nos enfocamos en los beneficios operativos que QualiTrack aporta a
  las líneas de producción.
* **Voz: Experta y vanguardista.** Posicionamos a QualiTrack como el estándar de la industria 4.0 en manufactura
  farmacéutica, siendo el escudo digital frente a las inspecciones regulatorias.

Este enfoque comunicacional busca generar confianza corporativa, asegurando a los laboratorios que están automatizando
sus procesos de forma segura, y a las entidades de salud pública, que la plataforma garantiza la transparencia absoluta
de los datos.

### 5.1.2. Web, Mobile and IoT Style Guidelines

**Web Style Guidelines**

Las directrices de estilo web de **QualiTrack** se centran en la precisión técnica, la inmutabilidad de los datos y la
eficiencia operativa. Nuestro objetivo es crear una experiencia visual que refleje la misión de nuestra plataforma:
digitalizar y automatizar el control de calidad farmacéutico con un diseño limpio, tecnológico y altamente funcional.

**1) Layout**

* **Sistema de Grid:** Utilizamos un diseño de cuadrícula flexible para garantizar que el contenido de QualiTrack se
  adapte perfectamente a cualquier resolución. Este enfoque permite que las tarjetas de telemetría y los planes de
  suscripción se ajusten dinámicamente, manteniendo el orden y la coherencia visual necesarios en un entorno industrial.
* **Headers y Footers:** El encabezado (header) es fijo en la parte superior, proporcionando acceso constante a la
  navegación principal y a los botones de acceso al sistema (*Sign In*, *Sign Up*). El pie de página (footer) es
  completo y funcional, centralizando los enlaces legales, información de contacto institucional y la suscripción a
  actualizaciones.
* **Cards:** Las tarjetas son el componente central de nuestra interfaz para estructurar información crítica. Se
  utilizan para destacar los pilares de nuestra oferta (IoT, *Compliance*, Auditorías) y los planes de precios. Cuentan
  con bordes redondeados y sombras suaves para darles una apariencia moderna y "elevada", facilitando la lectura de
  parámetros técnicos.

**2) Responsive Design**

* **Desktop:** La navegación principal es totalmente visible en la barra superior junto a las acciones de usuario. El
  contenido se presenta en múltiples columnas para un uso eficiente del espacio en monitores de estaciones de trabajo de
  laboratorio.
* **Tablet:** Los elementos de la cuadrícula se adaptan a un diseño de dos columnas. Los botones y campos táctiles
  mantienen un tamaño adecuado para facilitar la interacción con guantes o en movimiento.
* **Mobile:** La experiencia está optimizada para una sola columna. La navegación se desplaza a un menú desplegable, y
  todos los elementos interactivos son grandes y claros, ideales para supervisores que monitorean la planta desde
  dispositivos móviles.

**3) Interaction Design**

* **Botones:** Nuestros botones son llamativos y utilizan los colores de marca. Cuentan con efectos visuales lineales al
  pasar el cursor para confirmar la interactividad. El botón principal de llamado a la acción destaca claramente para
  incentivar la conversión.
* **Formularios:** El formulario de contacto en el pie de página es sencillo y directo, ofreciendo una guía visual
  rápida y coherente en toda la página.

**4) Images and Icons**

* **Imágenes:** Se utilizan fotografías de alta calidad que evocan el entorno farmacéutico moderno: científicos en
  laboratorios y plantas de manufactura digitalizadas. Las imágenes están optimizadas para carga rápida y refuerzan el
  mensaje de tecnología aplicada a la seguridad de la salud.
* **Íconos:** Empleamos un estilo lineal y minimalista. Estos íconos representan visualmente servicios críticos como la
  telemetría IoT (antena), gestión de lotes (matraz) y cumplimiento regulatorio (escudo), ofreciendo una guía visual
  rápida y coherente en toda la página.

**5) Repositorio Central**

* **Organización:** El proyecto sigue una estructura de archivos lógica y modular. Los activos visuales se encuentran en
  `public/assets/images`, los estilos en `public/assets/styles/style.css`, y la lógica interactiva en
  `public/assets/scripts/main.js`.
* **Versionado:** Usamos **Git** como sistema de control de versiones para gestionar los cambios en el código y asegurar
  que todo el equipo de IoTech trabaje sobre la versión más estable y actualizada del producto.

**Mobile Style Guidelines**

**1) Layout y Grid**

* **Orientación:** La aplicación está optimizada para modo vertical (portrait). Las vistas de historial de telemetría
  (gráficos con líneas de umbral) también funcionan en landscape.
* **Columna única:** Todo el contenido se presenta en una sola columna, con padding horizontal fijo de **16 dp**,
  siguiendo Material Design 3.
* **Área táctil mínima:** Todos los elementos interactivos (botones, ítems de lista, íconos de acción) tienen un área
  táctil mínima de **48 × 48 dp**, pensada para el Operario que trabaja con guantes dentro del laboratorio.
* **Cards de lectura:** Altura mínima de 80 dp, con el valor de la lectura en tipografía grande (H2). Un borde lateral
  de 4 dp en el color de estado (verde/amarillo/rojo) identifica la condición sin leer el número.

**2) Navegación — Bottom Navigation Bar**

<p class="apa-label">Tabla 40</p>
<p class="apa-title">2) Navegación — Bottom Navigation Bar</p>

| Destino       | Ícono Material    | Descripción de uso por rol                                                                                             |
|---------------|-------------------|------------------------------------------------------------------------------------------------------------------------|
| **Home**      | `space_dashboard` | Panel del laboratorio: alertas abiertas, lotes en proceso, materiales con stock bajo y últimas alertas.                |
| **Telemetry** | `monitor_heart`   | Telemetry Dashboard: última lectura por métrica (temperatura, humedad, luminosidad) y gráfico de las últimas 24 horas. |
| **Alerts**    | `notifications`   | Alertas activas e historial. El Operario y el QA Manager atienden y resuelven; el Auditor solo consulta.               |
| **Batches**   | `inventory_2`     | Lotes de producción y de materia prima, con estado, vencimiento y trazabilidad.                                        |
| **More**      | `menu`            | Accesos secundarios: inventario, equipos, reportes, perfil, preferencias de notificación e idioma.                     |

* El destino activo se resalta con un indicador (pill) de color primario suave detrás del ícono; las etiquetas siempre
  están visibles.

**3) Tipografía Mobile**

<p class="apa-label">Tabla 41</p>
<p class="apa-title">3) Tipografía Mobile</p>

| Elemento                  | Tamaño | Peso     | Uso                                              |
|---------------------------|--------|----------|--------------------------------------------------|
| H1 — Título de pantalla   | 22 sp  | Bold     | Nombre de la sección activa                      |
| H2 — Título de card       | 18 sp  | SemiBold | Nombre del ambiente/contenedor, valor de lectura |
| H3 — Subtítulo / Etiqueta | 16 sp  | Medium   | Nombre de la métrica (Temperatura, Humedad)      |
| Body — Texto de contenido | 14 sp  | Regular  | Descripciones, notas                             |
| Caption — Metadatos       | 12 sp  | Regular  | Hora de la última lectura, ID del dispositivo    |
| Button label              | 14 sp  | Medium   | Etiquetas de botones de acción                   |

* Interlineado: **1.5** para cuerpo de texto y **1.2** para encabezados.

**4) Colores en contexto móvil**

* **Fondo de pantalla:** `#F3F4F6` (gris azulado muy claro).
* **Fondo de card:** `#FFFFFF` con sombra `elevation: 1`.
* **Color de acento:** verde azulado (teal) para el ítem activo de la barra inferior, los *chips* seleccionados y la
  serie de la gráfica; títulos en azul marino.
* **Colores de estado:** verde = `NORMAL`, amarillo = `WARNING`, rojo = `CRITICAL`, azul = información/vinculación,
  gris = `Requiere revisión` (sin lectura en 5 minutos). Siempre acompañados de ícono y texto de estado.

**5) Componentes principales**

* **Reading Card:** Nombre de la métrica, valor actual (H2 bold), unidad, estado (`NORMAL` / `WARNING` / `CRITICAL`) y
  hora de la lectura. Íconos `trending_up` / `trending_down` / `trending_flat` complementan el color.
* **Environment Card:** Código y nombre del ambiente, uso (laboratorio, producción, almacén), calidad de aire en ppm,
  movimiento y badge de conexión del Monitor de Ambiente.
* **Container Card:** Identificador del Monitor de Contenedor, temperatura, humedad, luz, acción automática activa
  (`air` ventilación, `ac_unit` enfriamiento) y estado del servo (`lock` / `lock_open`).
* **Alert Card y Banner:** La alerta (una por incidente, por dispositivo y métrica) muestra severidad, estado (Sin
  atender → Atendida → Resuelta) y botones `Atender` y `Resolver`. Una alerta crítica nueva aparece como banner rojo
  (`#F44336`) con el botón `Ver detalle`.
* **Telemetry Chart:** Gráfico de líneas (últimas 24 h) con selector de métrica (Temperature, Humidity, Luminosity) y de
  rango (15 min, 1 h, 6 h) mediante *filter chips*. Dibuja el rango normal (línea verde discontinua) y el rango crítico
  (línea roja discontinua) sobre la serie, con leyenda: Temperature, Warning, Critical, Normal range, Critical range.
* **Metric Card:** Card con ícono de la métrica, valor en tipografía grande, chip de estado (`Normal`, `Warning`,
  `Critical`), rangos configurados (por ejemplo "normal 15–25 °C · critical 10–30 °C") y fecha/hora de la lectura. Se
  muestran dos por fila.
* **Notification Bell:** Campanita en la barra superior con contador de avisos sin leer; se actualiza cada 30 segundos.
* **Batch Status Chip:** Chip de estado del lote (Cuarentena, Liberado, Observado, Rechazado; Pendiente, En proceso) y
  de vencimiento (vigente, por vencer, vencido).
* **Search Bar, FAB y Empty State:** Search bar con filtrado desde el segundo carácter; FAB (56 dp) `add` en listas que
  permiten crear registros (según rol); empty state con ícono de 80 dp y texto H3.

**6) Interaction Design**

* **Pull-to-refresh:** En todas las listas, en Telemetry y en Alerts.
* **Transiciones:** `slide` horizontal entre pantallas; las Reading Cards usan `fade` al actualizarse.
* **Push (Firebase Cloud Messaging):** Una alerta crítica envía un push con deep link que abre el detalle de la alerta,
  sin pasar por Home.
* **Retroalimentación háptica:** Vibración corta (50 ms) al confirmar una acción (atender o resolver una alerta).
  Vibración larga (200 ms) al recibir una alerta crítica con la app en primer plano.

**7) Variaciones por rol**

<p class="apa-label">Tabla 42</p>
<p class="apa-title">7) Variaciones por rol</p>

| Elemento             | QA Manager                                      | Operario                                                       | Auditor                                |
|----------------------|-------------------------------------------------|----------------------------------------------------------------|----------------------------------------|
| Home                 | Panel completo del laboratorio                  | Alertas abiertas y lotes en proceso                            | Panel en solo lectura                  |
| Telemetry            | Lecturas y edición de perfiles ambientales      | Lecturas de los ambientes y contenedores                       | Solo lectura                           |
| Alertas              | Atender, resolver y "Avisar por correo"         | Atender y resolver                                             | Solo consulta                          |
| Batches e inventario | Revisión de lotes (liberar, observar, rechazar) | Recibir lotes, guardarlos en contenedores y registrar consumos | Solo lectura                           |
| Acciones disponibles | Gestión completa del laboratorio                | Operación diaria                                               | Sin escritura (puede editar su perfil) |

**8) Accesibilidad**

* **Contraste de texto:** Ratio mínimo 4.5:1 (WCAG 2.1 AA).
* **Descriptores de accesibilidad:** Todos los íconos y botones incluyen `contentDescription` (TalkBack / VoiceOver).
  Las lecturas incluyen métrica, unidad y estado (por ejemplo, "Temperatura del contenedor A01: 4,8 grados Celsius,
  estado normal").
* **Tamaño de fuente dinámico:** Respeta la configuración del sistema hasta `sp × 1.3`.
* **Color nunca como único indicador:** Todo estado se acompaña de ícono y texto, igual que en el LED de los
  dispositivos. **9) Consistencia cross-platform con los dispositivos IoT**

<p class="apa-label">Tabla 43</p>
<p class="apa-title">8) Accesibilidad</p>

| Estado del sistema              | LED del dispositivo       | Interfaz Móvil                                                |
|---------------------------------|---------------------------|---------------------------------------------------------------|
| Operación normal (`NORMAL`)     | Verde — pulso lento       | Borde card verde + badge "Normal"                             |
| Advertencia (`WARNING`)         | Amarillo — parpadeo lento | Borde card amarillo + badge "Warning" + acción de ventilación |
| Alerta crítica (`CRITICAL`)     | Rojo — parpadeo rápido    | Borde card rojo + Alert Banner + vibración larga              |
| Requiere revisión               | Rojo — sólido fijo        | Badge gris "Requiere revisión" + ícono `signal_wifi_off`      |
| Acceso RFID autorizado          | Verde — sólido 2 s        | Evento de acceso con ícono `lock_open`                        |
| Acceso RFID denegado            | Rojo — 3 destellos        | Evento de acceso con ícono `lock` en rojo                     |
| Movimiento detectado (ambiente) | Azul — destello breve     | Indicador `directions_run` en la Environment Card             |
| Vinculación al Edge             | Azul — pulso suave        | Badge azul "Vinculando"                                       |

**IoT Style Guidelines**

Los dispositivos IoT de **QualiTrack** son el punto de contacto físico del sistema con el laboratorio o almacén
farmacéutico. Operan en segundo plano de forma continua y solo se manifiestan cuando existe un estado relevante, por lo
que cualquier información visual o sonora debe ser **comprensible en menos de dos segundos**, sin conocimientos técnicos
previos.

Estos lineamientos aplican a los componentes de la capa Embedded:

- **Monitor de Ambiente** (*Dispositivo Ambiental*, ESP32): uno por ambiente. Mide calidad de aire (ppm) y movimiento,
  señaliza con LED y buzzer, y hace sonar una sirena si detecta movimiento con la sala a oscuras.
- **Monitor de Contenedor** (*Container Monitor*, ESP32): varios por ambiente. Mide temperatura, humedad y luz, lee
  etiquetas RFID, muestra la información en una pantalla y ejecuta acciones automáticas (ventilación, enfriamiento y
  servo de cierre).
- **Edge Device**: gateway que recibe las lecturas de los ESP32, las envía a la nube con la hora en que se midieron,
  descarga el perfil ambiental vigente y reporta las acciones ejecutadas.
  Todos deben ser coherentes con la aplicación web y móvil en lenguaje visual, codificación de color y terminología
  (`NORMAL`, `WARNING`, `CRITICAL`, Requiere revisión).

**Principios de Diseño para Dispositivos IoT**

1. **Invisibilidad funcional**: el dispositivo no requiere atención durante la operación normal.
2. **Legibilidad inmediata**: el Operario debe interpretar el estado de un vistazo, incluso con poca luz.
3. **Consistencia cross-platform**: el mismo color, ícono y término en dispositivo, app móvil y web. Un estado rojo en
   el dispositivo es rojo en la app.
4. **Mínima fricción operativa**: se prioriza la automatización (ventilación, enfriamiento, cierre del servo) sobre la
   interacción manual.
5. **Diseño inclusivo**: los indicadores no dependen solo del color; se complementan con patrones de parpadeo, sonido y
   texto en pantalla.
6. **Trazabilidad BPM**: toda lectura y acción del dispositivo queda registrada con su hora para la auditoría exigida
   por las BPM de DIGEMID.
7. **Resiliencia ante desconectividad**: si no hay lectura en 5 minutos, el dispositivo pasa a **Requiere revisión** y
   lo comunica visualmente.

**Dispositivo 1 — Monitor de Ambiente (Dispositivo Ambiental)**

**Descripción General**

<p class="apa-label">Tabla 44</p>
<p class="apa-title">Descripción general del Monitor de Ambiente</p>

| Atributo          | Detalle                                                                                        |
|-------------------|------------------------------------------------------------------------------------------------|
| Tipo              | Dispositivo ESP32 de montaje en pared o techo                                                  |
| Ubicación         | Uno por ambiente del laboratorio o almacén                                                     |
| Función principal | Medir calidad de aire (ppm) y detectar movimiento                                              |
| Modo de operación | Pasivo y continuo; envía lecturas al Edge Device                                               |
| Evento disparador | Calidad de aire fuera del rango normal (`WARNING`) o crítico (`CRITICAL`) del perfil ambiental, o movimiento con la sala a oscuras (intrusión) |

**Diseño Físico**

- **Forma**: carcasa cuadrada de perfil bajo, de 110 × 110 mm y 56 mm de profundidad, con el lente del sensor de
  movimiento al centro y el LED RGB de estado sobre él, visible desde cualquier punto del ambiente.
- **LED de estado**: dentro de un tubo guía de luz con difusor opalino, que crea un resplandor circular suave y legible
  a distancia sin deslumbrar.
- **Ventilación**: rejillas frontales a ambos lados y aberturas laterales para el sensor de calidad de aire, sin exponer
  la electrónica.
- **Buzzer**: perforaciones en la parte inferior de la cara frontal.
- **Alimentación**: entrada USB-C de 5 V en la cara inferior.
- **Instalación**: placa de montaje en pared o techo, a unos 2,2 m de altura.
- **Material**: plástico ABS, fácil de limpiar con desinfectantes de uso en laboratorio.
- **Identificación**: etiqueta con el ID del dispositivo y el código del ambiente asignado.

**Indicador LED de Estado**

<p class="apa-label">Tabla 45</p>
<p class="apa-title">Indicador LED de estado del Monitor de Ambiente</p>

| Estado del Sistema   | Color LED | Patrón | Descripción                                                                                      |
|----------------------|-----------|--------|--------------------------------------------------------------------------------------------------|
| **Calibración**      | Azul      | Fijo   | Primeros 30 s tras el encendido: el sensor de calidad de aire mide su referencia en aire limpio. |
| **Operación normal** | Verde     | Fijo   | Calidad de aire dentro del rango normal.                                                         |
| **Advertencia**      | Amarillo  | Fijo   | Calidad de aire fuera del rango normal.                                                          |
| **Alerta crítica**   | Rojo      | Fijo   | Calidad de aire fuera del rango crítico.                                                         |
| **Falla del sensor** | Morado    | Fijo   | El sensor de calidad de aire no responde. Revisar su conexión.                                   |
| **Intrusión**        | Rojo      | Parpadeo cada 0,5 s | Movimiento con la sala a oscuras (menos de 50 lux). Dura hasta que el sensor de movimiento deja de detectar; después vuelve el color de la calidad de aire. |

> El color de la calidad de aire se mantiene fijo mientras dura el estado y no depende de la red: sin conexión con el
> Edge, el nodo sigue evaluando la calidad de aire. Con la luz encendida el movimiento no cambia el color, porque se
> espera personal en el ambiente; con la sala a oscuras activa la alerta de intrusión, que tiene prioridad sobre el
> color de la calidad de aire. Cada movimiento se registra como lectura. *Requiere revisión* lo calcula la nube cuando
> no llegan lecturas en 5 minutos y se muestra en las aplicaciones web y móvil.

**Buzzer**

<p class="apa-label">Tabla 46</p>
<p class="apa-title">Patrones del buzzer del Monitor de Ambiente</p>

| Evento                         | Patrón de sonido                                   |
|--------------------------------|----------------------------------------------------|
| Operación normal               | Silencio                                           |
| Advertencia (`WARNING`)        | Un pitido de 200 ms al entrar en el estado         |
| Alerta crítica (`CRITICAL`)    | Un tono de 500 ms cada 2 s mientras dura el estado |
| Calibración y falla del sensor | Silencio; el LED indica el estado                  |
| Intrusión (movimiento a oscuras) | Sirena continua tipo bomberos: el tono sube de 600 a 1500 Hz en 1 s y baja en el siguiente, hasta que deja de detectarse movimiento |

> Los avisos de calidad de aire deben ser audibles en el ambiente sin interferir con la operación del laboratorio. La
> sirena de intrusión es fuerte a propósito, para que los responsables se den cuenta de que alguien entró: solo suena
> con la sala a oscuras, fuera de la operación, y mientras suena calla los pitidos de calidad de aire.

**Interacción**

El nodo no tiene botones: se enciende al conectarlo a la alimentación USB, calibra el sensor de calidad de aire durante
30 s y después funciona sin intervención del personal, que sigue su estado en el LED, el buzzer y las aplicaciones web y
móvil.

**Imagen del dispositivo**

La infografía resume los lineamientos del Monitor de Ambiente. Muestra la cara frontal con el LED RGB en su difusor,
el sensor de movimiento, el sensor de aire y el buzzer, junto con los estados del LED, los eventos del buzzer, las
especificaciones y el recorrido de una lectura hasta convertirse en alerta. Su diseño físico detallado se presenta en la
sección 5.6.

<p class="apa-label">Figura 170</p>
<p class="apa-title">Monitor de Ambiente</p>

<p align="center"><img src="../../assets/img/main-content/chapter-v/style-guidelines/environment-monitor.png" alt="Monitor de Ambiente" width="100%"></p>

**Dispositivo 2 — Monitor de Contenedor**

**Descripción General**

<p class="apa-label">Tabla 47</p>
<p class="apa-title">Descripción general del Monitor de Contenedor</p>

| Atributo          | Detalle                                                                                                              |
|-------------------|----------------------------------------------------------------------------------------------------------------------|
| Tipo              | Gabinete IoT con ESP32 integrado para lotes de fármacos y materias primas                                            |
| Ubicación         | Varios por ambiente; uno por contenedor monitoreado (cadena de frío, almacén de materias primas, producto terminado) |
| Función principal | Medir temperatura, humedad y luz; leer etiquetas RFID; ejecutar acciones automáticas                                 |
| Modo de operación | Continuo; los actuadores responden a las reglas del perfil ambiental                                                 |
| Evento disparador | Lectura fuera del rango normal o crítico del perfil del monitor                                                      |

**Diseño Físico**

- **Forma**: gabinete de 450 × 450 × 600 mm con puerta frontal y tres bandejas perforadas y extraíbles para viales y
  cajas de lote.
- **Panel del marco**: junto a la puerta, reúne la pantalla OLED, el lector RFID (con ícono de
  ondas) y el buzzer, para leer el estado y acercar la tarjeta en un mismo punto.
- **Cierre**: puerta con burlete de sellado y pestillo movido por el servo; solo abre con una etiqueta autorizada.
- **LED de estado**: en el marco superior del gabinete.
- **Ventilación**: ventilador de 5 V en un lateral y rejilla de salida de aire en el lado opuesto.
- **Electrónica**: compartimento sellado sobre el gabinete, con tapa de ABS para no bloquear la señal Wi-Fi del ESP32 y
  entrada USB-C de 5 V.
- **Material**: acero inoxidable con aislamiento de poliuretano, resistente a desinfectantes y a la humedad propia de
  cámaras frías.

**Indicador LED de Estado**

<p class="apa-label">Tabla 48</p>
<p class="apa-title">Indicador LED de estado del Monitor de Contenedor</p>

| Estado del Sistema      | Color LED | Patrón                 | Descripción                                                                              |
|-------------------------|-----------|------------------------|------------------------------------------------------------------------------------------|
| **Operación normal**    | Verde     | Pulso lento            | Temperatura, humedad y luz dentro del rango normal.                                      |
| **Advertencia**         | Amarillo  | Parpadeo lento         | Fuera del rango normal. Se activa la ventilación.                                        |
| **Alerta crítica**      | Rojo      | Parpadeo rápido        | Fuera del rango crítico. Se activa el enfriamiento.                                      |
| **Requiere revisión**   | Rojo      | Sólido fijo            | Sin respuesta del Edge en 5 minutos o un sensor en falla. Revisar red, energía o sensor. |
| **Acceso autorizado**   | Verde     | Sólido 2 segundos      | Etiqueta RFID válida; el servo abre el contenedor por 10 segundos.                       |
| **Acceso denegado**     | Rojo      | 3 destellos            | Etiqueta RFID no válida; el servo permanece cerrado.                                     |
| **Vinculación al Edge** | Azul      | Pulso suave y continuo | El Edge todavía no aceptó al nodo.                                                       |

> Una alerta crítica tiene prioridad sobre la señal de revisión, y esta sobre una advertencia. Los patrones de acceso
> se muestran sobre el estado y luego el LED vuelve a él. El color no depende de la red: sin el Edge, el nodo sigue
> evaluando sus lecturas con el último perfil recibido o con su perfil por defecto.

**Acciones Automáticas**

<p class="apa-label">Tabla 49</p>
<p class="apa-title">Acciones automáticas del Monitor de Contenedor</p>

| Evento                            | Acción                                 |
|-----------------------------------|----------------------------------------|
| Temperatura en `WARNING`          | Ventilación                            |
| Temperatura en `CRITICAL`         | Enfriamiento, además de la ventilación |
| RFID autorizado                   | El servo abre                          |
| RFID no autorizado                | El servo permanece cerrado             |
| Fin del tiempo de apertura (10 s) | El servo cierra                        |
| Lectura vuelve a `NORMAL`         | Se apaga la acción                     |

> Las reglas (métrica + estado → acción) se definen en el perfil ambiental del monitor; una regla de `WARNING` sigue
> activa en `CRITICAL`. El Edge entrega el perfil vigente y el nodo reporta cada acción con su causa y resultado
> (ejecutada o fallida). Una métrica vuelve a un estado mejor solo cuando entra en su rango con un margen de 0.5 °C,
> 2 % HR o 10 lux, para no encender y apagar las acciones alrededor de un límite. Mientras el Edge no le entrega un
> perfil, el nodo usa uno por defecto (`NORMAL` de 15 a 25 °C, de 30 a 60 % HR y hasta 200 lux).

**Buzzer**

<p class="apa-label">Tabla 50</p>
<p class="apa-title">Patrones del buzzer del Monitor de Contenedor</p>

| Evento                      | Patrón de sonido                                                                 |
|-----------------------------|----------------------------------------------------------------------------------|
| Operación normal            | Silencio                                                                         |
| Advertencia (`WARNING`)     | Un pitido de 200 ms al entrar en el estado                                       |
| Alerta crítica (`CRITICAL`) | Un tono de 500 ms cada 2 s, hasta que una etiqueta autorizada reconoce la alarma |
| Acceso autorizado           | Un pitido corto de 120 ms                                                        |
| Acceso denegado             | Un tono grave de 800 ms                                                          |

**Pantalla OLED**

Jerarquía de información:

1. **Identificador del contenedor** y su estado general (ej. `CNT-001  NORMAL`).
2. **Temperatura, humedad y luz**, cada una con su valor, unidad y estado (`NORMAL` / `WARNING` / `CRITICAL`, o
   `FAULT` si su sensor falla).
3. **Acción activa** (`AUTO`, `VENTILATION`, `COOLING` o `VENT+COOL`) y **estado del cierre** (`LOCKED` / `OPEN`).
4. **Conectividad** con el Edge (`ONLINE`, `LINKING` u `OFFLINE`) y `ALARM ACK` cuando el personal reconoció la alarma.
   Mensajes temporales (3 s): `ACCESS GRANTED` o `ACCESS DENIED`, con el UID de la etiqueta.

**Interacción**

El nodo no tiene botones: se enciende al conectarlo a la alimentación USB, y el personal interactúa con él acercando su
etiqueta RFID al lector, que abre el contenedor y, en `CRITICAL`, reconoce la alarma local.

**Imagen del dispositivo**

La infografía resume los lineamientos del Monitor de Contenedor en una sola lámina. Muestra el gabinete con la
ubicación de cada elemento de interfaz (LED, pantalla OLED, lector RFID, buzzer, cerradura, ventilador y rejilla) y la
tabla de estados del LED con su color y patrón. Incluye además las especificaciones, las acciones automáticas y la
jerarquía de la pantalla OLED. Su diseño físico detallado se presenta en la sección 5.6.

<p class="apa-label">Figura 171</p>
<p class="apa-title">Monitor de Contenedor</p>

<p align="center"><img src="../../assets/img/main-content/chapter-v/style-guidelines/container-monitor.png" alt="Monitor de Contenedor" width="100%"></p>

**Edge Device**

<p class="apa-label">Tabla 51</p>
<p class="apa-title">Descripción general del Edge Device</p>

| Atributo          | Detalle                                                                                             |
|-------------------|-----------------------------------------------------------------------------------------------------|
| Tipo              | Raspberry Pi 4 Model B que ejecuta el servicio Edge                                                 |
| Función principal | Recibir lecturas de los ESP32, enviarlas a la nube, descargar el perfil vigente y reportar acciones |
| Ubicación         | Dentro del laboratorio, conectada a la misma red local que los nodos ESP32                          |
| Modo de operación | Continuo; conserva las lecturas pendientes si se pierde la conexión a internet                      |

Al no tener indicadores propios, el estado del Edge se comunica desde el registro (log) del servicio y desde la
aplicación:

<p class="apa-label">Tabla 52</p>
<p class="apa-title">Indicación de estados del Edge Device</p>

| Estado del Sistema                    | Indicación en el registro del Edge        | Indicación en la aplicación                    |
|---------------------------------------|-------------------------------------------|------------------------------------------------|
| **Operación normal (con internet)**   | Mensaje verde: "Conectado a la nube"      | Dispositivos con estado *Conectado*            |
| **Sin internet, red local activa**    | Mensaje amarillo: "Sin internet, en cola" | Lecturas con retraso, sin pérdida de datos     |
| **Sin comunicación con dispositivos** | Mensaje rojo: "Sin lecturas de nodos"     | Dispositivos en *Requiere revisión* tras 5 min |
| **Recibiendo lectura de un ESP32**    | Registro de cada lectura recibida         | —                                              |

### Flujo de la lectura a la alerta

1. El dispositivo mide y el Edge envía la lectura a la nube con la hora en que se midió.
2. El backend la evalúa con el perfil vigente: `NORMAL`, `WARNING` o `CRITICAL`.
3. Si el estado empeora, Compliance abre una alerta (una por dispositivo y métrica) o la escala si pasó a crítica.
4. La campanita avisa a todo el laboratorio; si es crítica, también se envía un correo.
5. Si el monitor tiene una regla para ese estado, ejecuta la acción y la reporta.
6. Cuando la lectura vuelve a normal se registra la normalización; la alerta sigue abierta hasta que una persona la
   resuelva.
