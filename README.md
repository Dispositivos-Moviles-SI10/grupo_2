<div align="center">

# VerifAI Scraper

### Auditoría y análisis exploratorio de perfiles públicos de TikTok

**Extracción híbrida en tiempo real, métricas de contenido, psicometría OCEAN e inteligencia artificial ejecutiva en un solo flujo.**

![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-38bdf8)
![Web](https://img.shields.io/badge/Web-React%2019-61DAFB?logo=react&logoColor=white)
![Movil](https://img.shields.io/badge/Movil-React%20Native%20%2B%20Expo-000020?logo=expo&logoColor=white)
![Backend](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![IA](https://img.shields.io/badge/IA-Google%20Gemini-4285F4?logo=google&logoColor=white)
![Arquitectura](https://img.shields.io/badge/Arquitectura-DDD%20%2B%20Atomic%20Design-a855f7)

Proyecto académico · Universidad Central del Ecuador (UCE) · FICA

[Demo web](https://vocal-naiad-d26a24.netlify.app/) · [Prototipo en Figma](https://www.figma.com/design/Dsw33LMM9VgIUnBDyn5KnZ/Untitled?node-id=0-1&t=4OPVBBl5ebxaW8dP-1)

</div>

---

> **Alcance del análisis:** Los puntajes Big Five (OCEAN) son estimaciones semánticas generadas a partir de texto público mediante modelos de *embeddings*. Constituyen una herramienta de análisis exploratorio y **no** representan una evaluación psicológica clínica ni un diagnóstico profesional.

## Contenido

1. [Presentación](#1-presentación)
2. [Equipo de Desarrollo](#2-equipo-de-desarrollo)
3. [UX Research y Planteamiento del Problema](#3-ux-research-y-planteamiento-del-problema)
4. [Propuesta de Valor y Lógica de Negocio](#4-propuesta-de-valor-y-lógica-de-negocio)
5. [Sistema de Diseño, Psicología del Color y Atomic Design](#5-sistema-de-diseño-psicología-del-color-y-atomic-design)
6. [Metodología: Domain-Driven Design (DDD)](#6-metodología-domain-driven-design-ddd)
7. [Arquitectura del Sistema y Diagramas](#7-arquitectura-del-sistema-y-diagramas)
8. [Estructura del Repositorio](#8-estructura-del-repositorio)
9. [Inicio Rápido](#9-inicio-rápido)
10. [Comandos Disponibles](#10-comandos-disponibles)
11. [Funcionamiento de Cada Módulo](#11-funcionamiento-de-cada-módulo)
12. [Contrato de Datos](#12-contrato-de-datos)
13. [Web, Móvil y API](#13-web-móvil-y-api)
14. [Inteligencia Artificial](#14-inteligencia-artificial)
15. [Limitaciones y Uso Responsable](#15-limitaciones-y-uso-responsable)

---

## 1. Presentación

**VerifAI Scraper** es una plataforma full-stack híbrida (Web y Móvil) diseñada para auditar perfiles públicos de TikTok. Combina un motor de extracción en Python con interfaces reactivas en React 19 y React Native (Expo) para capturar perfil, videos y comentarios en tiempo real, calcular indicadores de actividad y generar perfiles psicométricos junto con reportes estratégicos asistidos por Google Gemini.

Una auditoría organiza el análisis alrededor de cuatro preguntas fundamentales:

| Pregunta de negocio | Resultado entregado por el sistema |
| :--- | :--- |
| ¿Qué actividad publica el perfil? | Resumen de cuenta, biografía, alcance y listado de videos recopilados |
| ¿Qué interacción y temas aparecen? | Engagement estimado, vistas promedio, hashtags frecuentes y cadencia temporal (`create_time`) |
| ¿Qué patrones semánticos muestra el discurso? | Puntajes Big Five (OCEAN), arquetipo de creador, tono de audiencia y afinidad de nichos |
| ¿Qué acciones estratégicas se recomiendan? | Diagnóstico del perfil, estrategia de monetización y consejo de crecimiento con Google Gemini |

### Recorrido del usuario (User Journey)

```mermaid
flowchart LR
    A["1. Configurar IP, perfil y modo"] --> B["2. Iniciar extracción vía WS"]
    B --> C["3. Monitorear logs en vivo"]
    C --> D["4. Auditar videos, comentarios y hashtags"]
    D --> E["5. Evaluar dimensiones OCEAN y nichos"]
    E --> F["6. Generar dictamen con Gemini y exportar"]
```

---

## 2. Equipo de Desarrollo

Desarrollado en la **Universidad Central del Ecuador (UCE)** — **Facultad de Ingeniería y Ciencias Aplicadas (FICA)**, carrera de Sistemas de Información (Grupo 2 — Dispositivos Móviles).

* **Xavier Monteros** (`@XeroSWM`) — Desarrollo Full-Stack (Web, Mobile, Backend y Arquitectura)
* **Dereck Amacoria** — Desarrollo y Documentación
* **Cristian Araujo** — Desarrollo y Pruebas
* **Ariel Guerrón** — Desarrollo y Análisis

---

## 3. UX Research y Planteamiento del Problema

### Contexto y Puntos de Dolor (Pain Points)

Al evaluar creadores de contenido o cuentas comerciales en TikTok, los analistas y equipos de marketing enfrentan fricciones críticas:

1. **Información fragmentada:** Revisar biografías, métricas de publicaciones, frecuencia real de subida y comentarios exige navegar manualmente por decenas de pantallas.
2. **Métricas vanidosas aisladas:** El número de seguidores no refleja la cadencia actual de publicación, la densidad temática ni la calidad de la conversación en los comentarios.
3. **Bloqueos anti-bot y alto consumo de recursos:** Los scrapers tradicionales fallan ante cargas dinámicas del DOM o consumen excesiva memoria al descargar recursos multimedia innecesarios.
4. **Brecha entre datos crudos y decisión comercial:** Contar con tablas de vistas o likes no responde qué tipo de personalidad proyecta el creador ni con qué sectores comerciales tiene mayor afinidad semántica.

### Necesidades Resueltas

| Necesidad detectada | Solución implementada en VerifAI |
| :--- | :--- |
| Consolidación inmediata | Unifica perfil, videos, comentarios y hashtags en una sola sesión de extracción |
| Eficiencia y control de recursos | Modos de extracción (`hibrido`, `red`, `dom`, `rapido`) y bloqueo opcional de multimedia |
| Transparencia operativa | Terminal en tiempo real (`PlaywrightTerminal`) alimentada por WebSockets |
| Interpretación accionable | Perfilamiento OCEAN + reporte ejecutivo estructurado con Google Gemini |
| Portabilidad | Exportación multi-alcance (`all`, `videos`, `comments`) en CSV, JSON y Excel (`.xlsx`) |

---

## 4. Propuesta de Valor y Lógica de Negocio

VerifAI transforma la revisión manual de cuentas públicas en un flujo estructurado de auditoría exploratoria mediante reglas de dominio desacopladas de la interfaz:

* **Ingesta y Extracción Híbrida (`/ws/scrape`):** Soporta 4 estrategias configurables (`hibrido`, `red`, `dom`, `rapido`), límites granulares (`max_videos`, `max_comment_videos`) y bloqueo de recursos multimedia (`bloquear_multimedia: true`) para reducir RAM y acelerar la captura.
* **Motor de Métricas y Cadencia (`domain/metrics.js`):** Extrae hashtags con soporte Unicode (`#[\w\u00f1\u00d1_]+`) desde biografía, descripciones y comentarios, y calcula el ritmo de publicación a partir de las diferencias en días entre marcas de tiempo (`create_time`) consecutivas (*Muy Alta*, *Frecuente*, *Semanal*, *Esporádica*).
* **Perfilamiento Psicométrico OCEAN (`domain/psychometrics.js` & Backend Embeddings):** Evalúa los 5 rasgos fundamentales (*Apertura*, *Responsabilidad*, *Extraversión*, *Amabilidad*, *Estabilidad Emocional*), asigna un arquetipo de creador, calcula similitud porcentual con nichos comerciales y clasifica el tono de la comunidad.
* **Auditoría Ejecutiva con Gemini (`domain/advisoryClient.js`):** Envía el contexto consolidado al endpoint `POST /api/ai/gemini-report` (con soporte para clave en `.env` o inyectada desde el cliente mediante `X-Gemini-Api-Key`) para generar diagnóstico, estrategia de monetización y plan de crecimiento.
* **Experiencia Web + Móvil LAN:** Interfaz web completa y cliente móvil Expo que opera en red local (LAN) o `127.0.0.1` automáticamente según la plataforma.

---

## 5. Sistema de Diseño, Psicología del Color y Atomic Design

### 5.1 Psicología del Color (Dark UI Analítico)

La interfaz está construida sobre un tema oscuro de alto contraste (`#070b14`) inspirado en entornos de observabilidad y terminales de datos. Esto reduce la fatiga ocular durante auditorías prolongadas y asigna una identidad cromática inequívoca a cada dimensión analítica:

| Token | Código Hex | Aplicación en la Interfaz | Justificación Psicológica y Funcional |
| :--- | :--- | :--- | :--- |
| **Fondo Base (`bg`)** | `#070b14` | Lienzo principal de pantalla | Profundidad visual, concentración sostenida y eliminación de deslumbramiento. |
| **Superficie (`card`)** | `#0e1422` | Tarjetas de métricas y paneles | Jerarquía limpia mediante contraste sutil y bordes `#1e293b`. |
| **Input / Terminal (`input`)** | `#020617` | Campos de texto, consola y cajas de reporte | Diferenciación clara de zonas interactivas y lectura tipo terminal. |
| **Primario (`primary`)** | `#f43f5e` | Botón de scraping, pestaña activa y likes | Energía, foco de acción inmediata y vínculo visual con la identidad de TikTok. |
| **Cian (`cyan`)** | `#22d3ee` | Handles `@usuario`, vistas, Gemini AI y rasgo *Apertura* | Precisión tecnológica, innovación, claridad analítica y confianza en datos procesados. |
| **Esmeralda (`emerald`)** | `#34d399` | Estado *Bypass Anti-Bot*, exportación Excel (`.xlsx`) y *Responsabilidad* | Validación operativa positiva, seguridad, estabilidad y crecimiento. |
| **Púrpura (`purple`)** | `#a855f7` | Arquetipo psicométrico OCEAN y rasgo *Amabilidad* | Pensamiento estratégico, empatía y profundidad interpretativa. |
| **Ámbar (`amber`)** | `#fbbf24` | Hallazgos del algoritmo, recomendaciones y *Estabilidad Emocional* | Atención focalizada y alerta constructiva sin sensación de error crítico. |

### 5.2 Arquitectura Frontend: Atomic Design + Capa Domain

Tanto la versión Web como la aplicación Móvil desacoplan completamente la lógica de negocio (capa `domain/`) de los componentes visuales estructurados bajo **Atomic Design**:

```mermaid
flowchart TB
    subgraph Domain["Capa Domain - Lógica Pura JS"]
        D1["metrics.js: Hashtags, Cadencia y CSV/JSON"]
        D2["psychometrics.js: Evaluación OCEAN y Arquetipos"]
        D3["advisoryClient.js: Cliente HTTP Gemini"]
    end

    subgraph Atomic["Capa UI - Atomic Design"]
        T["theme.js: Tokens de Color y Estilos"]
        A["Atoms: Badges, Inputs, Pills, Botones"]
        M["Molecules: StatCell, OceanBar"]
        O["Organisms: TopNav, PlaywrightTerminal"]
        P["Pages: ExtractorPage, MetricsPage, LanAccessPage"]
    end

    T --> A
    T --> M
    T --> O
    T --> P
    A --> M
    M --> O
    O --> P
    D1 --> P
    D2 --> P
    D3 --> P
```

---

## 6. Metodología: Domain-Driven Design (DDD)

El sistema modela el problema de la auditoría de perfiles públicos separando las responsabilidades en contextos delimitados (*Bounded Contexts*):

### 6.1 Subdominios y Contextos Delimitados

| Contexto / Capa | Tipo | Responsabilidad Principal | Ubicación en el Código |
| :--- | :--- | :--- | :--- |
| **ScrapingContext** | Soporte técnico | Controlar la navegación en TikTok, aplicar modos de captura y normalizar perfil, videos y comentarios | `backend/contexts/scraping/` |
| **PsychometricsContext** | Soporte especializado | Vectorizar texto mediante embeddings, calcular puntajes OCEAN, arquetipo y similitud de nichos | `backend/contexts/psychometrics/` |
| **AdvisoryContext** | Soporte estratégico | Orquestar prompts estructurados hacia Google Gemini y validar el dictamen ejecutivo | `backend/contexts/advisory/` |
| **Analítica y Exportación** | Dominio cliente/servidor | Calcular cadencia de publicación, frecuencias de hashtags y serializar salidas en CSV, JSON y XLSX | `mobile/src/domain/` · `frontend/src/` · `backend/main.py` |

### 6.2 Lenguaje Ubicuo

| Término en Código | Significado en el Dominio |
| :--- | :--- |
| `TargetProfile` / `profile` | Cuenta pública auditada (`name`, `username`, `bio`, `followers`, `likes`, `engagement`, `avgViews`) |
| `modo` | Estrategia de captura del scraper (`hibrido`, `red`, `dom`, `rapido`) |
| `bloquear_multimedia` | Bandera booleana para interceptar y abortar carga de imágenes/videos durante el scraping |
| `ocean_scores` | Distribución porcentual de los 5 rasgos Big Five (*Apertura*, *Responsabilidad*, *Extraversión*, *Amabilidad*, *Estabilidad Emocional*) |
| `arquetipo` | Perfil arquetípico derivado del rasgo dominante (ej. *El Visionario Creativo*) |
| `marcas_recomendadas` | Lista de nichos comerciales ordenados por porcentaje de similitud semántica |
| `exportScope` | Alcance de descarga de datos (`all`, `videos`, `comments`) |

### 6.3 Mapa de Contextos

```mermaid
flowchart LR
    TT["TikTok Público"] --> SC["ScrapingContext"]
    SC -->|"Perfil, Videos, Comentarios"| PC["PsychometricsContext"]
    SC -->|"Timestamps y Texto"| AN["Analítica de Métricas"]
    PC -->|"Puntajes OCEAN y Arquetipo"| AC["AdvisoryContext"]
    AN -->|"Frecuencia y Engagement"| AC
    SC -->|"JSON / WebSocket"| UI["Web y Mobile UI"]
    PC -->|"JSON / WebSocket"| UI
    AN -->|"JSON / WebSocket"| UI
    AC -->|"JSON / WebSocket"| UI
```

---

## 7. Arquitectura del Sistema y Diagramas

### 7.1 Arquitectura General Híbrida (Web + Móvil LAN + Backend Asíncrono)

```mermaid
flowchart TB
    subgraph Clientes["Clientes Frontend - Atomic Design + Domain"]
        WEB["Web App: React 19 + Vite"]
        MOB["Mobile App: React Native + Expo"]
    end

    subgraph Backend["Servidor Python - FastAPI :8000"]
        WS["WebSocket Endpoint /ws/scrape"]
        REST["REST API /api/scrape y /api/ai/gemini-report"]
        SEM["Semáforo de Concurrencia"]
        SCR["TikTokScraperService - Playwright"]
        EMB["BigFiveEmbeddingService - all-MiniLM-L6-v2"]
        GEM["GeminiAuditService - Google GenAI"]
    end

    EXT1["TikTok Web y API"]
    EXT2["Google Gemini API"]

    WEB <-->|"WS Tiempo Real"| WS
    MOB <-->|"WS Tiempo Real LAN"| WS
    WEB -->|"HTTP REST"| REST
    MOB -->|"HTTP REST"| REST

    WS --> SEM
    REST --> SEM
    SEM --> SCR
    SCR <-->|"Extracción Híbrida"| EXT1
    SCR --> EMB
    EMB --> WS
    REST --> GEM
    GEM <-->|"Prompt JSON"| EXT2
```

### 7.2 Diagrama de Secuencia: Extracción en Vivo, Análisis y Auditoría IA

```mermaid
sequenceDiagram
    actor U as Usuario
    participant UI as ExtractorPage y MetricsPage
    participant DOM as Capa Domain
    participant API as FastAPI :8000
    participant TT as TikTok
    participant GM as Google Gemini

    U->>UI: Configura username, modo y límites
    UI->>API: Conecta WebSocket ws://backendIp:8000/ws/scrape
    UI->>API: Envía JSON con parámetros de extracción
    API->>TT: Inicia sesión Playwright
    loop Streaming en Tiempo Real
        API-->>UI: Mensaje type log
        UI-->>U: Actualiza PlaywrightTerminal
    end
    TT-->>API: Datos de perfil, videos y comentarios
    API->>API: Calcula embeddings Big Five OCEAN y nichos
    API-->>UI: Mensaje type result con datos completos
    UI->>DOM: extractHashtags y calculatePublicationFrequency
    DOM-->>UI: Hashtags ordenados y cadencia temporal
    UI-->>U: Navega a Resultados e IA

    U->>UI: Pulsa Generar Auditoría con Gemini
    UI->>API: POST /api/ai/gemini-report
    API->>GM: Envía contexto consolidado del creador
    GM-->>API: Diagnóstico, monetización y recomendación
    API-->>UI: JSON estructurado
    UI-->>U: Renderiza tarjetas de dictamen ejecutivo
```

### 7.3 Diagrama de Estados del Flujo de Extracción

```mermaid
stateDiagram-v2
    [*] --> Idle: Cliente listo
    Idle --> Connecting: startScrape()
    Connecting --> Scraping: WebSocket onopen
    Connecting --> Error: Fallo de red / IP inaccesible
    Scraping --> Scraping: Recibe msg.type == "log"
    Scraping --> Completed: Recibe msg.type == "result"
    Scraping --> Error: Recibe msg.type == "error"
    Completed --> AuditingAI: Solicita reporte Gemini
    AuditingAI --> Completed: Reporte recibido / Error controlado
    Error --> Idle: Reintentar configuración
```

---

## 8. Estructura del Repositorio

```text
grupo_2/
├── README.md
├── backend/
│   ├── main.py                              # Punto de entrada FastAPI, REST y WebSocket /ws/scrape
│   ├── requirements.txt                     # Dependencias Python (FastAPI, Playwright, Sentence-Transformers, GenAI)
│   ├── contexts/
│   │   ├── scraping/
│   │   │   ├── domain/entities.py           # Entidades TargetProfile y ExtractionLimits
│   │   │   └── infrastructure/
│   │   │       ├── login.py                 # Gestión de sesión y cookies locales
│   │   │       ├── scraper.py               # Motor de extracción híbrida (Red + DOM)
│   │   │       └── tiktok_service.py        # Orquestación del servicio de scraping
│   │   ├── psychometrics/
│   │   │   ├── domain/models.py             # Modelo OceanProfile
│   │   │   └── infrastructure/
│   │   │       └── psychometric_service.py  # Embeddings all-MiniLM-L6-v2 y cálculo OCEAN
│   │   └── advisory/
│   │       ├── domain/report.py             # Modelo ExecutiveAuditReport
│   │       └── infrastructure/
│   │           └── gemini_service.py        # Integración con Google Gemini
│   └── shared/utils/network.py              # Utilidades de detección de IP LAN
├── frontend/                                # Aplicación Web (React 19 + Vite)
│   ├── package.json
│   └── src/
│       ├── App.jsx
│       ├── services/api.js
│       ├── pages/
│       │   ├── ExtractorPage.jsx
│       │   ├── LanAccessPage.jsx
│       │   └── MetricsPage.jsx
│       └── components/
└── mobile/                                  # Aplicación Móvil (React Native + Expo)
    ├── App.js                               # Estado global, cliente WebSocket y navegación por pestañas
    ├── app.json
    ├── package.json
    └── src/
        ├── domain/                          # Lógica de negocio desacoplada
        │   ├── advisoryClient.js            # Cliente HTTP para /api/ai/gemini-report
        │   ├── metrics.js                   # Hashtags, frecuencia temporal y constructores CSV/JSON
        │   └── psychometrics.js             # Evaluación OCEAN, colores y fallback heurístico
        └── ui/                              # Jerarquía Atomic Design
            ├── theme.js                     # Paleta Dark UI y estilos base
            ├── atoms/                       # Componentes atómicos
            ├── molecules/                   # StatCell, OceanBar
            ├── organisms/                   # TopNav, PlaywrightTerminal
            └── pages/
                ├── ExtractorPage.js         # Configuración de IP, scraping, límites y exportación
                └── MetricsPage.js           # Vistas de videos, comentarios, hashtags y Big Five & Gemini
```

---

## 9. Inicio Rápido

### 9.1 Requisitos Previos

* **Python 3.11** o superior.
* **Node.js 18+** y `npm`.
* **Microsoft Edge / Chromium** instalado para la ejecución de Playwright.
* **Clave de Google Gemini** (opcional en `.env` o ingresada directamente desde la interfaz).

### 9.2 Configurar e Iniciar el Backend

```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

* La documentación interactiva Swagger UI estará disponible en `http://127.0.0.1:8000/docs`.
* El parámetro `--host 0.0.0.0` es indispensable para permitir conexiones desde dispositivos móviles en la misma red Wi-Fi (LAN).
* Crea un archivo `backend/.env` si deseas dejar configurada la clave por defecto:

```env
GEMINI_API_KEY=tu_api_key_aqui
```

### 9.3 Iniciar la Aplicación Web

```powershell
cd frontend
npm install
npm run dev
```

### 9.4 Iniciar la Aplicación Móvil (Expo)

```powershell
cd mobile
npm install
npx expo start
```

* **Ejecución en navegador Web (`w`):** `App.js` detecta `Platform.OS === "web"` y configura automáticamente `backendIp` en `127.0.0.1`.
* **Ejecución en dispositivo físico (Expo Go):** Conecta el teléfono y la computadora a la misma red Wi-Fi e ingresa la dirección IPv4 local de la computadora (obtenida con `ipconfig` / `ifconfig`) en el campo **IP Backend** de la pantalla *Extractor en Vivo*.

---

## 10. Comandos Disponibles

| Módulo | Comando | Descripción |
| :--- | :--- | :--- |
| **Backend** | `uvicorn main:app --host 0.0.0.0 --port 8000 --reload` | Levanta la API REST y el servidor WebSocket en toda la red local |
| **Web** | `npm run dev` | Inicia el servidor de desarrollo Vite |
| **Web** | `npm run build` | Compila el paquete de producción |
| **Móvil** | `npx expo start` | Inicia Metro Bundler para Expo Go y Web |
| **Móvil** | `npm run android` / `npm run web` | Abre la app directamente en Android o navegador |

---

## 11. Funcionamiento de Cada Módulo

### 11.1 Motor de Extracción (`TikTokScraperService`)
* **Modos disponibles:** `hibrido` (intercepción de respuestas JSON internas + respaldo en DOM), `red`, `dom` y `rapido`.
* **Optimización de memoria:** Al activar `bloquear_multimedia: true`, Playwright aborta la descarga de imágenes, fuentes y flujos de video, reduciendo drásticamente el uso de RAM y acelerando el scroll.
* **Límites configurables:** `max_videos` (predeterminado: `19`) y `max_comment_videos` (predeterminado: `2`).

### 11.2 Analítica Cuantitativa y Exportación (`domain/metrics.js`)
* **Cadencia de publicación:** Analiza las marcas de tiempo (`create_time`) ordenadas cronológicamente para calcular el promedio de días entre publicaciones y clasificar el ritmo (*Muy Alta*, *Frecuente*, *Semanal*, *Esporádica*).
* **Extracción de hashtags:** Escanea biografía, descripciones y comentarios agrupando etiquetas por frecuencia.
* **Exportación multi-alcance:** Permite compartir o descargar los datos en **CSV** o **JSON** según el alcance elegido (`all`, `videos`, `comments`), además de descargar el libro **Excel (`.xlsx`)** generado por el backend mediante `/api/export/{scrape_id}.xlsx`.

### 11.3 Perfilamiento Semántico OCEAN (`BigFiveEmbeddingService`)
* Utiliza `sentence-transformers/all-MiniLM-L6-v2` para proyectar el corpus textual del creador y compararlo mediante similitud coseno contra anclajes semánticos de los 5 factores **OCEAN** (*Apertura*, *Responsabilidad*, *Extraversión*, *Amabilidad*, *Estabilidad Emocional*) y descripciones de nichos comerciales.
* Cuenta con respaldo heurístico en cliente (`evaluateOceanPsychometrics`) en caso de analizar cargas parciales offline.

### 11.4 Auditoría Ejecutiva con Gemini (`GeminiAuditService`)
* Recibe el resumen del perfil, la distribución OCEAN y la frecuencia de publicación para generar tres bloques accionables:
  1. `diagnostico_perfil`: Lectura estratégica del posicionamiento actual.
  2. `estrategia_monetizacion`: Vías de colaboración con marcas y productos alineados al arquetipo.
  3. `consejo_mejora`: Recomendaciones tácticas de contenido y retención.

---

## 12. Contrato de Datos

### Payload de Solicitud WebSocket (`/ws/scrape`)

```json
{
  "username": "_iamnot_leo_",
  "target": "all",
  "modo": "hibrido",
  "max_videos": 19,
  "max_comment_videos": 2,
  "bloquear_multimedia": true
}
```

### Estructura de Respuesta (`msg.type === "result"`)

```json
{
  "scrape_id": "a1b2c3d4",
  "profile": {
    "name": "Nombre del Creador",
    "username": "@_iamnot_leo_",
    "bio": "Biografía pública del perfil",
    "followers": "341K",
    "likes": "4.2M",
    "avgViews": "45.8K",
    "engagement": "6.12%"
  },
  "videos": [
    {
      "id": "7300000000000000001",
      "url": "[https://www.tiktok.com/@_iamnot_leo_/video/7300000000000000001](https://www.tiktok.com/@_iamnot_leo_/video/7300000000000000001)",
      "thumbnail": "https://...",
      "views": "52.1K",
      "likes": "3.4K",
      "shares": "120",
      "duration": "18s",
      "desc": "Descripción del video #tech #dev",
      "create_time": 1732000000
    }
  ],
  "comments": [
    {
      "id": "c1",
      "video_id": "7300000000000000001",
      "author": "usuario_ejemplo",
      "text": "Excelente explicación",
      "likes": "14",
      "date": "2026-11-20",
      "video_url": "[https://www.tiktok.com/@_iamnot_leo_/video/7300000000000000001](https://www.tiktok.com/@_iamnot_leo_/video/7300000000000000001)"
    }
  ],
  "psychometrics": {
    "ocean_scores": {
      "Apertura": 82,
      "Responsabilidad": 74,
      "Extraversión": 68,
      "Amabilidad": 71,
      "Estabilidad Emocional": 76
    },
    "dominant_trait": "Apertura",
    "arquetipo": "El Visionario Creativo (Innovación y Nuevas Ideas)",
    "marcas_recomendadas": [
      { "niche": "Tecnología y Software", "similarity": 78.5 },
      { "niche": "Educación y Ciencia", "similarity": 65.2 }
    ],
    "resumen_audiencia": {
      "comentarios_evaluados": 24,
      "tono_comunidad": "Colaborativo y Respetuoso"
    }
  }
}
```

---

## 13. Web, Móvil y API

### Endpoints del Backend (`FastAPI`)

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/info` | Retorna IP local del servidor y estado del servicio |
| `POST` | `/api/scrape` | Ejecuta una extracción síncrona/HTTP y devuelve datos + psicometría |
| `POST` | `/api/analyze/big-five` | Recalcula puntajes OCEAN a partir de un payload de perfil/videos |
| `POST` | `/api/ai/gemini-report` | Genera el dictamen ejecutivo con Gemini (acepta header `X-Gemini-Api-Key`) |
| `GET` | `/api/export/{scrape_id}.xlsx` | Descarga el reporte consolidado en formato Microsoft Excel |
| `WebSocket` | `/ws/scrape` | Canal bidireccional para streaming de logs en vivo y entrega de resultados |

### Vistas de la Aplicación Móvil (`mobile/`)

1. **Extractor en Vivo (`ExtractorPage.js`):** Configuración de IP del backend, usuario objetivo, accesos rápidos a perfiles de prueba, selector de alcance de exportación (`Completo`, `Videos & Feed`, `Comentarios`), panel desplegable de límites y consola en tiempo real (`PlaywrightTerminal`).
2. **Resultados & IA (`MetricsPage.js`):** Banner de métricas clave con `StatCell` y cuatro sub-pestañas especializadas:
   * `Videos`: Listado con miniaturas, duración, vistas, likes, compartidos y enlace directo.
   * `Comentarios`: Filtro por texto/autor y enlace al video de origen.
   * `Hashtags`: Nube de etiquetas detectadas, engagement promedio y cadencia de publicación.
   * `Big Five & Gemini`: Arquetipo OCEAN, campo para API Key de Gemini, generación de reporte ejecutivo, barras psicométricas (`OceanBar`) y afinidad de marcas.

---

## 14. Inteligencia Artificial

| Componente | Tecnología | Función en el Pipeline |
| :--- | :--- | :--- |
| **NLP & Embeddings** | `SentenceTransformers` (`all-MiniLM-L6-v2`) | Codifica biografía y descripciones para calcular similitud semántica con los 5 rasgos OCEAN y nichos comerciales |
| **IA Generativa** | `Google Gemini` (`google-genai`) | Sintetiza métricas cuantitativas y perfil psicométrico en recomendaciones estratégicas accionables |

---

## 15. Limitaciones y Uso Responsable

* **Naturaleza pública y muestral:** La herramienta consulta únicamente información públicamente accesible dentro de los límites configurados (`max_videos`, `max_comment_videos`), por lo que los indicadores reflejan una muestra reciente y no el histórico total de una cuenta.
* **Carácter exploratorio del modelo OCEAN:** Los puntajes de personalidad son aproximaciones basadas en procesamiento de lenguaje natural sobre texto público; deben emplearse como apoyo exploratorio junto con criterio humano.
* **Seguridad de credenciales y sesiones:** Nunca subas archivos `.env`, claves de API (`GEMINI_API_KEY`), ni carpetas de sesión del navegador (`tiktok_edge_profile/`, `auth.json`) al repositorio remoto.
* **Uso en red local:** El servidor backend está orientado a entornos de desarrollo y redes locales de confianza; si se despliega en red pública, debe protegerse mediante autenticación y cifrado HTTPS/WSS.

---

<div align="center">

**VerifAI Scraper · Universidad Central del Ecuador (FICA) · Grupo 2**

</div>
