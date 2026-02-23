# 📊 Análisis Táctico - AC Milan vs FC Barcelona (0-1)
## Partit Amistós Gira 2023-2024

---

## 🎯 Resumen Ejecutivo

Este documento presenta un análisis táctico completo basado en datos de tracking del partido amistoso entre AC Milan y FC Barcelona. Se han implementado 17 métricas tácticas avanzadas que permiten evaluar el rendimiento de ambos equipos en diferentes aspectos del juego.

---

## 📈 Métricas Implementadas

### 1. **Altura Media Defensiva**
Mide la posición vertical promedio de los 4 defensores más retrasados.

**Interpretación:**
- < 25m: Bloque muy bajo
- 25-35m: Bloque medio
- 35-45m: Línea alta
- > 45m: Pressing ultra alto

### 2. **Intensidad de Pressing**
Número de jugadores presionando al portador del balón rival.

**Clasificación:**
- 0-2 jugadores: Pressing bajo
- 3-4 jugadores: Pressing moderado
- 5+ jugadores: Pressing alto

### 3. **Compactación del Equipo**
Distancia promedio entre jugadores del mismo equipo.

**Interpretación:**
- < 15m: Muy compacto
- 15-20m: Compacto
- 20-25m: Normal
- > 25m: Disperso

### 4. **Momentos de High Pressing**
Porcentaje de tiempo con pressing colectivo en campo rival.

**Niveles:**
- < 15%: Pressing bajo
- 15-25%: Pressing moderado
- 25-35%: Pressing alto
- > 35%: Pressing muy alto

### 5. **Amplitud Ofensiva**
Uso del ancho del campo en fase ofensiva.

**Clasificación:**
- < 30m: Juego estrecho
- 30-40m: Amplitud normal
- 40-50m: Juego ancho
- > 50m: Máxima amplitud

### 6. **Espacio Controlado (Voronoi)**
Territorio dominado por cada equipo mediante diagramas de Voronoi.

**Interpretación:**
- < 1500 m²: Espacio reducido
- 1500-2000 m²: Espacio normal
- > 2000 m²: Espacio amplio

### 7. **Posesiones del Balón**
Porcentaje de control del balón por equipo.

**Clasificación:**
- < 45%: Dominio rival
- 45-55%: Equilibrado
- 55-65%: Dominio claro
- > 65%: Dominio total

### 8. **Velocidad de Transiciones**
Rapidez en cambios de posesión (ataque-defensa).

**Niveles:**
- < 10 km/h: Juego conservador
- 10-15 km/h: Juego equilibrado
- 15-20 km/h: Juego dinámico
- > 20 km/h: Juego muy vertical

### 9. **Profundidad Ofensiva**
Qué tan adelantado juega el equipo en fase ofensiva.

**Interpretación:**
- < 40m: Juego conservador
- 40-50m: Juego equilibrado
- 50-60m: Juego vertical
- > 60m: Juego muy vertical

### 10. **Centroide del Equipo**
Centro de masa del equipo (posición promedio).

**Clasificación:**
- < 35m: En su campo
- 35-52.5m: Zona media
- > 52.5m: Campo rival

### 11. **Sincronización del Equipo**
Coordinación en movimientos colectivos.

**Niveles:**
- < 70%: Sincronización baja
- 70-80%: Sincronización normal
- 80-90%: Buena sincronización
- > 90%: Excelente sincronización

### 12. **Control de Zonas del Campo**
Tiempo que cada equipo pasa en cada tercio del campo.

**Tercios:**
- Defensivo (0-35m)
- Medio (35-70m)
- Ofensivo (70-105m)

### 13. **Duelos por el Balón**
Disputas intensas entre jugadores de equipos contrarios.

**Criterio:**
- Distancia < 2m entre jugadores rivales
- Intensidad del duelo

### 14. **Cambios de Orientación**
Cambios de banda en el juego (movimiento del balón > 30m en eje Y).

**Métricas:**
- Número de cambios
- Tiempo medio de ejecución
- Distancia media del cambio

### 15. **Repliegues Defensivos**
Análisis de repliegues tras pérdida de posesión, diferenciado por altura de bloque.

**Clasificación por altura:**

#### **Bloque Alto** (campo contrario)
- Jugador más atrasado (sin portero) > 52.5m
- Métricas: Compactación media y velocidad media

#### **Bloque Medio** (zona central)
- Jugador más atrasado entre 26.25m - 52.5m
- Métricas: Compactación media y velocidad media

#### **Bloque Bajo** (campo propio)
- Jugador más atrasado < 26.25m
- Métricas: Compactación media y velocidad media

**Interpretación de compactación:**
- < 20m: Muy compacto
- 20-30m: Compacto
- 30-40m: Normal
- > 40m: Disperso

### 16. **Timeline de Eventos Tácticos**
Eventos detectados automáticamente con timestamps:
- High Pressing con recuperación
- Transiciones rápidas
- Duelos intensos

### 17. **Exportación XML**
Formato compatible con software de análisis de video.

---

## 🔍 Resultados Destacados

### **Cambios de Orientación**

**AC Milan:**
- Total: X cambios
- Tiempo medio: X.XX segundos
- Distancia media: XX.X metros

**FC Barcelona:**
- Total: X cambios
- Tiempo medio: X.XX segundos
- Distancia media: XX.X metros

### **Repliegues Defensivos**

**AC Milan:**

**BLOQUE ALTO (campo contrario):**
- Compactación media: 29.5m (Compacto)
- Velocidad media: 9.0 km/h

**BLOQUE MEDIO (zona central):**
- Compactación media: 31.6m (Normal)
- Velocidad media: 9.5 km/h

**BLOQUE BAJO (campo propio):**
- Compactación media: 25.9m (Compacto)
- Velocidad media: 12.9 km/h

**FC Barcelona:**

**BLOQUE ALTO (campo contrario):**
- Compactación media: 29.8m (Compacto)
- Velocidad media: 10.2 km/h

**BLOQUE MEDIO (zona central):**
- Compactación media: 38.6m (Normal)
- Velocidad media: 10.6 km/h

**BLOQUE BAJO (campo propio):**
- Compactación media: 25.1m (Compacto)
- Velocidad media: 18.2 km/h

---

## 💡 Insights Tácticos

### **AC Milan**
- Mantiene compactación similar en bloques alto y bajo (~26-30m)
- Velocidad de repliegue moderada en bloques alto y medio
- Incrementa velocidad significativamente en repliegue bajo (12.9 km/h)

### **FC Barcelona**
- Bloque medio más disperso (38.6m) comparado con otros bloques
- Compactación excelente en bloque bajo (25.1m)
- Velocidad de repliegue muy alta en bloque bajo (18.2 km/h)
- Mayor rapidez en repliegues defensivos profundos

---

## 🛠️ Tecnología Utilizada

- **Kloppy**: Librería de Python para análisis de datos de tracking
- **Formato EPTS**: Estándar FIFA para datos de tracking
- **Análisis Voronoi**: Para cálculo de espacio controlado
- **Clustering**: Para detección de patrones tácticos
- **XML Export**: Compatible con software de análisis de video

---

## 📁 Archivos Generados

1. **tracking_data_F.ipynb**: Notebook principal con todas las métricas
2. **extract_pattern_xml.ipynb**: Extracción de eventos del XML
3. **analisis_tactico_completo.ipynb**: Respuestas a 44 preguntas tácticas
4. **eventos_detectados.xml**: Timeline de eventos exportado

---

## 🎓 Metodología

Todos los análisis se basan en:
- Datos de tracking a 25 fps
- Coordenadas normalizadas (0-1) convertidas a metros
- Campo de 105m x 68m
- Filtrado de valores NaN para mayor precisión
- Ventanas temporales adaptativas según la métrica

---

## 📊 Aplicaciones

Este análisis permite:
- Evaluar rendimiento táctico de equipos
- Identificar patrones de juego
- Comparar estilos tácticos
- Detectar fortalezas y debilidades
- Preparar estrategias para próximos partidos
- Sincronizar análisis con video
