# Práctica 1.7 — Estudio y Planificación del Proyecto: MeteoGrid

**Arquitectura Híbrida (Streaming y Batch) para la Monitorización Ambiental y la Red Eléctrica Española**

### 1.1. Descripción de la temática y objetivo del proyecto

El proyecto **MeteoGrid** se centra en el análisis híbrido (tiempo real e histórico) de variables meteorológicas y su impacto en la red eléctrica española. Por un lado, monitoriza de forma continua eventos de sensores meteorológicos IoT desplegados en España junto con la frecuencia síncrona de la red eléctrica (50 Hz) para detectar variaciones bruscas de temperatura, humedad, presión atmosférica o desequilibrios instantáneos de frecuencia. Por otro, cruza series meteorológicas oficiales con los indicadores operativos del sistema eléctrico nacional (demanda eléctrica real, estructura de generación por tecnologías renovables y no renovables, y precios del mercado) para analizar la correlación entre condiciones atmosféricas y comportamiento energético.

### 2.1. Fuentes para Ingesta en Tiempo Real (Streaming)

| Fuente | Organismo / Respaldo | Dominio | Frecuencia y latencia | Acceso y formato | Límites y coste |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenSenseMap API** (`api.opensensemap.org`) | Institute for Geoinformatics (Univ. de Münster) | Meteorología / IoT ambiental | Continua (cada 10–60 s) según estación | API REST pública en JSON filtrable por coordenadas de España (sin clave) | Gratuita y abierta; uso moderado sin límite estricto documentado. |
| **Sensor.Community** (`data.sensor.community`) | Red europea de ciencia ciudadana (OK Lab Stuttgart) | Meteorología y calidad del aire IoT | Cada ~2,5 minutos (lecturas continuas de sensores BME280/DHT22) | API REST pública en JSON filtrable por país (`ES`) o área geográfica | Gratuita y sin autenticación. |
| **Telemetría de Frecuencia de Red (50 Hz)** (`netzfrequenz.info` / APIs de red síncrona) | Red Síncrona Continental Europea (integrada con España / ENTSO-E) | Sistema eléctrico (estabilidad de red) | Cada 1 segundo (1 Hz); latencia de segundos | Consulta HTTP (JSON/texto) mediante polling continuo de 1 s | Gratuita para consulta académica. Ideal para detectar desequilibrios instantáneos entre generación y demanda. |
| **Meteoclimatic Feeds** (`meteoclimatic.net`) | Red de estaciones automáticas auditadas de España | Meteorología | Cada 1–5 minutos según estación | Feeds públicos en XML/RSS por comunidad autónoma o estación | Gratuita y sin registro; requiere parsear XML en Python. |

### 2.2. Fuentes para Ingesta por Lotes (Batch)

#### A. Sistema Eléctrico y Mercado Energético

| Fuente | Organismo | Datos principales | Frecuencia | Acceso y formato | Límites y coste |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **API REData** (`apidatos.ree.es`) | Red Eléctrica de España (Redeia) | Demanda real/prevista, mix de generación (eólica, solar, nuclear, gas), intercambios y PVPC | Bloques de 5–10 min, horaria, diaria y mensual | API REST pública en JSON (sin clave; cabecera `Accept: application/json`) | Gratuita y abierta. |
| **OMIE — Mercado Ibérico** (`omie.es`) | Operador del Mercado Ibérico de Energía | Precio marginal mayorista (€/MWh), energía casada por hora y tecnologías | Diaria (curvas con 24 registros horarios) | Descarga directa HTTP de ficheros CSV/TXT estructurados sin clave | Gratuita y abierta; muy estable para ingestas batch diarias. |
| **API ESIOS** (`api.esios.ree.es`) | Red Eléctrica de España (Redeia) | Más de 1.700 indicadores técnicos: previsión eólica/solar, desvíos, reservas y emisiones de CO2 | Horaria, diaria y cada 15 min según indicador | API REST en JSON con cabecera `x-api-key` | Gratuita solicitando un token personal por correo electrónico. |
| **ENTSO-E Transparency** (`transparency.entsoe.eu`) | Red Europea de Gestores de Redes Eléctricas | Carga eléctrica, generación por fuente y flujos internacionales (España–Francia/Portugal) | Horaria y cuartohoraria (15 min) | API REST en XML mediante `securityToken` | Gratuita tras registro en la plataforma (requiere parsear XML). |

#### B. Meteorología Oficial y Modelos Atmosféricos

| Fuente | Organismo | Datos principales | Frecuencia | Acceso y formato | Límites y coste |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AEMET OpenData** (`opendata.aemet.es`) | Agencia Estatal de Meteorología (MITECO) | Observación convencional (~800 estaciones) y valores climatológicos históricos | Horaria y diaria/mensual | API REST en JSON (dos pasos) con `api_key` | Gratuita; cuota aproximada de 40–50 peticiones/minuto. |
| **Open-Meteo API** (`api.open-meteo.com`) | Proyecto meteorológico abierto (modelos ECMWF, DWD, NOAA) | Irradiancia solar (W/m²) y viento a 80 m / 100 m de altura (altura de aerogeneradores), además de históricos desde 1940 | Horaria y diaria | API REST pública en JSON por latitud/longitud (sin clave) | Gratuita para uso académico/no comercial (hasta ~10.000 llamadas/día). |
| **Redes Autonómicas** (MeteoGalicia, Meteocat, Euskalmet) | Xunta de Galicia, Generalitat de Catalunya, Gobierno Vasco | Alta densidad de estaciones en zonas clave de producción eólica o consumo industrial | Diezminutal, horaria y diaria | APIs REST abiertas (JSON / CSV) | Gratuitas; algunas requieren clave de desarrollador gratuita. |
