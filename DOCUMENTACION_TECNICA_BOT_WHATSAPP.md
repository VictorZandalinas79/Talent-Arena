# 📚 Documentación Técnica - Bot de WhatsApp para Análisis Táctico de Fútbol

## 📋 Tabla de Contenidos

1. [Resumen Ejecutivo](#resumen-ejecutivo)
2. [Arquitectura General del Sistema](#arquitectura-general-del-sistema)
3. [Flujo de Procesamiento de Análisis Táctico](#flujo-de-procesamiento-de-análisis-táctico)
4. [Generación de Clips de Video](#generación-de-clips-de-video)
5. [Flujo de Conversación del Bot](#flujo-de-conversación-del-bot)
6. [Componentes Técnicos Detallados](#componentes-técnicos-detallados)
7. [Integración de Conocimiento Táctico](#integración-de-conocimiento-táctico)
8. [Gestión de Videos y Multimedia](#gestión-de-videos-y-multimedia)
9. [Flujo de Datos Completo](#flujo-de-datos-completo)
10. [Configuración y Dependencias](#configuración-y-dependencias)

---

## 1. Resumen Ejecutivo

### 🎯 Propósito del Sistema

Bot de WhatsApp inteligente diseñado para analistas y scouts de fútbol profesional que proporciona:
- **Análisis táctico cuantitativo** basado en datos de tracking FIFA (EPTS format)
- **Clips de video** de eventos específicos del partido
- **Respuestas multimodales** combinando texto, análisis numérico, gráficos y video
- **Soporte de audio** mediante transcripción automática

### 🏗️ Stack Tecnológico Principal

- **Backend**: Python 3.11, FastAPI
- **IA/LLM**: LangChain, LangGraph, OpenAI GPT-4o
- **Base de Datos**: SQLite (SQLAlchemy)
- **Procesamiento de Video**: MoviePy
- **Almacenamiento**: Google Cloud Storage (GCS)
- **Integración**: WhatsApp Cloud API
- **Análisis de Datos**: Pandas, NumPy

---

## 2. Arquitectura General del Sistema

### 📊 Diagrama de Arquitectura de Alto Nivel

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         USUARIOS DE WHATSAPP                            │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │ (mensajes de texto/audio)
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       WHATSAPP CLOUD API                                │
│                         (Webhook POST)                                  │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         FASTAPI APPLICATION                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  app.py (Factory Pattern)                                       │   │
│  │  • Endpoints: /webhook (GET/POST)                               │   │
│  │  • Validación de usuarios                                       │   │
│  │  • Inicialización de servicios                                  │   │
│  └────────────────────────┬────────────────────────────────────────┘   │
└────────────────────────────┼────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      MESSAGE HANDLER (Orquestador)                      │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  services/message_handler.py                                     │  │
│  │  • Clasificación de mensajes (texto/audio/predefinidos)         │  │
│  │  • Gestión de historial de conversaciones                       │  │
│  │  • Coordinación de respuestas multimodales                      │  │
│  └────┬──────────────────┬──────────────────┬───────────────────────┘  │
└────────┼──────────────────┼──────────────────┼──────────────────────────┘
         │                  │                  │
         ▼                  ▼                  ▼
┌──────────────┐  ┌──────────────────┐  ┌─────────────────────────┐
│ Audio        │  │ LangGraph Agent  │  │ Mensajes                │
│ Transcriber  │  │ (flow_agent.py)  │  │ Predefinidos            │
└──────────────┘  └────────┬─────────┘  └─────────────────────────┘
                           │
                           ▼
                  ┌────────────────────┐
                  │  HERRAMIENTAS (2)  │
                  └───┬────────────┬───┘
                      │            │
        ┌─────────────┘            └──────────────┐
        ▼                                         ▼
┌─────────────────────────┐            ┌──────────────────────────┐
│ buscar_eventos_partido  │            │ consultar_analisis       │
│ (VIDEOS)                │            │ _tactico (ANÁLISIS)      │
│                         │            │                          │
│ EventSearchService      │            │ TacticalAnalysisService  │
│ • Búsqueda semántica    │            │ • RAG multi-fuente       │
│ • Filtros: equipo/tiempo│            │ • 17 métricas            │
│ • Mapeo de términos     │            │ • 44 Q&A                 │
│ • Retorna URLs GCS      │            │ • Gráficos momentum      │
└─────────────────────────┘            └──────────────────────────┘
         │                                         │
         ▼                                         ▼
┌─────────────────────────┐            ┌──────────────────────────┐
│  CLIPS DE VIDEO (GCS)   │            │  DOCUMENTOS MARKDOWN     │
│  • 53 clips generados   │            │  • metricas_analisis_    │
│  • 360p optimizados     │            │    tacticas.md           │
│  • Indexados por:       │            │  • preguntas_respuestas_ │
│    - Tipo evento        │            │    analisis_tactico.md   │
│    - Equipo             │            │  • momentum.png          │
│    - Tiempo (1st/2nd)   │            │                          │
└─────────────────────────┘            └──────────────────────────┘
         │                                         │
         └─────────────────┬───────────────────────┘
                           ▼
                  ┌────────────────────┐
                  │  RESPUESTA AL      │
                  │  USUARIO           │
                  │  • Texto           │
                  │  • Video           │
                  │  • Imagen          │
                  │  • Combinadas      │
                  └────────────────────┘
```

---

## 3. Flujo de Procesamiento de Análisis Táctico

### 📈 Fase 1: Generación de Conocimiento (Offline)

Este proceso se ejecuta **fuera del bot**, como preparación de datos:

#### 3.1. Notebooks de Análisis

**Notebook 1: `tracking_data_f.ipynb`**

```
PROPÓSITO: Calcular 17 métricas tácticas cuantitativas

ENTRADA:
├── Datos de tracking FIFA (formato EPTS)
│   ├── Posiciones X,Y de todos los jugadores (25 Hz)
│   ├── Posición del balón
│   └── Timestamps del partido

PROCESAMIENTO:
├── 1. Altura Media Defensiva
│   └── Promedio de posición Y de defensores
│
├── 2. Intensidad de Pressing
│   └── Jugadores a <5m del portador del balón
│
├── 3. Compactación del Equipo
│   └── Desviación estándar de posiciones
│
├── 4. Momentos de High Pressing
│   └── 5+ jugadores presionando en campo rival
│
├── 5. Amplitud Ofensiva
│   └── Distancia máxima entre jugadores en ancho
│
├── 6. Espacio Controlado (Voronoi)
│   └── Área de influencia de cada equipo
│
├── 7. Posesiones del Balón
│   └── % tiempo con balón controlado
│
├── 8. Velocidad de Transiciones
│   └── Velocidad promedio al recuperar/perder
│
├── 9. Profundidad Ofensiva
│   └── Posición Y del jugador más adelantado
│
├── 10. Centroide del Equipo
│   └── Centro de masa del equipo
│
├── 11. Sincronización
│   └── Coordinación en movimientos
│
├── 12. Control de Zonas
│   └── Tiempo en cada tercio del campo
│
├── 13. Duelos por el Balón
│   └── % duelos ganados/perdidos
│
├── 14. Cambios de Orientación
│   └── Número, velocidad y distancia
│
├── 15. Repliegues Defensivos
│   └── Compactación y velocidad por altura de bloque
│
├── 16. Opciones de Pase
│   └── Calidad de decisiones (ranking de pases)
│
└── 17. Timeline de Eventos
    └── Eventos tácticos con timestamps

SALIDA:
└── metricas_analisis_tacticas.md (documento estructurado)
```

**Notebook 2: `analisis_tactico_completo.ipynb`**

```
PROPÓSITO: Responder 44 preguntas tácticas estructuradas

ENTRADA:
├── Datos de eventos tácticos detectados
│   ├── Tipo de evento (GOALS, SET PIECES, etc.)
│   ├── Equipo
│   ├── Timestamp
│   ├── Duración
│   └── Metadata adicional

PROCESAMIENTO (9 Categorías):
├── 1. DOMINIO GENERAL (8 preguntas)
│   └── Llegadas a último tercio, tiempo en área, etc.
│
├── 2. FASE DE CONSTRUCCIÓN (5 preguntas)
│   └── Build ups, presión recibida, efectividad
│
├── 3. PROGRESIÓN (4 preguntas)
│   └── Zonas de progresión, velocidad, origen
│
├── 4. DEFENSA (5 preguntas)
│   └── Altura de bloque, compactación, despejes
│
├── 5. TRANSICIONES (6 preguntas)
│   └── Ofensivas/defensivas, velocidad, efectividad
│
├── 6. BALONES PARADOS (5 preguntas)
│   └── Corners, free kicks, efectividad
│
├── 7. JUEGO EN ÁREA (3 preguntas)
│   └── Dirección de entrada, jugadores involucrados
│
├── 8. LÍNEA TEMPORAL (4 preguntas)
│   └── Evolución del partido, cambios tácticos
│
└── 9. PREGUNTAS CAUSALES (3 preguntas)
    └── Por qué, análisis de causas

SALIDA:
└── preguntas_respuestas_analisis_tactico.md
    ├── 44 preguntas respondidas
    ├── Datos cuantitativos
    ├── Análisis cualitativo
    └── Resumen ejecutivo (5 puntos clave)
```

**Gráfico Adicional: `momentum.png`**

```
PROPÓSITO: Visualización de calidad de decisiones de pase

GENERACIÓN:
├── Ranking de opciones de pase disponibles
├── Comparación de decisión tomada vs mejor opción
├── Timeline del partido
└── Momentos de mejor/peor toma de decisiones

VISUALIZACIÓN:
├── Eje X: Tiempo del partido (minutos)
├── Eje Y: Ranking de decisión (1=mejor, 5=peor)
├── Colores: Diferenciación por equipo
└── Tendencias: Promedio móvil de calidad
```

#### 3.2. Estructura de Documentos Generados

**metricas_analisis_tacticas.md**
```markdown
# 📊 Resultados de Métricas Tácticas
## AC Milan vs FC Barcelona - Partit Amistós Gira 2023-2024

---

## 1. **Altura Media Defensiva** - Posición del bloque defensivo
**AC Milan:** 25.9m (Bloque medio)  
**FC Barcelona:** 25.7m (Bloque medio)

**Análisis:** [Interpretación contextual]

---

## 2. **Intensidad de Pressing** - Jugadores presionando el balón
...

[17 secciones en total, cada una con]:
- Título descriptivo
- Datos numéricos por equipo
- Análisis e interpretación
- Conclusiones tácticas
```

**preguntas_respuestas_analisis_tactico.md**
```markdown
# Análisis Táctico Completo - AC Milan vs FC Barcelona (0-1)

---

## 📊 DOMINIO GENERAL (Preguntas 1-8)

### Pregunta 1: ¿Cuántas veces llegó cada equipo al último tercio?
AC Milan: 36 veces
FC Barcelona: 65 veces

### Pregunta 2: ¿Cuánto tiempo total pasó el balón en el último tercio?
...

[44 preguntas organizadas en 9 categorías]
[Cada pregunta incluye datos cuantitativos y análisis]
```

---

## 4. Generación de Clips de Video

### 🎬 Proceso de Creación de Clips

#### 4.1. Archivo de Eventos: `eventos_pattern_segundos.csv`

**Estructura del CSV:**
```csv
ID,start,end,code,duration,Team,Max Players in the box,Half,Type,Side,Direction of ball entry
1,0.0,23.04,PLAYERS IN THE BOX,23.04,AC Milan,2,1st Half,,,
2,108.44,143.44,PROGRESSION,35.0,FC Barcelona,,1st Half,,,
3,108.44,143.44,DEFENDING IN MIDDLE THIRD,35.0,AC Milan,,1st Half,,,
```

**Campos clave:**
- `start`, `end`: Timestamps en segundos desde inicio del partido
- `code`: Tipo de evento táctico (17 tipos detectados)
- `Team`: AC Milan, FC Barcelona, o N/A
- `Half`: 1st Half o 2nd Half
- `Max Players in the box`: Jugadores en el área (cuando aplica)
- `Direction of ball entry`: Dirección (Horizontal, Vertical, Diagonal)

**Tipos de eventos detectados (17):**
```
1. GOALS                           - Goles marcados
2. PLAYERS IN THE BOX              - Jugadores en el área
3. BALL IN FINAL THIRD            - Balón en tercio final
4. BALL IN THE BOX                - Balón en el área
5. SET PIECES                      - Balones parados
6. BUILD UP                        - Construcción desde atrás
7. PROGRESSION                     - Progresiones
8. ATTACKING TRANSITION           - Transiciones ofensivas
9. DEFENSIVE TRANSITION           - Transiciones defensivas
10. DEFENDING IN ATTACKING THIRD  - Defensa alta
11. DEFENDING IN MIDDLE THIRD     - Defensa media
12. DEFENDING IN DEFENSIVE THIRD  - Defensa baja
13. LONG BALL                      - Balones largos
14. CREATING CHANCES               - Creación de ocasiones
```

#### 4.2. Script de Generación: `generate_event_clips.py`

**Flujo de generación:**

```python
# PASO 1: Cargar video completo del partido
video_completo = VideoFileClip("data/match_full.mp4", target_resolution=(360, None))

# PASO 2: Cargar CSV con eventos
eventos_df = pd.read_csv("data/eventos_pattern_segundos.csv")

# PASO 3: Filtrar eventos por criterios
eventos_filtrados = eventos_df[
    (eventos_df['code'] == tipo_evento) &
    (eventos_df['Team'] == equipo) &
    (eventos_df['Half'] == tiempo)
]

# PASO 4: Extraer clips individuales con margen
clips = []
for _, evento in eventos_filtrados.iterrows():
    inicio = max(0, evento['start'] - 2)  # 2 segundos antes
    fin = min(video.duration, evento['end'] + 2)  # 2 segundos después
    clip = video_completo.subclip(inicio, fin)
    clips.append(clip)

# PASO 5: Concatenar todos los clips del mismo tipo
video_concatenado = concatenate_videoclips(clips, method="compose")

# PASO 6: Exportar con compresión optimizada para WhatsApp
video_concatenado.write_videofile(
    output_path,
    codec='libx264',
    audio_codec='aac',
    bitrate='500k',  # Optimizado para WhatsApp (límite 16MB)
    preset='medium'
)

# PASO 7: Subir a Google Cloud Storage
upload_to_gcs(video_file, bucket, path)
```

**Optimizaciones implementadas:**
```
- Resolución: 360p (640x360) - Balance calidad/tamaño
- Bitrate: 500k - Compresión agresiva pero visible
- Codec: H.264 (libx264) - Compatible con WhatsApp
- Audio: AAC - Estándar móvil
- Límite de tamaño: <16MB por video (restricción WhatsApp)
- Margen temporal: ±2 segundos por evento
```

#### 4.3. Resultado: 53 Clips Generados

**Nomenclatura de archivos:**
```
{tipo_evento}_{equipo}_{tiempo}_{resolucion}.mp4

Ejemplos:
- goals_barcelona_2nd_half_360p.mp4
- attacking_transition_ac_milan_1st_half_360p.mp4
- set_pieces_barcelona_1st_half_360p.mp4
```

**Metadata en JSON: `metadata_with_urls.json`**
```json
{
  "fecha_generacion": "2026-02-19T20:46:38.936513",
  "video_fuente": "data/match_full.mp4",
  "total_videos": 53,
  "tiempo_total_minutos": 35.59,
  "videos": [
    {
      "tipo_evento": "ATTACKING TRANSITION",
      "equipo": "AC Milan",
      "tiempo": "1st Half",
      "archivo": "attacking_transition_ac_milan_1st_half_360p.mp4",
      "num_clips": 16,
      "duracion_total_segundos": 621.54,
      "tamaño_mb": 84.3,
      "gcs_url": "https://storage.googleapis.com/proyecto-futbol-clips/match-clips/attacking_transition_ac_milan_1st_half_360p.mp4",
      "gcs_bucket": "proyecto-futbol-clips",
      "gcs_path": "match-clips/attacking_transition_ac_milan_1st_half_360p.mp4"
    }
  ]
}
```

---

## 5. Flujo de Conversación del Bot

### 💬 Procesamiento de Mensajes del Usuario

#### 5.1. Entrada de Mensajes

**FastAPI Webhook Endpoint:**
```python
# app.py
@app.post("/webhook")
async def webhook_whatsapp(request: Request):
    """
    Recibe mensajes de WhatsApp Cloud API
    """
    body = await request.json()
    
    # 1. Extraer información del mensaje
    entry = body["entry"][0]
    changes = entry["changes"][0]
    value = changes["value"]
    
    # 2. Obtener datos del usuario
    message = value["messages"][0]
    number = message["from"]
    message_type = message["type"]
    
    # 3. Validar usuario autorizado
    if not user_validator.is_valid_user(number):
        return {"status": "unauthorized"}
    
    # 4. Extraer contenido según tipo
    if message_type == "text":
        text = message["text"]["body"]
        audio_id = None
    elif message_type == "audio":
        text = None
        audio_id = message["audio"]["id"]
    
    # 5. Procesar mensaje en thread pool (evitar bloqueo)
    loop = asyncio.get_event_loop()
    response_data = await loop.run_in_executor(
        None,
        message_handler.process_message,
        text,
        number,
        message_type,
        audio_id
    )
    
    # 6. Enviar respuesta a WhatsApp
    await whatsapp_service.send_message_async(response_data)
    
    return {"status": "ok"}
```

#### 5.2. Clasificación de Mensajes

**MessageHandler - Orquestador Principal:**
```python
# services/message_handler.py

class MessageHandler:
    def process_message(self, text, number, message_type, audio_id):
        """
        Clasifica y procesa el mensaje según su tipo
        """
        
        # CASO 1: Mensaje de Audio
        if message_type == "audio":
            result = self._handle_audio_message(audio_id, number)
            if "transcription" in result:
                # Continuar con el texto transcrito
                text = result["transcription"]
                self.user_history.add_message(number, text, "user")
                result = self._handle_agent_message(text, number)
        
        # CASO 2: Mensaje de Texto
        else:
            self.user_history.add_message(number, text, "user")
            normalized_text = self._normalize_text(text)
            
            # Subcaso 2A: Saludo puro
            if self._is_pure_greeting(normalized_text):
                result = self._handle_predefined_message(normalized_text, number)
            
            # Subcaso 2B: Solicitud de "mejor partido"
            elif self._is_best_match_request(normalized_text):
                result = self._handle_video_message(number, video_type="best_match")
            
            # Subcaso 2C: Solicitud de video genérica
            elif self._is_video_request(normalized_text):
                result = self._handle_video_message(number, video_type="general")
            
            # Subcaso 2D: Consulta analítica (usar agente IA)
            else:
                result = self._handle_agent_message(text, number)
            
            # Guardar respuesta en historial
            if "text" in result:
                self.user_history.add_message(
                    number, 
                    result["text"]["body"], 
                    "assistant"
                )
        
        return result
```

#### 5.3. Procesamiento de Audio

**WhatsAppAudioTranscriber:**
```python
# agent_audio_transcriber.py

class WhatsAppAudioTranscriber:
    def process_audio(self, audio_id):
        """
        Descarga audio de WhatsApp y transcribe con OpenAI Whisper
        """
        
        # 1. Obtener URL del audio desde WhatsApp API
        media_url = self._get_media_url(audio_id)
        
        # 2. Descargar archivo de audio
        audio_response = requests.get(
            media_url,
            headers={"Authorization": f"Bearer {self.whatsapp_token}"}
        )
        
        # 3. Guardar temporalmente
        temp_path = f"/tmp/audio_{audio_id}.ogg"
        with open(temp_path, "wb") as f:
            f.write(audio_response.content)
        
        # 4. Transcribir con OpenAI Whisper
        with open(temp_path, "rb") as audio_file:
            transcription = openai.Audio.transcribe(
                model="whisper-1",
                file=audio_file,
                language="es"
            )
        
        # 5. Limpiar archivo temporal
        os.remove(temp_path)
        
        return {
            "success": True,
            "transcription": transcription["text"]
        }
```

---

## 6. Componentes Técnicos Detallados

### 🤖 LangGraph Agent - Cerebro del Bot

#### 6.1. Arquitectura del Agente

**flow_agent.py - Definición del Grafo:**

```python
"""
LangGraph StateGraph - Agente conversacional con herramientas
"""

# ESTADO DEL AGENTE
class MessagesState(TypedDict):
    messages: list[HumanMessage | AIMessage | ToolMessage]

# MODELO LLM
llm = ChatOpenAI(api_key=OPENAI_API_KEY, model="gpt-4o", temperature=0)

# HERRAMIENTAS DISPONIBLES
@tool
def buscar_eventos_partido(consulta_usuario: str) -> dict:
    """
    Busca clips de video de eventos específicos del partido.
    """
    return buscar_evento_deportivo(consulta_usuario)

@tool
def consultar_analisis_tactico(consulta_usuario: str, partido_id: str = "milan_barcelona_2023") -> dict:
    """
    Consulta métricas y análisis táctico del partido.
    """
    service = TacticalAnalysisService()
    return service.search_analysis(consulta_usuario, partido_id)

# VINCULAR HERRAMIENTAS AL LLM
llm_with_tools = llm.bind_tools([buscar_eventos_partido, consultar_analisis_tactico])

# NODOS DEL GRAFO
def assistant(state: MessagesState):
    """Nodo principal: LLM decide qué hacer"""
    sys_msg = SystemMessage(content=PROMPT_ASSISTANT)
    messages = [sys_msg] + state["messages"]
    response = llm_with_tools.invoke(messages)
    return {"messages": [response]}

def should_continue(state: MessagesState):
    """Decisión: ¿Usar herramientas o terminar?"""
    last_message = state["messages"][-1]
    
    if hasattr(last_message, 'tool_calls') and last_message.tool_calls:
        return "tools"  # Ejecutar herramientas
    
    return END  # Terminar

def call_tools(state: MessagesState):
    """Nodo de ejecución de herramientas"""
    tool_node = ToolNode([buscar_eventos_partido, consultar_analisis_tactico])
    return tool_node.invoke(state)

# CONSTRUCCIÓN DEL GRAFO
graph_builder = StateGraph(MessagesState)

# Agregar nodos
graph_builder.add_node("assistant", assistant)
graph_builder.add_node("tools", call_tools)

# Definir flujo
graph_builder.add_edge(START, "assistant")
graph_builder.add_conditional_edges(
    "assistant",
    should_continue,
    {
        "tools": "tools",
        END: END
    }
)
graph_builder.add_edge("tools", "assistant")

# Compilar grafo
graph = graph_builder.compile()
```

**Flujo Visual del Grafo:**
```
START
  ↓
[ASSISTANT]  ← Prompt del sistema + historial
  |           + mensaje del usuario
  |
  ↓
[SHOULD_CONTINUE?]
  |
  ├─→ tool_calls detectados → [TOOLS]
  |                              ↓
  |                         (ejecutar herramientas)
  |                              ↓
  |                        [ASSISTANT] (procesar resultados)
  |                              ↓
  |                        [SHOULD_CONTINUE?]
  |
  └─→ sin tool_calls → END (respuesta final)
```

#### 6.2. Prompt del Sistema

**config/prompt/asistance.py:**
```python
PROMPT_ASSISTANT = """
Actúas como un asistente experto en análisis de partidos y scouting de fútbol.

**Capacidades:**
1. **Buscar clips de video** de eventos específicos de partidos
2. **Consultar análisis táctico detallado** con 17 métricas avanzadas
3. **Combinar insights analíticos con evidencia en video**
4. **Entender consultas de audio** (transcripción automática)

**🎯 CUANDO USAR CADA HERRAMIENTA:**

`buscar_eventos_partido` - Para solicitudes de VIDEO:
- Ejemplos: "muéstrame los goles", "quiero ver contraataques"
- Usa cuando el usuario pide VER, MOSTRAR, ENVIAR clips

`consultar_analisis_tactico` - Para preguntas ANALÍTICAS:
- Ejemplos: "¿cómo fue el pressing del Barça?", "estadísticas de repliegues"
- Usa cuando el usuario pregunta CÓMO, POR QUÉ, QUÉ TAL, métricas

**AMBAS HERRAMIENTAS** - Para análisis + evidencia:
- Primero consulta análisis, luego busca videos relacionados

**📊 Datos disponibles:**

FUENTE 1: MÉTRICAS CUANTITATIVAS (17 indicadores)
- Altura defensiva, pressing, compactación, amplitud
- Posesión, transiciones, repliegues, cambios de orientación
- Timeline de eventos tácticos

FUENTE 2: ANÁLISIS PROFUNDO (44 preguntas/respuestas)
- Organizadas en 9 categorías tácticas
- Dominio, construcción, progresión, defensa
- Transiciones, set pieces, juego en área, temporal

FUENTE 3: VISUALIZACIÓN
- momentum.png: Calidad de decisiones de pase

**Partido disponible:**
- AC Milan vs FC Barcelona (0-1)
- Partit Amistós Gira 2023-2024

**Estilo de respuesta:**
- Profesional y conciso
- Datos cuantitativos cuando sea relevante
- Combina análisis con evidencia visual
- Menciona fuentes de datos cuando uses `consultar_analisis_tactico`
"""
```

---

### 🔍 Herramienta 1: Búsqueda de Eventos (Videos)

#### 6.3. EventSearchService - Búsqueda Semántica de Clips

**services/event_search_service.py:**

```python
class EventSearchService:
    """
    Servicio para búsqueda inteligente de clips de video
    """
    
    def __init__(self, metadata_path="data/eventos_metadata.json"):
        self.metadata_path = metadata_path
        self.eventos = []
        self.eventos_por_tipo = {}
        self._load_metadata()
        self._create_mapping()
    
    def _create_mapping(self):
        """
        Mapeo de términos naturales a códigos de eventos
        """
        self.eventos_mapping = {
            # Goles
            'gol': 'GOALS',
            'goles': 'GOALS',
            'anotacion': 'GOALS',
            
            # Corners
            'corner': 'SET PIECES',
            'corners': 'SET PIECES',
            'tiro de esquina': 'SET PIECES',
            
            # Transiciones
            'contraataque': 'ATTACKING TRANSITION',
            'transicion ofensiva': 'ATTACKING TRANSITION',
            
            # Construcción
            'construccion': 'BUILD UP',
            'salida de balon': 'BUILD UP',
            
            # Pressing
            'presion alta': 'DEFENDING IN ATTACKING THIRD',
            
            # ... 50+ mapeos más
            
            # Equipos
            'barcelona': 'FC Barcelona',
            'barça': 'FC Barcelona',
            'milan': 'AC Milan',
            
            # Tiempos
            'primer tiempo': '1st Half',
            'segundo tiempo': '2nd Half'
        }
    
    def buscar_evento(self, consulta: str) -> dict:
        """
        Búsqueda semántica de eventos
        
        ALGORITMO:
        1. Normalizar consulta (lowercase, sin acentos)
        2. Extraer tipo_evento, equipo, tiempo de la consulta
        3. Buscar en índice de videos
        4. Retornar URL de GCS + metadata
        """
        
        # 1. Normalizar
        consulta_norm = self._normalize_text(consulta)
        
        # 2. Extraer componentes
        tipo_evento = self._extract_event_type(consulta_norm)
        equipo = self._extract_team(consulta_norm)
        tiempo = self._extract_half(consulta_norm)
        
        # 3. Buscar video exacto
        if tipo_evento and equipo and tiempo:
            video = self._find_exact_match(tipo_evento, equipo, tiempo)
            if video:
                return {
                    "success": True,
                    "url_video": video["gcs_url"],
                    "tipo_evento": video["tipo_evento"],
                    "equipo": video["equipo"],
                    "tiempo": video["tiempo"],
                    "num_clips": video["num_clips"],
                    "duracion_segundos": video["duracion_total_segundos"]
                }
        
        # 4. Búsqueda parcial (solo tipo_evento)
        elif tipo_evento:
            videos = self.eventos_por_tipo.get(tipo_evento, [])
            if videos:
                return {
                    "success": True,
                    "multiple": True,
                    "videos": [
                        {
                            "url": v["gcs_url"],
                            "equipo": v["equipo"],
                            "tiempo": v["tiempo"],
                            "num_clips": v["num_clips"]
                        }
                        for v in videos
                    ],
                    "tipo_evento": tipo_evento,
                    "mensaje": f"Encontré {len(videos)} clips de {tipo_evento}"
                }
        
        # 5. No encontrado
        return {
            "success": False,
            "error": "No encontré clips que coincidan con tu búsqueda"
        }
    
    def _extract_event_type(self, consulta: str) -> str:
        """
        Extrae el tipo de evento de la consulta usando el mapeo
        """
        for termino, codigo in self.eventos_mapping.items():
            if termino in consulta and codigo in [
                'GOALS', 'SET PIECES', 'ATTACKING TRANSITION',
                'PROGRESSION', 'BUILD UP', 'DEFENDING IN ATTACKING THIRD'
                # ... etc
            ]:
                return codigo
        return None
```

**Función wrapper para LangGraph:**
```python
# services/event_search_service.py

def buscar_evento_deportivo(consulta_usuario: str) -> dict:
    """
    Función de alto nivel usada por el agente LangGraph
    """
    service = EventSearchService()
    result = service.buscar_evento(consulta_usuario)
    
    # Formatear resultado para el agente
    if result.get("success"):
        if result.get("multiple"):
            return {
                "status": "multiple_results",
                "tipo_evento": result["tipo_evento"],
                "num_videos": len(result["videos"]),
                "videos": result["videos"],
                "mensaje": result["mensaje"]
            }
        else:
            return {
                "status": "found",
                "tipo_evento": result["tipo_evento"],
                "equipo": result.get("equipo"),
                "tiempo": result.get("tiempo"),
                "url_video": result["url_video"],
                "num_clips": result["num_clips"],
                "duracion": f"{result['duracion_segundos']:.1f}s"
            }
    else:
        return {
            "status": "not_found",
            "error": result["error"]
        }
```

---

### 📊 Herramienta 2: Análisis Táctico (RAG)

#### 6.4. TacticalAnalysisService - RAG Multi-Fuente

**services/tactical_analysis_service.py:**

```python
class TacticalAnalysisService:
    """
    Sistema RAG (Retrieval-Augmented Generation) ligero
    Búsqueda semántica en documentos markdown estructurados
    """
    
    def __init__(self, partidos_dir="data/partidos"):
        self.partidos_dir = partidos_dir
        self.metadata = self._load_metadata()
    
    def search_analysis(self, consulta: str, partido_id: str = "milan_barcelona_2023") -> dict:
        """
        Búsqueda inteligente en análisis táctico
        
        ALGORITMO RAG:
        1. Determinar fuente relevante (métricas vs Q&A)
        2. Cargar documento(s)
        3. Dividir en secciones
        4. Calcular relevancia semántica
        5. Retornar top-k secciones
        """
        
        # 1. Normalizar consulta
        consulta_norm = self._normalize_text(consulta)
        
        # 2. Detectar si consulta requiere gráfico de momentum
        needs_momentum = self._detect_momentum_query(consulta_norm)
        
        # 3. Cargar documentos relevantes
        metricas_content = self._load_metrics_document(partido_id)
        qa_content = self._load_qa_document(partido_id)
        
        # 4. Dividir en secciones
        metricas_sections = self._split_into_sections(metricas_content, 'metrics')
        qa_sections = self._split_into_sections(qa_content, 'qa')
        
        # 5. Búsqueda semántica
        relevant_sections = self._semantic_search(
            consulta_norm,
            metricas_sections + qa_sections,
            top_k=3
        )
        
        # 6. Construir respuesta
        return {
            "success": True,
            "consulta": consulta,
            "partido": partido_id,
            "num_secciones": len(relevant_sections),
            "secciones": [
                {
                    "titulo": sec["title"],
                    "fuente": sec["source"],
                    "contenido": sec["content"],
                    "relevancia": sec["score"]
                }
                for sec in relevant_sections
            ],
            "incluye_momentum": needs_momentum,
            "momentum_image": f"{partido_id}/momentum.png" if needs_momentum else None
        }
    
    def _split_into_sections(self, markdown_text: str, source_type: str) -> list:
        """
        Divide documento markdown en secciones
        
        PARSING:
        - Detecta headers (## y ###)
        - Extrae contenido entre headers
        - Mantiene metadata (fuente, categoría, línea)
        """
        sections = []
        lines = markdown_text.split('\n')
        current_section = None
        current_content = []
        
        for i, line in enumerate(lines):
            # Detectar headers markdown
            header_match = re.match(r'^(#{2,3})\s+(.+)$', line)
            
            if header_match:
                # Guardar sección anterior
                if current_section:
                    current_section['content'] = '\n'.join(current_content).strip()
                    sections.append(current_section)
                
                # Iniciar nueva sección
                level = len(header_match.group(1))
                title = header_match.group(2).strip()
                
                current_section = {
                    'title': title,
                    'level': level,
                    'source': source_type,
                    'start_line': i,
                    'content': ''
                }
                current_content = []
            
            else:
                # Acumular contenido
                current_content.append(line)
        
        # Guardar última sección
        if current_section:
            current_section['content'] = '\n'.join(current_content).strip()
            sections.append(current_section)
        
        return sections
    
    def _semantic_search(self, query: str, sections: list, top_k: int = 3) -> list:
        """
        Búsqueda semántica simple basada en:
        1. Coincidencia de palabras clave (TF-IDF simplificado)
        2. Coincidencia exacta de términos
        3. Peso por tipo de fuente (métricas vs Q&A)
        """
        scored_sections = []
        
        # Extraer keywords de la query
        query_keywords = set(query.split())
        
        for section in sections:
            score = 0
            content_norm = self._normalize_text(section['content'])
            title_norm = self._normalize_text(section['title'])
            
            # Scoring basado en keywords
            for keyword in query_keywords:
                # Título (peso 3x)
                if keyword in title_norm:
                    score += 3
                
                # Contenido (peso 1x)
                if keyword in content_norm:
                    score += content_norm.count(keyword)
            
            # Boost para métricas si query menciona números/estadísticas
            if any(term in query for term in ['cuanto', 'cuantos', '%', 'estadistica', 'numero']):
                if section['source'] == 'metrics':
                    score *= 1.5
            
            # Boost para Q&A si query es pregunta directa
            if query.startswith(('como', 'por que', 'cuando', 'donde', 'quien')):
                if section['source'] == 'qa':
                    score *= 1.3
            
            section['score'] = score
            scored_sections.append(section)
        
        # Ordenar por relevancia
        scored_sections.sort(key=lambda x: x['score'], reverse=True)
        
        return scored_sections[:top_k]
    
    def _detect_momentum_query(self, consulta: str) -> bool:
        """
        Detecta si la consulta requiere el gráfico de momentum
        """
        momentum_keywords = [
            'pase', 'pass', 'opciones', 'decisions', 'decision',
            'calidad', 'quality', 'momentum', 'ranking'
        ]
        return any(kw in consulta for kw in momentum_keywords)
```

---

### 📤 Gestión de Respuestas Multimodales

#### 6.5. MessageHandler - Extracción y Combinación de Respuestas

**Extracción de resultados de herramientas:**
```python
# services/message_handler.py

def _extract_event_from_messages(self, messages: list) -> dict:
    """
    Extrae información de eventos de video de los mensajes del agent
    """
    for msg in messages:
        if hasattr(msg, 'content') and isinstance(msg.content, str):
            try:
                # Buscar resultados de buscar_eventos_partido
                if '"status": "found"' in msg.content or '"url_video"' in msg.content:
                    # Parsear JSON del resultado
                    result = json.loads(msg.content)
                    return result
            except:
                pass
    return {}

def _extract_analysis_from_messages(self, messages: list) -> dict:
    """
    Extrae información de análisis táctico de los mensajes
    """
    for msg in messages:
        if hasattr(msg, 'content') and isinstance(msg.content, str):
            try:
                if '"secciones"' in msg.content or '"fuente"' in msg.content:
                    result = json.loads(msg.content)
                    return result
            except:
                pass
    return {}

def _extract_image_from_messages(self, messages: list) -> dict:
    """
    Detecta si el análisis incluye referencia a imagen de momentum
    """
    for msg in messages:
        if hasattr(msg, 'content') and isinstance(msg.content, str):
            if 'momentum.png' in msg.content or '"incluye_momentum": true' in msg.content:
                return {"has_image": True, "path": "data/partidos/milan_barcelona_2023/momentum.png"}
    return {}
```

**Tipos de respuesta:**

```python
# services/message_handler.py

# TIPO 1: Solo texto
def _send_text_response(self, number, text):
    return {
        "messaging_product": "whatsapp",
        "recipient_type": "individual",
        "to": number,
        "type": "text",
        "text": {
            "preview_url": False,
            "body": text
        }
    }

# TIPO 2: Solo video
def _send_event_video(self, number, url_video, tipo_evento, num_clips, equipo=None, tiempo=None):
    descripcion = f"🎬 {tipo_evento}"
    if equipo:
        descripcion += f" - {equipo}"
    if tiempo:
        descripcion += f" ({tiempo})"
    descripcion += f"\n📊 {num_clips} clips concatenados"
    
    return {
        "messaging_product": "whatsapp",
        "recipient_type": "individual",
        "to": number,
        "type": "video",
        "video": {
            "link": url_video,
            "caption": descripcion
        }
    }

# TIPO 3: Análisis + imagen
def _send_analysis_with_image(self, number, analisis_info, image_ref, last_message):
    # Primero enviar texto del análisis
    texto_analisis = self._format_analysis_response(analisis_info, last_message)
    self.whatsapp_service.send_message({
        "messaging_product": "whatsapp",
        "to": number,
        "type": "text",
        "text": {"body": texto_analisis}
    })
    
    # Luego enviar imagen
    return {
        "messaging_product": "whatsapp",
        "to": number,
        "type": "image",
        "image": {
            "link": f"https://example.com/{image_ref['path']}",
            "caption": "📊 Gráfico de momentum - Calidad de decisiones de pase"
        }
    }

# TIPO 4: Análisis + video (combinada)
def _send_combined_response(self, number, analisis_info, evento_info, last_message):
    # Texto con análisis
    texto = self._format_analysis_response(analisis_info, last_message)
    texto += "\n\n🎬 Te envío también clips de video como evidencia..."
    
    self.whatsapp_service.send_message({
        "messaging_product": "whatsapp",
        "to": number,
        "type": "text",
        "text": {"body": texto}
    })
    
    # Video
    return self._send_event_video(
        number,
        evento_info['url_video'],
        evento_info['tipo_evento'],
        evento_info['num_clips'],
        evento_info.get('equipo'),
        evento_info.get('tiempo')
    )

# TIPO 5: Análisis + imagen + video (triple)
def _send_triple_response(self, number, analisis_info, image_ref, evento_info, last_message):
    # 1. Texto
    texto = self._format_analysis_response(analisis_info, last_message)
    self.whatsapp_service.send_message({
        "messaging_product": "whatsapp",
        "to": number,
        "type": "text",
        "text": {"body": texto}
    })
    
    # 2. Imagen
    self.whatsapp_service.send_message({
        "messaging_product": "whatsapp",
        "to": number,
        "type": "image",
        "image": {
            "link": f"https://example.com/{image_ref['path']}",
            "caption": "📊 Gráfico de momentum"
        }
    })
    
    # 3. Video
    return self._send_event_video(
        number,
        evento_info['url_video'],
        evento_info['tipo_evento'],
        evento_info['num_clips'],
        evento_info.get('equipo'),
        evento_info.get('tiempo')
    )
```

---

## 7. Integración de Conocimiento Táctico

### 🧠 Proceso Completo: De Datos a Conocimiento

```
┌───────────────────────────────────────────────────────────────────┐
│ FASE 1: ADQUISICIÓN DE DATOS (Offline)                           │
└───────────────────────────────────────────────────────────────────┘

[Partido Real]
     ↓
[Sistema de Tracking FIFA - EPTS]
├── Cámaras de seguimiento
├── Posiciones (X, Y) de 22 jugadores a 25 Hz
├── Posición del balón
└── Timestamps sincronizados
     ...

┌───────────────────────────────────────────────────────────────────┐
│ FASE 2: ANÁLISIS TÁCTICO (Offline - Notebooks Python)            │
└───────────────────────────────────────────────────────────────────┘

[tracking_data_f.ipynb]
     ↓
├── Carga datos de tracking
├── Detecta eventos tácticos por frame
│   ├── ¿5+ jugadores en área? → PLAYERS IN THE BOX
│   ├── ¿Balón en tercio final? → BALL IN FINAL THIRD
│   ├── ¿Cambio de posesión rápido? → ATTACKING TRANSITION
│   └── ... (17 tipos de eventos)
├── Calcula 17 métricas tácticas
│   ├── Posiciones promedio → Altura defensiva
│   ├── Distancias entre jugadores → Compactación
│   ├── Velocidades en transición → Velocidad de repliegue
│   └── ...
└── SALIDA: metricas_analisis_tacticas.md

[analisis_tactico_completo.ipynb]
     ↓
├── Carga eventos detectados
├── Responde 44 preguntas estructuradas
│   ├── Filtra eventos por tipo/equipo/tiempo
│   ├── Calcula agregaciones (counts, sums, means)
│   ├── Analiza secuencias temporales
│   └── Genera insights causales
└── SALIDA: preguntas_respuestas_analisis_tactico.md

[Generación de gráficos]
     ↓
├── Opciones de pase por timestamp
├── Ranking de decisión vs mejor opción
└── SALIDA: momentum.png

┌───────────────────────────────────────────────────────────────────┐
│ FASE 3: DETECCIÓN DE EVENTOS PARA VIDEO (Offline)                │
└───────────────────────────────────────────────────────────────────┘

[tracking_data_f.ipynb - Exportación XML/CSV]
     ↓
├── Eventos detectados con timestamps
├── Formato: ID, start, end, code, Team, Half
└── SALIDA: eventos_pattern_segundos.csv

Ejemplo de registro:
ID  | start  | end    | code                    | Team         | Half
15  | 194.04 | 229.04 | ATTACKING TRANSITION   | AC Milan     | 1st Half
16  | 194.04 | 229.04 | DEFENSIVE TRANSITION   | FC Barcelona | 1st Half

┌───────────────────────────────────────────────────────────────────┐
│ FASE 4: GENERACIÓN DE CLIPS (Offline - Script Python)            │
└───────────────────────────────────────────────────────────────────┘

[generate_event_clips.py]
     ↓
ENTRADA:
├── match_full.mp4 (video completo del partido)
├── eventos_pattern_segundos.csv (timestamps de eventos)

PROCESO:
├── 1. Agrupar eventos por (tipo, equipo, tiempo)
│   → 53 combinaciones únicas
│
├── 2. Para cada combinación:
│   ├── Filtrar eventos del CSV
│   ├── Extraer clips con margen (±2s)
│   ├── Concatenar clips
│   ├── Comprimir a 360p (bitrate 500k)
│   ├── Validar tamaño <16MB
│   └── Subir a Google Cloud Storage
│
└── 3. Generar metadata JSON

SALIDA:
├── 53 archivos .mp4 en clips_eventos/
├── metadata_with_urls.json (índice con URLs GCS)
└── Estructura de nombres: {evento}_{equipo}_{tiempo}_360p.mp4

Ejemplo:
attacking_transition_ac_milan_1st_half_360p.mp4
└── 16 clips concatenados
└── URL: https://storage.googleapis.com/proyecto-futbol-clips/match-clips/attacking_transition_ac_milan_1st_half_360p.mp4

┌───────────────────────────────────────────────────────────────────┐
│ FASE 5: INDEXACIÓN PARA BOT (Offline → Online)                   │
└───────────────────────────────────────────────────────────────────┘

[Estructura de datos final en producción]

📁 data/partidos/milan_barcelona_2023/
├── metricas_analisis_tacticas.md      ← 17 métricas cuantitativas
├── preguntas_respuestas_analisis_tactico.md  ← 44 Q&A
└── momentum.png                         ← Gráfico de calidad de pases

📁 clips_eventos/
├── metadata_with_urls.json             ← Índice de videos
└── [53 clips subidos a GCS]

┌───────────────────────────────────────────────────────────────────┐
│ FASE 6: CONSULTA EN TIEMPO REAL (Online - Bot WhatsApp)          │
└───────────────────────────────────────────────────────────────────┘

[Usuario envía mensaje por WhatsApp]
     ↓
[FastAPI recibe webhook]
     ↓
[MessageHandler clasifica mensaje]
     ↓
[LangGraph Agent procesa consulta]
     │
     ├─→ Detecta necesidad de ANÁLISIS
     │   └→ consultar_analisis_tactico()
     │       ├── TacticalAnalysisService.search_analysis()
     │       ├── Carga metricas_analisis_tacticas.md
     │       ├── Carga preguntas_respuestas_analisis_tactico.md
     │       ├── Divide en secciones
     │       ├── Búsqueda semántica (TF-IDF)
     │       ├── Retorna top-3 secciones relevantes
     │       └── + momentum.png si aplica
     │
     └─→ Detecta necesidad de VIDEO
         └→ buscar_eventos_partido()
             ├── EventSearchService.buscar_evento()
             ├── Mapea términos naturales → códigos de evento
             ├── Filtra por tipo/equipo/tiempo
             ├── Consulta metadata_with_urls.json
             └── Retorna URL de GCS

[Agent combina resultados]
     ├── Genera respuesta en lenguaje natural
     ├── Decide formato de respuesta
     │   ├── Solo texto
     │   ├── Texto + imagen
     │   ├── Texto + video
     │   └── Texto + imagen + video
     └── MessageHandler envía respuesta(s)

[WhatsApp entrega mensaje al usuario]
     └── Texto/imagen/video en la conversación
```

---

## 8. Gestión de Videos y Multimedia

### 🎥 Pipeline de Video Completo

#### 8.1. Arquitectura de Almacenamiento

```
LOCAL (Generación)                     CLOUD (Distribución)

clips_eventos/                         Google Cloud Storage
├── .mp4 files (53 clips)      →      ├── Bucket: proyecto-futbol-clips
├── metadata.json                      ├── Prefix: match-clips/
└── metadata_with_urls.json            └── URLs públicas con firma temporal
```

#### 8.2. Proceso de Subida a GCS

**upload_clips_to_gcs.py:**
```python
from google.cloud import storage
import json

def upload_to_gcs(local_file, bucket_name, gcs_path):
    """
    Sube video a Google Cloud Storage
    """
    # 1. Autenticación
    storage_client = storage.Client.from_service_account_json(
        'gcs-service-account-key.json'
    )
    
    # 2. Obtener bucket
    bucket = storage_client.bucket(bucket_name)
    
    # 3. Crear blob
    blob = bucket.blob(gcs_path)
    
    # 4. Subir archivo
    blob.upload_from_filename(
        local_file,
        content_type='video/mp4'
    )
    
    # 5. Hacer público (o generar URL firmada)
    blob.make_public()
    
    # 6. Retornar URL pública
    return blob.public_url

def process_all_clips():
    """
    Procesa todos los clips y actualiza metadata con URLs
    """
    with open('clips_eventos/metadata.json', 'r') as f:
        metadata = json.load(f)
    
    for video in metadata['videos']:
        local_path = video['path_completo']
        gcs_path = f"match-clips/{video['archivo']}"
        
        # Subir a GCS
        url = upload_to_gcs(
            local_path,
            'proyecto-futbol-clips',
            gcs_path
        )
        
        # Actualizar metadata
        video['gcs_url'] = url
        video['gcs_bucket'] = 'proyecto-futbol-clips'
        video['gcs_path'] = gcs_path
    
    # Guardar metadata actualizada
    with open('clips_eventos/metadata_with_urls.json', 'w') as f:
        json.dump(metadata, f, indent=2, ensure_ascii=False)
```

#### 8.3. Envío de Video por WhatsApp

**WhatsAppService:**
```python
# services/whatsapp_service.py

class WhatsAppService:
    async def send_message_async(self, message_data):
        """
        Envía mensaje (texto/imagen/video) a WhatsApp Cloud API
        """
        async with httpx.AsyncClient() as client:
            response = await client.post(
                Config.WHATSAPP_API_URL,
                headers={
                    "Content-Type": "application/json",
                    "Authorization": f"Bearer {Config.WHATSAPP_TOKEN}"
                },
                json=message_data,
                timeout=30.0
            )
            return response.json()

# Payload para video
video_payload = {
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "+34600000000",
    "type": "video",
    "video": {
        "link": "https://storage.googleapis.com/proyecto-futbol-clips/match-clips/clip.mp4",
        "caption": "🎬 GOALS - FC Barcelona (2nd Half)\n📊 1 clip - 23.0s"
    }
}
```

#### 8.4. Consideraciones de Tamaño

**Límites de WhatsApp:**
- **Video**: Máximo 16 MB
- **Imagen**: Máximo 5 MB
- **Audio**: Máximo 16 MB

**Estrategias de optimización implementadas:**
```python
# Configuración de exportación en generate_event_clips.py

video.write_videofile(
    output_path,
    codec='libx264',           # H.264 (mejor compresión)
    audio_codec='aac',         # AAC (estándar móvil)
    bitrate='500k',            # 500 kbps (agresivo pero funcional)
    preset='medium',           # Balance velocidad/compresión
    threads=4,                 # Paralelización
    fps=24,                    # Reducir de 25/30 fps
    audio_bitrate='128k',      # Audio estéreo 128kbps
    temp_audiofile='temp.m4a'  # Separar audio para mejor compresión
)

# Validación de tamaño
if os.path.getsize(output_path) > 16 * 1024 * 1024:
    # Regenerar con bitrate más bajo
    regenerate_with_lower_bitrate(output_path, target_bitrate='300k')
```

---

## 9. Flujo de Datos Completo

### 📊 Flujo End-to-End Completo

```
═══════════════════════════════════════════════════════════════════════
EJEMPLO 1: Consulta Analítica Simple
═══════════════════════════════════════════════════════════════════════

👤 Usuario (WhatsApp):
"¿Cómo fue el pressing del Barcelona?"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📲 WhatsApp Cloud API:
POST /webhook
{
  "entry": [{
    "changes": [{
      "value": {
        "messages": [{
          "from": "+34600000000",
          "type": "text",
          "text": {"body": "¿Cómo fue el pressing del Barcelona?"}
        }]
      }
    }]
  }]
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⚙️ FastAPI (webhook handler):
1. Extrae: number, message_type="text", text
2. Valida usuario autorizado
3. Llama: message_handler.process_message(text, number, "text", None)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🧠 MessageHandler:
1. Normaliza texto
2. Detecta: NO es saludo puro
3. Detecta: NO es solicitud de video
4. → Enrutar a: _handle_agent_message()
5. Carga historial de conversación del usuario
6. Construye estado del agente:
   state = {
     "messages": [
       HumanMessage("Mensaje anterior..."),
       AIMessage("Respuesta anterior..."),
       HumanMessage("¿Cómo fue el pressing del Barcelona?")
     ]
   }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🤖 LangGraph Agent (flow_agent.py):

NODO: assistant
├── Input: state["messages"] + PROMPT_ASSISTANT
├── LLM (GPT-4o) analiza consulta
├── Detecta keywords: "pressing", "Barcelona"
├── Decide usar herramienta: consultar_analisis_tactico
└── Output: AIMessage con tool_call

{
  "tool_calls": [{
    "name": "consultar_analisis_tactico",
    "args": {
      "consulta_usuario": "pressing del Barcelona",
      "partido_id": "milan_barcelona_2023"
    }
  }]
}

DECISIÓN: should_continue
└── Detecta tool_calls → return "tools"

NODO: tools
└── Ejecuta: consultar_analisis_tactico("pressing del Barcelona", "milan_barcelona_2023")

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 TacticalAnalysisService.search_analysis():

1. Normaliza consulta: "pressing del barcelona"
2. Carga documentos:
   ├── metricas_analisis_tacticas.md (29,456 chars)
   └── preguntas_respuestas_analisis_tactico.md (48,921 chars)

3. Divide en secciones:
   ├── Métricas: 17 secciones
   └── Q&A: 53 secciones
   └── Total: 70 secciones

4. Búsqueda semántica:
   Query keywords: ['pressing', 'barcelona']
   
   Scoring de secciones:
   ┌────────────────────────────────────────────┬────────┬──────┐
   │ Sección                                    │ Fuente │ Score│
   ├────────────────────────────────────────────┼────────┼──────┤
   │ 2. Intensidad de Pressing                  │ metrics│ 18.5 │
   │ 4. Momentos de High Pressing               │ metrics│ 15.0 │
   │ Pregunta 12: ¿El Milan presionaba alto?    │ qa     │ 12.3 │
   └────────────────────────────────────────────┴────────┴──────┘

5. Detecta momentum: NO ('pressing' no está en momentum_keywords)

6. Retorna:
{
  "success": true,
  "consulta": "pressing del Barcelona",
  "partido": "milan_barcelona_2023",
  "num_secciones": 3,
  "secciones": [
    {
      "titulo": "2. Intensidad de Pressing",
      "fuente": "metrics",
      "contenido": "**FC Barcelona:** Pressing moderado\n\nAnálisis: ...",
      "relevancia": 18.5
    },
    {
      "titulo": "4. Momentos de High Pressing",
      "fuente": "metrics",
      "contenido": "**FC Barcelona:** Pressing moderado...",
      "relevancia": 15.0
    },
    {
      "titulo": "Pregunta 12: ¿El Milan presionaba alto?",
      "fuente": "qa",
      "contenido": "Build ups de Barça presionados...",
      "relevancia": 12.3
    }
  ],
  "incluye_momentum": false
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🤖 LangGraph Agent (continuación):

NODO: tools (resultado)
└── ToolMessage con resultado de consultar_analisis_tactico

NODO: assistant (segunda pasada)
├── Input: historial + ToolMessage
├── LLM genera respuesta en lenguaje natural
└── Output: AIMessage (sin tool_calls)

"Según el análisis del partido:

📊 **Intensidad de Pressing del FC Barcelona**
El Barcelona mantuvo un pressing **moderado** durante todo el partido, con un promedio de 2-3 jugadores cerca del balón.

📈 **Momentos de High Pressing**
Los momentos de alta presión colectiva (5+ jugadores presionando en campo rival) fueron moderados, sin optar por un pressing ultra agresivo.

🔍 **Dato Interesante**
El Milan presionó TODOS los build ups del Barcelona (11/11), pero el Barça logró salir exitosamente en el 100% de las ocasiones.

**Fuentes:** Métricas de Pressing + Análisis de Construcción"

DECISIÓN: should_continue
└── NO hay tool_calls → return END

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🧠 MessageHandler (procesa respuesta):

1. Extrae resultado de agent:
   └── last_message.content = "Según el análisis..."

2. Verifica herramientas usadas:
   ├── evento_info = _extract_event_from_messages() → {}
   ├── analisis_info = _extract_analysis_from_messages() → {"success": true, ...}
   └── image_ref = _extract_image_from_messages() → {}

3. Detecta: CASO 2 (Solo análisis, sin imagen ni video)

4. Formatea respuesta de texto y limpia UR URLs

5. Retorna:
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "+34600000000",
  "type": "text",
  "text": {
    "preview_url": false,
    "body": "Según el análisis del partido:\n\n📊 **Intensidad de Pressing del FC Barcelona**..."
  }
}

6. Guarda en historial:
   user_history.add_message(number, texto_respuesta, "assistant")

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⚙️ FastAPI (envía respuesta):

await whatsapp_service.send_message_async(response_data)
└── POST a WhatsApp Cloud API con payload de texto

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📲 WhatsApp Cloud API → Usuario recibe mensaje:

"Según el análisis del partido:

📊 **Intensidad de Pressing del FC Barcelona**
El Barcelona mantuvo un pressing **moderado** durante todo el partido..."


═══════════════════════════════════════════════════════════════════════
EJEMPLO 2: Solicitud de Video
═══════════════════════════════════════════════════════════════════════

👤 Usuario (WhatsApp):
"Muéstrame los goles del Barcelona"

[WhatsApp API envía webhook igual que Ejemplo 1]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🤖 LangGraph Agent:

NODO: assistant
├── Detecta keywords: "muéstrame", "goles", "barcelona"
├── Decide usar: buscar_eventos_partido
└── tool_call:
    {
      "name": "buscar_eventos_partido",
      "args": {"consulta_usuario": "goles del Barcelona"}
    }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 EventSearchService.buscar_evento():

1. Normaliza: "goles del barcelona"

2. Extrae componentes:
   ├── tipo_evento = _extract_event_type()
   │   └── "goles" en eventos_mapping → "GOALS"
   ├── equipo = _extract_team()
   │   └── "barcelona" en eventos_mapping → "FC Barcelona"
   └── tiempo = _extract_half()
       └── No encontrado → None

3. Busca en metadata:
   ├── Filtra: tipo="GOALS", equipo="FC Barcelona"
   └── Encuentra: 1 video

4. Retorna:
{
  "success": true,
  "url_video": "https://storage.googleapis.com/proyecto-futbol-clips/match-clips/goals_barcelona_2nd_half_360p.mp4",
  "tipo_evento": "GOALS",
  "equipo": "FC Barcelona",
  "tiempo": "2nd Half",
  "num_clips": 1,
  "duracion_segundos": 23.04
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🤖 LangGraph Agent (continuación):

NODO: tools (resultado)
└── ToolMessage con URL de video

NODO: assistant (genera respuesta)
└── "¡Encontré el gol del Barcelona! Te lo envío ahora mismo 🎬"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🧠 MessageHandler:

1. Detecta: CASO 3 (Solo video)

2. Llama: _send_event_video()

3. Retorna:
{
  "messaging_product": "whatsapp",
  "to": "+34600000000",
  "type": "video",
  "video": {
    "link": "https://storage.googleapis.com/proyecto-futbol-clips/match-clips/goals_barcelona_2nd_half_360p.mp4",
    "caption": "🎬 GOALS - FC Barcelona (2nd Half)\n📊 1 clip - 23.0s"
  }
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📲 Usuario recibe:
[VIDEO] con caption "🎬 GOALS - FC Barcelona (2nd Half)..."


═══════════════════════════════════════════════════════════════════════
EJEMPLO 3: Consulta Combinada (Análisis + Video)
═══════════════════════════════════════════════════════════════════════

👤 Usuario:
"¿Cómo fueron las transiciones del Milan? Muéstrame ejemplos"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🤖 LangGraph Agent:

NODO: assistant
├── Detecta consulta dual (análisis + video)
└── tool_calls (2 llamadas):
    [
      {
        "name": "consultar_analisis_tactico",
        "args": {"consulta_usuario": "transiciones del Milan"}
      },
      {
        "name": "buscar_eventos_partido",
        "args": {"consulta_usuario": "transiciones ofensivas Milan"}
      }
    ]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 Herramientas ejecutadas en paralelo:

TOOL 1: consultar_analisis_tactico()
└── Encuentra secciones sobre "Velocidad de Transiciones", "Pregunta 26", etc.

TOOL 2: buscar_eventos_partido()
└── Encuentra: attacking_transition_ac_milan_1st_half_360p.mp4

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🤖 LangGraph Agent (genera respuesta integrada):

"📊 **Transiciones Ofensivas del AC Milan**

El Milan tuvo **27 transiciones ofensivas** durante el partido, con una duración promedio de **34.9 segundos**.

❗**Problema de efectividad:**
Solo el **37%** de las transiciones llegaron al último tercio (10 de 27), lo que evidencia dificultades para superar el bloque medio del Barcelona.

📈 **Velocidad:**
Al recuperar el balón tras pérdida del Barça, el Milan tardaba en promedio **15.4 segundos** en llegar al último tercio.

🎬 Te envío clips de video con ejemplos de estas transiciones..."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🧠 MessageHandler:

1. Detecta: CASO 5 (Análisis + video, sin imagen)

2. Llama: _send_combined_response()

3. Envía SECUENCIALMENTE:
   a) POST texto con análisis
   b) POST video con clips

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📲 Usuario recibe:
1. [TEXTO] "📊 Transiciones Ofensivas del AC Milan..."
2. [VIDEO] 16 clips de transiciones del Milan
```

---

## 10. Configuración y Dependencias

### ⚙️ Variables de Entorno

**.env (configuración requerida):**
```bash
# OpenAI API
OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxx

# WhatsApp Cloud API
WHATSAPP_TOKEN=EAAxxxxxxxxxxxxxxxxxx
WHATSAPP_API_URL=https://graph.facebook.com/v17.0/PHONE_NUMBER_ID/messages
WHATSAPP_PHONE_NUMBER_ID=PHONE_NUMBER_ID

# Base de datos
DATABASE_URL=sqlite:///metapython.db

# Usuarios autorizados
USERS_FILE_PATH=usuarios.csv

# Google Cloud Storage (opcional)
GOOGLE_APPLICATION_CREDENTIALS=gcs-service-account-key.json
GCS_BUCKET_NAME=proyecto-futbol-clips
```

### 📦 Dependencias Principales

**requirements.txt (extracto clave):**
```txt
# Framework web
fastapi==0.104.1
uvicorn[standard]==0.24.0
python-dotenv==1.0.0

# Base de datos
sqlalchemy==2.0.23
alembic==1.13.0

# IA / LLM
langchain==0.1.0
langchain-openai==0.0.2
langgraph==0.0.20
openai==1.6.1

# Procesamiento de video
moviepy==1.0.3
opencv-python==4.8.1.78

# Almacenamiento en nube
google-cloud-storage==2.10.0

# HTTP y API
httpx==0.25.2
requests==2.31.0

# Análisis de datos
pandas==2.1.4
numpy==1.26.2

# Utilidades
pydantic==2.5.2
python-multipart==0.0.6
```

### 🚀 Comandos de Ejecución

**Desarrollo local:**
```bash
# 1. Instalar dependencias
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 2. Configurar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales

# 3. Inicializar base de datos
python -c "from models import db; db.init_app_fastapi()"

# 4. Ejecutar servidor
python main.py
# O con uvicorn directamente:
uvicorn "app:create_app" --host 0.0.0.0 --port 8080 --reload --factory
```

**Producción (Docker):**
```bash
# Build image
docker build -t bot_wsp:latest .

# Run container
docker run -d \
  -p 8080:8080 \
  --env-file .env \
  --name bot_wsp \
  bot_wsp:latest
```

---

## 📊 Métricas y Estadísticas del Sistema

### Números del Sistema Actual

**Datos procesados:**
- **1** partido completo analizado (AC Milan vs FC Barcelona)
- **640** eventos tácticos detectados
- **17** métricas tácticas calculadas
- **44** preguntas/respuestas generadas
- **70** secciones de análisis indexadas

**Videos generados:**
- **53** clips únicos
- **35.59 minutos** de video total
- **~2.8 GB** de almacenamiento en GCS
- **17** tipos de eventos diferentes
- **2** equipos × **2** tiempos × **17** eventos (max)

**Capacidades del bot:**
- **2** herramientas principales
- **3** tipos de fuentes de datos
- **5** formatos de respuesta (texto/imagen/video/combinados)
- **Transcripción** de audio en español
- **Historial** de conversación por usuario

---

## 📝 Glosario Técnico

**EPTS**: Electronic Performance and Tracking Systems (formato FIFA)  
**RAG**: Retrieval-Augmented Generation (IA con búsqueda de documentos)  
**LLM**: Large Language Model (modelo de lenguaje grande)  
**GCS**: Google Cloud Storage  
**Webhook**: Endpoint HTTP para recibir notificaciones de API externa  
**TF-IDF**: Term Frequency-Inverse Document Frequency (algoritmo de relevancia)  
**Tool**: Función que el agente IA puede llamar para ejecutar acciones  
**StateGraph**: Estructura de flujo de LangGraph para agentes conversacionales  
**Lazy loading**: Carga diferida de componentes solo cuando se necesitan  
**Async/await**: Patrón de programación asíncrona para I/O no bloqueante

---

**Documento generado:** 21 de febrero de 2026  
**Versión del sistema:** 1.0  
**Autor:** Equipo de desarrollo Bot WhatsApp Análisis Táctico  
**Licencia:** Documentación interna del proyecto
