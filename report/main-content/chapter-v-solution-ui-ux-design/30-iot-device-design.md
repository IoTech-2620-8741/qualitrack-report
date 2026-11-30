## 5.6. Diseño de los dispositivos IoT

Además del diseño de experiencia e interfaces de las aplicaciones web y móvil, se detalla a continuación el diseño de
los dispositivos IoT de QualiTrack. Estos dispositivos son responsables de capturar, procesar y transmitir las
condiciones físicas de los laboratorios y almacenes farmacéuticos (calidad de aire, movimiento, temperatura, humedad y
luz), de ejecutar acciones automáticas sobre los contenedores (ventilación y apertura controlada) y de registrar los
accesos mediante RFID. La solución está compuesta por dos nodos con ESP32 (**Monitor de Ambiente** y **Monitor de
Contenedor**) y un **Edge**, una Raspberry Pi 4 que recibe los datos de los nodos y los reenvía a la nube.

Para el diseño metodológico se adopta el enfoque de los 12 pasos propuesto por Balestrieri et al. (2018), aplicado **al
conjunto de la solución IoT**. Las decisiones se relacionan con la arquitectura de información (estados `NORMAL`,
`WARNING` y `CRITICAL`, perfil ambiental, alertas por incidente y estado de conexión *Requiere revisión*) y con la guía
de estilos para las interfaces físicas de los dispositivos IoT (colores, patrones de LED, sonidos y pantalla OLED).

#### Paso 1: Definición de los requisitos del sistema

<p class="apa-label">Tabla 53</p>
<p class="apa-title">Paso 1: Definición de los requisitos del sistema</p>

| Criterios                                  | Especificación Técnica                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Capacidades de Suministro de Energía**   | **Entorno de operación:** Los nodos operan de forma estática en interiores (laboratorio, almacén de materias primas y cámaras de frío), con acceso permanente a la red eléctrica.<br>**Entrada de alimentación:** USB de 5 V. El Monitor de Ambiente requiere ≥ 1 A y el Monitor de Contenedor ≥ 2 A, por el pico del servo y del ventilador.<br>**Restricciones:** Al contar con red eléctrica no se usan baterías ni energy harvesting. El Edge es una Raspberry Pi 4 alimentada con una fuente USB-C de 5 V / 3 A, conectada a la misma red local. |
| **Restricciones de Latencia (Time-Delay)** | **Muestreo periódico:** El Monitor de Ambiente envía una lectura cada 60 s y el Monitor de Contenedor cada 30 s. Cada lectura funciona además como señal de vida: si no hay lectura ni acción en 5 minutos, el dispositivo pasa a *Requiere revisión*.<br>**Reacción local:** La señal local (LED, pantalla, buzzer) y la acción automática deben ejecutarse en ≤ 1 s desde que la lectura supera un umbral.<br>**Transmisión de eventos críticos:** La latencia desde el nodo hasta el estado persistido en la nube debe ser menor a 2.0 s.          |

#### Paso 2: Elección de la tipología de sistema IoT

<p class="apa-label">Tabla 54</p>
<p class="apa-title">Paso 2: Elección de la tipología de sistema IoT</p>

| Parámetro de Clasificación              | Estructura Definida                                                               | Justificación Técnica                                                                                                                                                                       |
|-----------------------------------------|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Suministro de Energía**               | Alimentado por red (Network-Powered)                                              | El laboratorio y el almacén cuentan con tomas de corriente junto a los puntos de instalación.                                                                                               |
| **Restricción de Retardo (Time-Delay)** | Tiempo real flexible (Soft Real-Time)                                             | Un retraso de pocos segundos en la visualización no compromete la seguridad; lo crítico es que la acción local ocurra de inmediato y que quede registro con la hora de medición.            |
| **Tipología Final**                     | **Network-powered Soft Real-Time IoT System con actuación local en lazo cerrado** | Cada nodo mide, evalúa las reglas del perfil y actúa (ventilador, servo, buzzer, LED) sin depender de la nube; el Edge y la nube centralizan el registro, las alertas y las notificaciones. |

#### Paso 3: Definición de requisitos para la capa física

<p class="apa-label">Tabla 55</p>
<p class="apa-title">Paso 3: Definición de requisitos para la capa física</p>

| Parámetro                                       | Definición y Requisitos Técnicos                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Configuración de Elementos**                  | **Monitor de Ambiente (1 por ambiente):** 1 ESP32. <br>Sensores: 1 sensor de movimiento (PIR) y 1 sensor MQ-135. <br>Actuadores: 1 LED RGB de cátodo común (con una resistencia de 220 Ω por color) y 1 buzzer.<br>**Monitor de Contenedor (varios por ambiente):** 1 ESP32 por contenedor; <br>Sensores: 1 sensor de temperatura y humedad (DHT22), 1 Sensor de luz (BH1750) y lector RFID (RC522); <br>Actuadores: 1 ventilador con PWM (transistor 2N2222 y diodo 1N4007), 1 servo de cierre, 1 servo indicador de la velocidad del ventilador, 1 LED RGB, 1 buzzer y 1 pantalla OLED de 0.96". |
| **Incertidumbre Objetivo (Target Uncertainty)** | **Sensor de temperatura:** ±0.5 °C entre −40 y 80 °C (DHT22).<br>**Sensor de humedad:** ±2 % HR.<br>**Sensor de Luz:** Resolución de 1 lux y ±20 % típico.<br>**Calidad de aire:** Lectura indicativa para tendencias y umbrales; no es una medición metrológica certificada.<br>**Sensor de Movimiento:** Detección binaria de presencia.                                                                                                                                                                                         |
| **Precisión del Actuador**                      | Servo con dos posiciones (abierto y cerrado) con error de ±5°. Ventilador con tres niveles por PWM (apagado, 50 % en ventilación y 100 % en enfriamiento simulado) e histéresis; el servo indicador muestra el nivel (≈ 4°, 89° y 173°). Patrones de LED y buzzer con temporización de ±50 ms. La pantalla OLED se actualiza en ≤ 1 s tras un cambio de estado.                                                                                                                                                                                                                                                                            |
| **Interfaces Digitales**                        | ADC de 12 bits (MQ-135), GPIO digital (PIR y buzzer), bus de un solo hilo (DHT), I2C (OLED y BH1750), SPI (RC522) y PWM (servos, LED RGB y transistor del ventilador).                                                                                                                                                                                                                                                                                                                                              |
| **Capacidad de Procesamiento Local**            | ESP32 de doble núcleo a 240 MHz con 520 KB de SRAM. Funciones requeridas en el firmware: 1) calibración del MQ-135 en aire limpio y promedio móvil (ventana deslizante) de la luz para atenuar ruido; 2) evaluación de las reglas del perfil con histéresis; 3) validación de la etiqueta RFID; 4) patrones de LED y buzzer no bloqueantes; 5) envío de lecturas con la hora de medición. Tiempo de procesamiento local requerido: < 100 ms.                                                                      |

#### Paso 4: Definición de requisitos para la capa de intercambio de datos

<p class="apa-label">Tabla 56</p>
<p class="apa-title">Paso 4: Definición de requisitos para la capa de intercambio de datos</p>

| Parámetro                               | Definición Técnica                                                                                                                                                                                                                                           |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Latencia de Transporte Local**        | El retraso desde el nodo hasta el Edge debe ser menor a 100 ms en condiciones normales de red.                                                                                                                                                               |
| **Medio Físico de Transmisión**         | Inalámbrico, Wi-Fi 2.4 GHz (802.11 b/g/n), para evitar cableado de red dentro de las áreas controladas.                                                                                                                                                      |
| **Topología de Red**                    | Estrella: todos los nodos del laboratorio se conectan al punto de acceso, que los enlaza con el Edge.                                                                                                                                                        |
| **Rango Operativo**                     | Cobertura de 20 a 30 m en interiores. En cámaras frías metálicas debe verificarse la señal.                                                                                                                                                                  |
| **Consumo Máximo de Potencia de Radio** | Hasta ≈ 250 mA durante la transmisión Wi-Fi del ESP32. La fuente debe sostener este pico junto con el servo y el ventilador sin caídas de tensión que alteren la lectura del MQ-135.                                                                         |
| **Criptografía y Seguridad**            | Red local con WPA2/WPA3. Cada nodo se identifica ante el Edge con su identificador y la clave API que este le emitió. El Edge envía a la nube por HTTPS/TLS. Las lecturas y acciones del Edge no se duplican (mismo dispositivo, métrica y momento). Hoy el Edge usa la cuenta de un operario; las credenciales propias del dispositivo están pendientes. |

#### Paso 5: Definición de requisitos para la capa de información

<p class="apa-label">Tabla 57</p>
<p class="apa-title">Paso 5: Definición de requisitos para la capa de información</p>

| Criterios                                   | Especificación de Capa                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|---------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Perfiles de Usuario**                     | **QA Manager:** define los perfiles ambientales, atiende y resuelve alertas, revisa lotes.<br>**Operario:** opera el laboratorio, atiende y resuelve alertas, registra recepción y consumo de materiales.<br>**Auditor:** consulta telemetría, alertas e historial en solo lectura.                                                                                                                                                                                                       |
| **Distribución de Servicios**               | **Monitoreo:** última lectura y gráfico de 24 h por métrica, con estado `NORMAL`, `WARNING` o `CRITICAL`.<br>**Alertas:** una alerta por incidente, con escalamiento y registro de normalización.<br>**Control de acceso:** registro de aperturas autorizadas y denegadas por RFID.<br>**Acciones automáticas:** historial de acciones ejecutadas o fallidas con su causa.<br>**Estado de conexión:** *Conectado* o *Requiere revisión* según la última lectura.                          |
| **Arquitectura de Procesamiento y Cómputo** | **En el nodo (ESP32):** adquisición, filtrado, evaluación de las reglas del perfil, control de actuadores y señales locales.<br>**En el Edge (Raspberry Pi):** recepción de lecturas, validación del dispositivo, buffer, reenvío a la nube, descarga del perfil vigente y reporte de acciones.<br>**En la nube (Spring Boot, MySQL):** evaluación de cada lectura contra el perfil, gestión de alertas, estado de conexión, notificaciones (campanita y correo) y reportes de auditoría. |

#### Paso 6: Definición de requisitos para la capa de servicios de aplicación

<p class="apa-label">Tabla 58</p>
<p class="apa-title">Paso 6: Definición de requisitos para la capa de servicios de aplicación</p>

| Servicio                          | Especificación de la Interfaz                                                                                                                                                                                                    | Complejidad del Cliente                                 |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| **Visualización de Telemetría**   | Pantalla *Telemetry Dashboard* con tarjetas por métrica (valor, estado, rangos normal y crítico y hora) y gráfico de las últimas 24 h con selector de métrica (Temperature, Humidity, Luminosity) y de rango (15 min, 1 h, 6 h). | **Baja:** renderizado pasivo de los datos del backend.  |
| **Alertas**                       | Lista de alertas con severidad y estado (sin atender, atendida, resuelta) y acciones *Atender*, *Resolver* y envío de correo. Campanita con avisos cada 30 s.                                                                    | **Baja:** consumo de API REST y renderizado.            |
| **Perfiles y Dispositivos**       | Gestión del perfil ambiental (cada cambio crea una versión que el Edge descarga) y registro de los dispositivos IoT con su identificador del Edge, serie y firmware.                                                             | **Media:** formularios con validación y versionado.     |
| **Control de Acceso e Historial** | Historial de accesos RFID y de acciones automáticas, con filtros por contenedor y fecha.                                                                                                                                         | **Media:** filtrado y ordenamiento de datos temporales. |
| **Reportes de Auditoría**         | Reportes de telemetría, alertas e inventario para inspecciones BPM.                                                                                                                                                              | **Media:** consulta y exportación.                      |

#### Paso 7: Elección de la arquitectura de las capas de intercambio de datos y de información

**Selección Tecnológica de Arquitectura:**

* **Capa de Intercambio de Datos (Local):** Los nodos ESP32 envían sus lecturas por Wi-Fi a un servicio Edge que se
  ejecuta en una Raspberry Pi 4 (protocolo local **HTTP/JSON**, con MQTT como alternativa). El Edge guarda las lecturas
  pendientes y las reenvía cuando recupera la conexión, de modo que la operación local no depende de Internet.
* **Capa de Integración de Información (Nube):** Backend en **Spring Boot** con persistencia en **MySQL**. El Edge
  reenvía las lecturas y acciones por **HTTPS REST** y descarga el perfil ambiental vigente (Cloud → Edge).

**Análisis Detallado de Retardo en el Flujo de Datos:**

<p class="apa-label">Tabla 59</p>
<p class="apa-title">Análisis Detallado de Retardo en el Flujo de Datos</p>

| Origen                                        | Destino               | Protocolo / Canal                | Latencia Estimada (ms) | Acción Operativa                                                                  |
|-----------------------------------------------|-----------------------|----------------------------------|------------------------|-----------------------------------------------------------------------------------|
| Nodo (ESP32)                                  | Edge (Raspberry Pi)   | HTTP sobre Wi-Fi local           | 100                    | Envío de la lectura con su hora de medición.                                      |
| Edge (Raspberry Pi)                           | Servicio Edge         | Local                            | 20                     | Validación del dispositivo, deduplicación y puesta en cola.                       |
| Edge (Raspberry Pi)                           | Backend (Spring Boot) | HTTPS / WAN (REST)               | 500                    | Reenvío cifrado de la lectura a la nube.                                          |
| Backend                                       | MySQL                 | Conexión interna                 | 150                    | Persistencia, evaluación contra el perfil y apertura o escalamiento de la alerta. |
| **Latencia total hasta el estado persistido** |                       |                                  | **770 ms (0.77 s)**    | Menor al límite de 2.0 s del Paso 1.                                              |
| Backend                                       | App web y móvil       | HTTPS (consulta de la campanita) | hasta 30 000           | La campanita se actualiza cada 30 s; no forma parte del límite de 2.0 s.          |

#### Paso 8: Elección de sensores y actuadores

<p class="apa-label">Tabla 60</p>
<p class="apa-title">Paso 8: Elección de sensores y actuadores</p>

| Parámetro Físico          | Modelo de Componente                                              | Justificación e Integración Técnica                                                                                                                                                                                                     |
|---------------------------|-------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Movimiento**            | Sensor PIR HC-SR501 (Ada, 2025)                                               | Salida digital con alcance de 3 a 7 m y consumo en reposo de microamperios. Se conecta a un GPIO del ESP32.                                                                                                                             |
| **Calidad de aire**       | Módulo MQ-135 (Hanwei Electronics, s.f.)                                                     | Salida analógica sensible a amoníaco, benceno y otros gases. Su salida llega a 5 V, por lo que se reduce con un divisor resistivo (2.2 kΩ y 3.3 kΩ a tierra, ≈ 3.0 V) antes del ADC del ESP32. Requiere precalentamiento y calibración. |
| **Temperatura y humedad** | Sensor digital DHT22 (Aosong Electronics, s.f.)                                              | Salida de un solo hilo con exactitud de ±0.5 °C y ±2 % HR, suficiente para los rangos de un contenedor, incluida la cadena de frío. Se alimenta con 3.3 V, el nivel de los GPIO del ESP32.                                              |
| **Luz**                   | Sensor BH1750 (ROHM Semiconductor, 2011)                                                     | Salida digital I2C con resolución de 1 lux, adecuada para detectar aperturas o exposición a luz en el contenedor.                                                                                                                       |
| **Identificación**        | Lector RFID RC522 (NXP Semiconductors, 2016)                                                 | Lee etiquetas de 13.56 MHz a corta distancia por SPI. Permite controlar quién abre cada contenedor.                                                                                                                                     |
| **Interfaz Local**        | Pantalla OLED SSD1306 (Solomon Systech, 2008), LED RGB y buzzer                           | La OLED muestra el estado y los valores en el contenedor. El LED RGB de cada nodo comunica el estado de un vistazo y el buzzer refuerza las alertas.                                                                                    |
| **Actuación**             | Servos SG90 de cierre e indicador (Tower Pro, s.f.) y ventilador de 5 V con transistor 2N2222 | El servo de cierre abre o cierra el contenedor. El ventilador se maneja con PWM a través del transistor (resistencia de base de 1 kΩ), ya que el pin no puede alimentarlo directamente: gira a media velocidad en ventilación y a velocidad completa en enfriamiento, y un diodo 1N4007 protege al transistor cuando se detiene. El servo indicador muestra esa velocidad. |

#### Paso 9: Elección del microcontrolador y transceptores de radio del dispositivo

<p class="apa-label">Tabla 61</p>
<p class="apa-title">Paso 9: Elección del microcontrolador y transceptores de radio del dispositivo</p>

| Rol en la Red                           | Modelo de Hardware     | Transceptor Integrado           | Justificación Metodológica                                                                                                                                                                                    |
|-----------------------------------------|------------------------|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nodo Sensor (Ambiente y Contenedor)** | ESP32 DevKit (Espressif Systems, 2026a, 2026b)           | Wi-Fi 2.4 GHz (802.11 b/g/n)    | SoC de 32 bits de doble núcleo con radio integrado, ADC de 12 bits y buses I2C, SPI, PWM y de un solo hilo. Sus 520 KB de SRAM permiten ejecutar a la vez el stack Wi-Fi, las lecturas y la lógica de reglas. |
| **Concentrador (Edge)**                 | Raspberry Pi 4 Model B (Raspberry Pi Ltd., 2026) | Wi-Fi de doble banda + Ethernet | Computadora de placa única de 1.5 GHz (ARM Cortex-A72) con capacidad para ejecutar el servicio Edge, recibir varios nodos en paralelo, guardar lecturas pendientes y reenviarlas por HTTPS a la nube.         |

#### Paso 10: Definición de los algoritmos de procesamiento de datos

<p class="apa-label">Tabla 62</p>
<p class="apa-title">Paso 10: Definición de los algoritmos de procesamiento de datos</p>

| Nombre del Algoritmo                     | Responsabilidad y Lógica                                                                                                                                                                                       | Nivel de Ubicación  |
|------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| **Filtrado por Promedio Móvil**          | Atenúa el ruido de las lecturas de luz (BH1750) con una ventana de N muestras (N = 10): `Valor filtrado = (1/N) · Σ Sᵢ`. En el MQ-135, el ruido lo absorben la calibración de R0 y la histéresis.              | Nodo (ESP32)        |
| **Normalización de Variables**           | Convierte la salida del DHT en °C y % HR validando su checksum, y la del BH1750 en lux. Descarta lecturas corruptas.                                                                                           | Nodo (ESP32)        |
| **Estimación de Calidad de Aire**        | Convierte el voltaje del MQ-135 (tras el divisor) en una lectura indicativa en ppm con una curva de calibración (relación Rs/R0). R0 se obtiene al encender el nodo, promediando las muestras de 30 s en aire limpio. | Nodo (ESP32)        |
| **Evaluación de Reglas con Histéresis**  | Compara cada lectura con los rangos del perfil y aplica la regla *métrica + estado → acción*, que sigue activa mientras la métrica esté en ese estado o en uno peor; la histéresis evita encendidos y apagados continuos. En el Monitor de Contenedor, la temperatura en `WARNING` enciende la ventilación y en `CRITICAL` suma el enfriamiento (ambos en el ventilador: al 50 % en ventilación y al 100 % con el enfriamiento), con una histéresis de 0.5 °C, 2 % HR y 10 lux; mientras el Edge no le entrega un perfil, usa uno por defecto (`NORMAL` de 15 a 25 °C, de 30 a 60 % HR y hasta 200 lux). En el Monitor de Ambiente, la histéresis es de 20 ppm. En ambos nodos, el estado se muestra en el LED RGB y el buzzer suena una vez en `WARNING` y cada 2 s en `CRITICAL`. | Nodo (ESP32)        |
| **Control de Acceso RFID**               | Lee el UID de la etiqueta y lo valida contra las etiquetas autorizadas del nodo: si está autorizada, el servo abre el contenedor por 10 s con señal verde; si no, el contenedor sigue cerrado con señal roja y buzzer. Una etiqueta autorizada en `CRITICAL` también reconoce la alarma local y silencia el buzzer. Cada lectura se envía al Edge. | Nodo (ESP32)        |
| **Máquina de Estados de Señales**        | Genera de forma no bloqueante los patrones del LED RGB y del buzzer según el estado del sistema. En el Monitor de Contenedor, el LED pulsa en verde en `NORMAL`, parpadea en amarillo en `WARNING` y en rojo en `CRITICAL`, queda en rojo fijo si requiere revisión (sin respuesta del Edge en 5 minutos o con un sensor en falla) y pulsa en azul mientras se vincula al Edge. | Nodo (ESP32)        |
| **Buffer y Reenvío (Store-and-Forward)** | Guarda las lecturas y acciones pendientes y las reenvía sin duplicar (mismo dispositivo, métrica y momento). Descarga el perfil vigente y lo propaga a los nodos.                                              | Edge (Raspberry Pi) |
| **Evaluación de Estado y Alertas**       | Clasifica cada lectura como `NORMAL`, `WARNING` o `CRITICAL`, abre una alerta por incidente, la escala si pasa a crítica y registra la normalización.                                                          | Nube (Backend)      |
| **Verificación de Conexión**             | Marca el dispositivo como *Conectado* si hubo una lectura o acción en los últimos 5 minutos; si no, *Requiere revisión*.                                                                                       | Nube (Backend)      |

#### Paso 11: Análisis del esfuerzo computacional de los algoritmos

<p class="apa-label">Tabla 63</p>
<p class="apa-title">Paso 11: Análisis del esfuerzo computacional de los algoritmos</p>

| Algoritmo                           | Complejidad Temporal (Big O)      | Complejidad Espacial            | Tiempo Estimado de Ejecución | Ubicación           |
|-------------------------------------|-----------------------------------|---------------------------------|------------------------------|---------------------|
| Filtrado por promedio móvil         | O(N)                              | O(N) (buffer de N muestras)     | 10 ms                        | Nodo (ESP32)        |
| Normalización de variables          | O(1)                              | O(1)                            | 5 ms                         | Nodo (ESP32)        |
| Estimación de calidad de aire       | O(1)                              | O(1)                            | 5 ms                         | Nodo (ESP32)        |
| Evaluación de reglas con histéresis | O(R), con R reglas del perfil     | O(R)                            | 5 ms                         | Nodo (ESP32)        |
| Control de acceso RFID              | O(A), con A etiquetas autorizadas | O(A)                            | 30 ms                        | Nodo (ESP32)        |
| Máquina de estados de señales       | O(1)                              | O(1)                            | < 1 ms por ciclo             | Nodo (ESP32)        |
| Buffer y reenvío                    | O(1) por lectura                  | O(P), con P lecturas pendientes | 20 ms                        | Edge (Raspberry Pi) |
| Evaluación de estado y alertas      | O(1) por lectura                  | O(1)                            | 150 ms                       | Nube (Backend)      |
| Verificación de conexión            | O(D), con D dispositivos          | O(D)                            | 50 ms                        | Nube (Backend)      |

**Justificación Técnica del Esfuerzo Computacional:**

* **Complejidad temporal:** el único algoritmo que crece con el número de muestras es el promedio móvil, O (N), con N =
  10. El resto son comparaciones y operaciones aritméticas directas.
* **Tiempo de ejecución:** a 240 MHz, los cálculos locales toman pocos milisegundos. El tiempo dominante es la espera de
  los sensores (el DHT22 entrega una lectura cada 2 s), no la capacidad del microcontrolador.
* **Uso de memoria:** los búferes y las reglas del perfil ocupan una fracción mínima de los 520 KB de SRAM, lo que deja
  espacio para el stack Wi-Fi.
* **Rendimiento del Edge:** el servicio Edge solo valida, almacena y reenvía, por lo que una Raspberry Pi 4 atiende a
  varios nodos sin sobrecargarse.
* Los tiempos de esta tabla son estimaciones que deben validarse con mediciones en el firmware.

#### Paso 12: Definición de la interfaz de usuario gráfica

<p class="apa-label">Tabla 64</p>
<p class="apa-title">Paso 12: Definición de la interfaz de usuario gráfica</p>

| Módulo de Interfaz                     | Plataformas de Visualización                | Elementos Clave de la UI                                                                                       | Justificación Funcional                                                                              |
|----------------------------------------|---------------------------------------------|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| **Señalización Física**                | LED RGB, buzzer y pantalla OLED             | Colores por estado (verde `NORMAL`, amarillo `WARNING` y rojo `CRITICAL`; en el Monitor de Ambiente, azul mientras calibra y morado si falla su sensor; en el Monitor de Contenedor, rojo fijo si requiere revisión y azul mientras se vincula al Edge), sonido de alerta y, en la OLED, el contenedor, sus tres métricas con su estado, la acción activa, el cierre y el enlace con el Edge. | Permite al Operario conocer el estado de un vistazo, incluso con poca luz y sin abrir la aplicación. |
| **Telemetry Dashboard**                | Aplicación móvil y web                      | Tarjetas por métrica con estado y rangos; gráfico de 24 h con selectores de métrica y rango.                   | Muestra la última lectura y la tendencia frente a los rangos normal y crítico.                       |
| **Alertas y Campanita**                | Aplicación móvil y web                      | Lista de alertas con severidad y estado, acciones *Atender* y *Resolver*, contador de avisos.                  | Concentra la atención de incidentes y deja trazabilidad de quién actuó.                              |
| **Gestión de Dispositivos y Perfiles** | Aplicación web                              | Registro de dispositivos IoT, estado *Conectado* o *Requiere revisión*, edición de perfiles ambientales.       | Permite configurar el sistema sin intervenir el firmware.                                            |
| **Historial de Accesos y Acciones**    | Aplicación web                              | Eventos de apertura autorizada o denegada y acciones automáticas con su resultado.                             | Aporta evidencia para auditorías BPM.                                                                |

### Diseño físico y de circuito de los dispositivos IoT

Por otro lado, se presenta la propuesta de diseño físico y de circuito de los dispositivos IoT, la cual muestra los
componentes utilizados y cómo se conectan con el ESP32 de cada nodo.

**Diseño del circuito:**

En la siguiente imagen, elaborada en Cirkit Designer (Cirkit Design LLC, s.f.), se muestran los dos nodos de la solución. A la izquierda, el
**Monitor de Ambiente** (PIR, MQ-135, buzzer y LED RGB). A la derecha, el **Monitor de Contenedor** (OLED, BH1750,
RC522, DHT, servo, ventilador con transistor, LED RGB y buzzer).

<p class="apa-label">Figura 307</p>
<p class="apa-title">Circuito de los dispositivos IoT en Cirkit Designer</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/qualitrack-circuit.png" alt="Circuito de los dispositivos IoT en Cirkit Designer" width="100%">
</div>

**Conexiones del Monitor de Ambiente:**

<p class="apa-label">Tabla 65</p>
<p class="apa-title">Conexiones del Monitor de Ambiente</p>

| Componente             | Pin del componente | Conexión en el ESP32                        | Observación                                                                          |
|------------------------|--------------------|---------------------------------------------|--------------------------------------------------------------------------------------|
| Sensor PIR             | VCC / D / GND      | 3V3 / GPIO 27 / GND                         | Salida digital de presencia.                                                         |
| MQ-135                 | VCC / AO / GND     | 5V / GPIO 34 / GND                          | AO pasa por un divisor de 2.2 kΩ y 3.3 kΩ a tierra (≈ 3.0 V). DO queda sin conexión. |
| Buzzer                 | + / −              | GPIO 25 / GND                               | Sonido de alerta.                                                                    |
| LED RGB (cátodo común) | R / G / B / GND    | GPIO 4 / 16 / 17 (con 220 Ω cada uno) / GND | Señal de estado del ambiente.                                                        |

**Conexiones del Monitor de Contenedor:**

<p class="apa-label">Tabla 66</p>
<p class="apa-title">Conexiones del Monitor de Contenedor</p>

| Componente             | Pin del componente                         | Conexión en el ESP32                        | Observación                            |
|------------------------|--------------------------------------------|---------------------------------------------|----------------------------------------|
| Pantalla OLED SSD1306  | VDD / SCK / SDA / GND                      | 3V3 / GPIO 22 / GPIO 21 / GND               | Bus I2C compartido.                    |
| Sensor BH1750          | VCC / SCL / SDA / GND                      | 3V3 / GPIO 22 / GPIO 21 / GND               | ADDR sin conexión (dirección 0x23).    |
| Lector RC522           | 3.3V / GND / MOSI / MISO / SCK / SDA / RST | 3V3 / GND / GPIO 23 / 19 / 18 / 5 / 2       | Bus SPI.                               |
| Sensor DHT22           | VCC / DATA / GND                           | 3V3 / GPIO 15 / GND                         | Temperatura y humedad.                 |
| Servo                  | Señal / VCC / GND                          | GPIO 13 / 5V / GND                          | Cierre del contenedor.                 |
| Ventilador 5 V         | + / −                                      | 5V / colector del 2N2222                    | Emisor del 2N2222 a GND.               |
| Diodo 1N4007           | Cátodo / ánodo                             | 5V / colector del 2N2222                    | En paralelo con el ventilador.         |
| Transistor 2N2222      | Base                                       | GPIO 26 (con 1 kΩ)                          | Ventilador con PWM (1 kHz).            |
| Servo indicador        | Señal / VCC / GND                          | GPIO 32 / 5V / GND                          | Velocidad del ventilador.              |
| LED RGB (cátodo común) | R / G / B / GND                            | GPIO 4 / 16 / 17 (con 200 Ω cada uno) / GND | Señal de estado.                       |
| Buzzer                 | + / −                                      | GPIO 25 / GND                               | Sonido de alerta y de acceso denegado. |

El **Edge** (Raspberry Pi 4) no requiere circuito adicional: se alimenta por USB-C y se comunica con los nodos y la nube
por Wi-Fi o Ethernet.

**Observaciones de diseño para validar antes de armar el prototipo:**

* Los pines GPIO 2 y 15 son *strapping pins* del ESP32: deben estar en un nivel definido durante el arranque. Si el
  RC522 causa problemas al iniciar, se puede mover a otro GPIO libre (por ejemplo, GPIO 27). El ventilador usa el
  GPIO 26 y no el GPIO 12, otro *strapping pin*, porque este fija el voltaje de la memoria flash al arrancar y una carga
  en él puede impedir que la placa inicie.
* Cada color del LED RGB consume menos de 10 mA con su resistencia de 220 Ω, dentro de lo que entrega un GPIO del
  ESP32, por lo que el Monitor de Ambiente funciona con la fuente USB de 1 A.
* Los servos y el ventilador se alimentan desde el pin de 5 V del ESP32; si hay reinicios, se deben usar una fuente
  suficiente y un condensador de desacople.

**Circuito de cada nodo:**

Las siguientes imágenes separan el circuito de cada nodo para leer con más detalle sus conexiones. En el Monitor de
Ambiente, el PIR y el MQ-135 son las entradas y el LED RGB y el buzzer las salidas locales. En el Monitor de Contenedor
se distinguen los tres buses: I2C, compartido por la pantalla OLED y el BH1750; SPI, del lector RC522; y un solo hilo,
del DHT22. Los actuadores van conectados a pines de salida: los servos por PWM y el ventilador, también por PWM, a través del 2N2222.

<p class="apa-label">Figura 308</p>
<p class="apa-title">Circuito del Monitor de Ambiente en Cirkit Designer</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/environment-monitor-circuit.png" alt="Circuito del Monitor de Ambiente en Cirkit Designer" width="100%">
</div>

<p class="apa-label">Figura 309</p>
<p class="apa-title">Circuito del Monitor de Contenedor en Cirkit Designer</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/container-monitor-circuit.png" alt="Circuito del Monitor de Contenedor en Cirkit Designer" width="100%">
</div>

**Diseño físico:**

El diseño físico traslada el circuito a un objeto que el personal del laboratorio puede instalar, limpiar y leer de un
vistazo. Cada dispositivo se presenta con un boceto de sus vistas (con medidas y ubicación de uso) y una vista
explosionada que muestra cómo se arman sus piezas. El Monitor de Contenedor se presenta además con su plano general de
conjunto.

**Monitor de Ambiente**

El Monitor de Ambiente es una carcasa cuadrada de ABS de 110 × 110 mm y 56 mm de profundidad (45 mm sin la placa de
montaje). Se instala uno por ambiente, en pared o techo, a unos 2,2 m de altura, para que el sensor PIR cubra la zona de
trabajo y el LED se vea desde cualquier punto de la sala.

La cara frontal reúne todo lo que el personal necesita ver u oír:

* **LED RGB con difusor opalino**, en la parte superior: el difusor suaviza la luz en un halo circular, de modo que el
  estado (`NORMAL`, `WARNING`, `CRITICAL`) se reconoce de lejos sin deslumbrar.
* **Lente PIR**, al centro: un domo que amplía el campo de detección de movimiento del sensor.
* **Rejillas de aire** a ambos lados y **ventilación lateral**: dejan que el aire del ambiente llegue al MQ-135, sin
  exponer la electrónica.
* **Perforaciones del buzzer**, en la parte inferior: el sonido de alerta sale al ambiente sin abrir la carcasa.

La entrada de 5 V por USB-C está en la cara inferior de la carcasa.

<p class="apa-label">Figura 310</p>
<p class="apa-title">Boceto del Monitor de Ambiente: vistas, medidas e instalación</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/environment-monitor-sketch.jpg" alt="Boceto del Monitor de Ambiente: vistas, medidas e instalación" width="100%">
</div>

La vista explosionada muestra el orden de montaje de arriba hacia abajo:

1. **Difusor opalino** y **tubo guía de luz**, que llevan la luz del LED RGB de la placa hasta la cara frontal.
2. **Tapa frontal**, con las aberturas del PIR, del aire y del buzzer.
3. **Lente Fresnel** del PIR, alineada con el sensor de la placa.
4. **Placa del circuito**, con el MQ-135, el sensor PIR, el LED RGB y el buzzer, conectada al **ESP32** por cables.
5. **Base posterior**, que aloja la placa y la entrada USB-C.
6. **Placa de montaje a pared**, que se fija primero y sobre la que se encaja el dispositivo.

Separar la placa de montaje permite retirar el dispositivo para mantenimiento o recalibración del MQ-135 sin volver a
perforar la pared.

<p class="apa-label">Figura 311</p>
<p class="apa-title">Vista explosionada del Monitor de Ambiente</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/environment-monitor-exploded-view.jpg" alt="Vista explosionada del Monitor de Ambiente" width="100%">
</div>

**Monitor de Contenedor**

El Monitor de Contenedor no es un módulo que se pega a un mueble: es el propio contenedor. Se diseña como un gabinete
de 450 × 450 × 600 mm, de acero inoxidable con aislamiento de poliuretano (PU), para guardar viales y cajas de lote de
fármacos y materias primas en almacenes y laboratorios. Así, los sensores miden exactamente el aire en el que están los
lotes, y el acceso queda controlado por la propia puerta.

Sus partes principales son:

* **Puerta con burlete** y **cerradura con servo**: el burlete sella la cámara para mantener la temperatura y la
  humedad; el servo SG90 mueve un pestillo que solo se abre con una etiqueta RFID autorizada.
* **Panel del marco**, junto a la puerta: reúne la **pantalla OLED**, el **lector RFID** y el **buzzer**, para que el
  operario lea el estado y acerque su tarjeta en el mismo punto.
* **LED de estado**, en el marco superior del gabinete.
* **Tres bandejas perforadas** y extraíbles: dejan circular el aire entre los lotes y facilitan la carga y la limpieza.
* **Ventilador de 5 V** en un lateral y **rejilla de salida de aire** en el lado opuesto: renuevan el aire de la cámara
  cuando la temperatura pasa a `WARNING`.
* **Compartimento electrónico sellado** sobre el gabinete, con **tapa de ABS**: aísla el ESP32 y la placa de conexiones
  de la cámara, y la tapa de plástico evita que el acero bloquee la señal Wi-Fi.
* **Entrada USB-C de 5 V** en la parte superior trasera.

<p class="apa-label">Figura 312</p>
<p class="apa-title">Boceto del Monitor de Contenedor: vistas, bandeja e instalación</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/container-monitor-sketch.jpg" alt="Boceto del Monitor de Contenedor: vistas, bandeja e instalación" width="100%">
</div>

La vista explosionada muestra cómo se reparten los componentes. La electrónica de control (ESP32, placa de conexiones y
entrada USB-C) queda arriba, en el compartimento sellado. Desde ahí, el cableado baja por el interior hasta los
sensores: el **BH1750** y el sensor de temperatura y humedad, ubicados entre las bandejas para medir donde están los
lotes. También llega a los elementos del panel del marco (**OLED**, **RC522** y **buzzer**), al **servo** del pestillo y
al **ventilador** con su rejilla.

<p class="apa-label">Figura 313</p>
<p class="apa-title">Vista explosionada del Monitor de Contenedor</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/container-monitor-exploded-view.jpg" alt="Vista explosionada del Monitor de Contenedor" width="100%">
</div>

**Plano general de conjunto del Monitor de Contenedor**

El plano reúne en una lámina A3 apaisada, a escala 1:5, la vista isométrica explosionada, la vista frontal con la puerta
abierta, el corte lateral con el flujo de aire y el detalle del compartimento electrónico. Se acompaña de la leyenda de
componentes, los elementos estructurales, la asignación de pines del ESP32 y el flujo de datos: contenedor (ESP32) →
Wi-Fi → Edge (Raspberry Pi) → nube QualiTrack → aplicaciones web y móvil.

El diseño pasó por dos iteraciones:

* **Prototipo v1** (10/11/2026): proponía enfriar la cámara con un **módulo Peltier** con disipadores y una compuerta de
  ventilación movida por el servo, alimentados con una fuente de 12 V / 5 V y un módulo de relés. Esto exigía una fuente
  de 220 VAC dentro del gabinete y una etapa de potencia aparte.

<p class="apa-label">Figura 314</p>
<p class="apa-title">Plano general del Monitor de Contenedor, prototipo v1</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/container-monitor-blueprint-v1.jpg" alt="Plano general del Monitor de Contenedor, prototipo v1" width="100%">
</div>

* **Prototipo v2** (15/11/2026): se ajustó al firmware construido. Todo el circuito funciona a 5 V / 3,3 V desde una
  sola entrada USB-C (2 A); el ventilador se conmuta con un transistor 2N2222 en lugar de relés; el servo SG90 traba la
  puerta en lugar de mover una compuerta; y el panel del marco incorpora la pantalla OLED, el lector RFID y el buzzer.
  El enfriamiento se representa con la ventilación del gabinete, lo que simplifica la alimentación y deja un prototipo
  que se puede armar y simular en Wokwi (Wokwi, s.f.-b).

<p class="apa-label">Figura 315</p>
<p class="apa-title">Plano general del Monitor de Contenedor, prototipo v2</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/container-monitor-blueprint-v2.jpg" alt="Plano general del Monitor de Contenedor, prototipo v2" width="100%">
</div>

La asignación de pines del plano v2 coincide con la tabla de conexiones de esta sección (DHT22 en GPIO 15, I2C en
GPIO 21 / 22, RC522 en GPIO 5 / 2 y 18 / 23 / 19, servo en GPIO 13, buzzer en GPIO 25 y LED RGB en GPIO 4 / 16 / 17),
salvo dos cambios posteriores al plano: el ventilador pasó del GPIO 12 al GPIO 26, ahora con PWM y un diodo 1N4007, y se
agregó el servo indicador de su velocidad en el GPIO 32.

### Flujos de interacción de los dispositivos IoT

Los flujos de interacción representan la forma en que las personas, el hardware y el sistema QualiTrack se relacionan
durante la operación diaria. Permiten evidenciar que el diseño responde también a decisiones de instalación, monitoreo,
control de acceso y atención de alertas.

**Flujo 1: Instalación y encendido de los dispositivos IoT**

Describe la puesta en marcha: el operador instala el dispositivo, lo conecta a la alimentación, el ESP32 verifica sus
componentes y se vincula con el Edge, que registra el nodo y lo reenvía a la nube.

<p class="apa-label">Figura 316</p>
<p class="apa-title">Flujo 1: Instalación y encendido</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/installation-flow.png" alt="Flujo 1: Instalación y encendido" width="100%">
</div>

**Flujo 2: Monitoreo normal del entorno**

Representa el funcionamiento habitual: los sensores miden, el ESP32 filtra y envía la lectura al Edge, la nube la evalúa
con el perfil vigente y la aplicación muestra el estado. Si el estado no es normal, se abre o escala una alerta.

<p class="apa-label">Figura 317</p>
<p class="apa-title">Flujo 2: Monitoreo normal</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/normal-monitoring-flow.png" alt="Flujo 2: Monitoreo normal" width="100%">
</div>

**Flujo 3: Acción automática por desviación en el contenedor**

Muestra cómo el Monitor de Contenedor reacciona cuando una métrica sale del rango normal según las reglas del perfil
(por defecto, la temperatura): activa la ventilación, suma el enfriamiento y el buzzer si la métrica es crítica, informa
la acción al Edge con su causa y su resultado, y la nube abre la alerta para que el personal la atienda.

<p class="apa-label">Figura 318</p>
<p class="apa-title">Flujo 3: Acción automática</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/automatic-action-flow.png" alt="Flujo 3: Acción automática" width="100%">
</div>

**Flujo 4: Control de acceso por RFID**

Describe la apertura controlada del contenedor: el lector RFID lee la etiqueta, el ESP32 la valida contra las etiquetas
autorizadas del nodo y, según el resultado, abre el servo por 10 segundos con señal verde o mantiene el contenedor
cerrado con señal roja y buzzer. La lectura de la etiqueta se envía al Edge, que la registra en la nube.

<p class="apa-label">Figura 319</p>
<p class="apa-title">Flujo 4: Acceso por RFID</p>

<div align="center">
  <img src="../../assets/img/main-content/chapter-v/iot-designs/rfid-access-flow.png" alt="Flujo 4: Acceso por RFID" width="100%">
</div>