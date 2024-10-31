
# Manual del Programador - Juego de Batalla Pokémon

## 1. Arquitectura del Sistema

### 1.1 Estructura General
El sistema está construido alrededor de la clase principal `PokemonBattle` que gestiona toda la lógica del juego. La arquitectura sigue un patrón de estado que controla el flujo de la batalla.

### 1.2 Componentes Principales
```
PokemonBattle/
├── Clases Principales
│   ├── PokemonBattle (Controlador principal)
│   ├── Pokemon (Modelo de datos)
│   └── Animation (Sistema de animaciones)
├── Estados
│   ├── BattleState.SELECTING_ACTION
│   ├── BattleState.ANIMATING
│   └── BattleState.BATTLE_ENDED
└── Sistemas
    ├── Sistema de Renderizado
    ├── Sistema de Animaciones
    └── Sistema de Entrada
```

## 2. Estructuras de Datos Principales

### 2.1 Estructura Pokémon
```python
Pokemon = {
    "name": str,         # Nombre del Pokémon
    "image": np.array,   # Imagen del Pokémon
    "hp": int,          # Puntos de vida
    "moves": List[Move]  # Lista de movimientos
}

Move = {
    "name": str,        # Nombre del movimiento
    "damage": int,      # Daño (-valor para curación)
    "type": AnimationType # Tipo de animación
}
```

### 2.2 Estados de Batalla
```python
class BattleState:
    SELECTING_ACTION  # Jugador seleccionando movimiento
    ANIMATING        # Animación en proceso
    BATTLE_ENDED     # Batalla terminada
```

### 2.3 Posiciones Globales
```python
# Posiciones predefinidas para Pokémon en batalla
player_pos = (150, 150)  # Posición del Pokémon del jugador
enemy_pos = (650, 150)   # Posición del Pokémon enemigo
```

## 3. Flujos Principales de Código

### 3.1 Loop Principal
```python
while True:
    battle_frame, menu_frame = get_frames()
    cv2.imshow('Pokemon Battle', battle_frame)
    cv2.imshow('Battle Menu', menu_frame)
    key = cv2.waitKey(1) & 0xFF
    handle_key(key)
```

### 3.2 Flujo de Batalla
1. Inicialización
2. Selección de movimiento
3. Ejecución de animación
4. Cálculo de daño
5. Turno del enemigo
6. Verificación de estado

## 4. APIs y Métodos Principales

### 4.1 PokemonBattle
```python
class PokemonBattle:
    def reset_battle(self)
    def execute_move(self)
    def update_battle_state(self)
    def draw(self)
    def handle_input(self, key)
```

### 4.2 Métodos de Renderizado
```python
def draw_background(self, frame)
def draw_menu(self)
def draw_health_bar(self, frame, x, y, width, current_hp, max_hp)
```

### 4.3 Métodos de Animación
```python
def create_animation(self, move, attacker_pos, target_pos)
def start_damage_animation(self, is_player)
def start_health_animation(self, pokemon, new_hp)
def update_health_animation(self)
```

### 4.4 Métodos de Procesamiento de Imagen
```python
def remove_green_background(image):
    """
    Elimina el fondo verde de las imágenes de Pokémon.
    Parámetros:
        image: Imagen PIL con fondo verde
    Retorna:
        Imagen PIL con fondo transparente
    """
```

## 5. Sistema de Animaciones

### 5.1 Tipos de Animación
```python
class AnimationType(Enum):
    NONE = 0
    FIRE = 1       # Efectos de fuego y calor
    ELECTRIC = 2   # Rayos y electricidad
    HEAL = 3       # Efectos curativos
    PHYSICAL = 4   # Ataques físicos
    WATER = 5      # Efectos de agua
    GRASS = 6      # Efectos naturales
    PSYCHIC = 7    # Efectos psíquicos
    ICE = 8        # Efectos de hielo
    DARK = 9       # Efectos oscuros
    STEEL = 10     # Efectos metálicos
    FAIRY = 11     # Efectos de hada
    DRAGON = 12    # Efectos dracónicos
    POISON = 13    # Efectos venenosos
    GROUND = 14    # Efectos terrestres
```

### 5.2 Sistema de Partículas

El sistema de animaciones está basado en partículas, donde cada tipo de ataque tiene sus propias características y comportamientos. Las partículas se generan, mueven y desvanecen según patrones específicos para cada tipo de ataque.

#### 5.2.1 Configuración de Partículas
Cada tipo de animación tiene su propia configuración que define:
- Cantidad de partículas
- Rango de tamaños
- Comportamiento de movimiento
- Paleta de colores
- Efectos especiales (estelas, brillos, etc.)

#### 5.2.2 Estructura de Partícula
Cada partícula en el sistema contiene:
```python
particle = {
    'pos': list,              # Posición actual [x, y]
    'velocity': list,         # Vector de velocidad [vx, vy]
    'size': int,             # Tamaño de la partícula
    'lifetime': float,        # Duración de vida
    'angle': float,          # Ángulo de rotación
    'alpha': int,            # Transparencia
    'color_offset': float,   # Desplazamiento de color
    'oscillation_offset': float, # Desplazamiento de oscilación
    'trail': list           # Lista para efectos de estela
}
```

### 5.3 Control de Animaciones

#### 5.3.1 Inicialización
El sistema inicializa las partículas según el tipo de animación, configurando:
- Cantidad y tamaño según el tipo
- Propiedades específicas del tipo de ataque
- Velocidades y posiciones iniciales
- Efectos especiales requeridos

#### 5.3.2 Cálculo de Velocidad
Las velocidades se calculan considerando:
- Dirección hacia el objetivo
- Dispersión aleatoria controlada
- Velocidad base del tipo de ataque
- Factores de aceleración/desaceleración

### 5.4 Parámetros de Animación

#### 5.4.1 Temporización
- Duración base: 1.5 segundos
- Progress: 0.0 a 1.0 (controla la evolución de la animación)
- Lifetime de partículas: 0.7 a 1.2 segundos (variable)

#### 5.4.2 Espaciales
- Dispersión: Variable según tipo de ataque
- Tamaños: Configurados por tipo
- Velocidades: 12.0 a 15.0 unidades base
- Área de efecto: Determinada por el tipo de ataque

## 6. Gestión de Recursos

### 6.1 Imágenes
- Formato: JPG
- Ubicación: "Juegos/Imagenes/"
- Nomenclatura: pokemon1.jpg, pokemon2.jpg, etc.
- Fondo verde para transparencia

### 6.2 Memoria
- Uso de NumPy para procesamiento de imágenes
- Gestión de frames en memoria
- Limpieza de recursos no utilizados

### 6.3 Dependencias Externas
- PIL (Python Imaging Library)
  - Usado para: Procesamiento de imágenes
  - Clases principales: Image, ImageDraw, ImageFont
- OpenCV (cv2)
  - Usado para: Renderizado y visualización
  - Funciones principales: imshow, waitKey
- NumPy
  - Usado para: Procesamiento de arrays de imágenes
- Enum
  - Usado para: Estados de batalla y tipos de animación

## 7. Guía de Modificación

### 7.1 Añadir Nuevo Pokémon
1. Agregar imagen en formato correcto
2. Definir movimientos en `reset_battle()`
3. Actualizar lista de `available_pokemon`

```python
moves_nuevo_pokemon = [
    {"name": "Movimiento1", "damage": 20, "type": AnimationType.PHYSICAL},
    {"name": "Movimiento2", "damage": 25, "type": AnimationType.FIRE},
    {"name": "Movimiento3", "damage": 22, "type": AnimationType.WATER},
    {"name": "Movimiento4", "damage": -20, "type": AnimationType.HEAL}
]

available_pokemon.append({
    "name": "NuevoPokemon",
    "image": "Juegos/Imagenes/pokemon5.jpg",
    "hp": 100,
    "moves": moves_nuevo_pokemon
})
```

### 7.2 Añadir Nuevo Tipo de Animación
1. Definir nuevo tipo en `AnimationType`
2. Implementar lógica de renderizado
3. Actualizar `create_animation()`

### 7.3 Gestión de Estado Global
```python
# Variable global del juego
_pokemon_battle = None  # Instancia única de PokemonBattle

def get_battle_instance():
    """
    Patrón Singleton para acceder a la instancia de batalla
    Returns:
        PokemonBattle: Instancia única del juego
    """
    global _pokemon_battle
    if _pokemon_battle is None:
        _pokemon_battle = PokemonBattle()
    return _pokemon_battle
```

## 8. Debugging

### 8.1 Puntos de Control Principales
```python
def debug_state(self):
    print(f"Battle State: {self.battle_state}")
    print(f"Pokemon 1 HP: {self.pokemon1.current_hp}")
    print(f"Pokemon 2 HP: {self.pokemon2.current_hp}")
    print(f"Current Animation: {self.current_animation}")
```

### 8.2 Errores Comunes
1. Problemas de carga de imágenes
   - Verificar rutas
   - Comprobar formato
2. Errores de animación
   - Revisar temporizadores
   - Verificar posiciones
3. Problemas de rendimiento
   - Profiling de operaciones costosas
   - Optimización de renderizado

### 8.3 Logging y Monitoreo
```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger('pokemon_battle')

def log_battle_state(self):
    """
    Registra el estado actual de la batalla
    """
    logger.debug(f"Battle State: {self.battle_state}")
    logger.debug(f"Animations running: {len(self.active_animations)}")
    logger.debug(f"Current move: {self.current_move}")
```

## 9. Futuras Mejoras

### 9.1 Mejoras Propuestas
1. Sistema de tipos de Pokémon
2. Efectividad de movimientos
3. Efectos de estado
4. Multiplayer local
5. Sistema de guardado

### 9.2 Refactorizaciones Sugeridas
1. Separación de lógica de renderizado
2. Sistema de eventos
3. Gestor de recursos centralizado
4. Sistema de configuración externo

### 9.3 Integración con Sistemas Externos
1. Sistema de guardado en base de datos
2. Modo multijugador en red
3. Sistema de repeticiones
4. Integración con API de estadísticas
5. Sistema de logros

## 10. Control de Entrada

### 10.1 Sistema de Manejo de Teclas
```python
def handle_input(self, key):
    """
    Procesa la entrada del usuario
    Parámetros:
        key: Código de tecla OpenCV
    """
    # Mapeo de teclas
    KEY_UP = 0xFF
    KEY_DOWN = 0xFF
    KEY_ENTER = 13
    KEY_ESC = 27
```

### 10.2 Estados de Input
- MENU_NAVIGATION: Navegación por menú
- MOVE_SELECTION: Selección de movimiento
- BATTLE_ANIMATION: Input bloqueado durante animaciones

## 11. Gestión de Ventanas

### 11.1 Configuración de Ventanas OpenCV
```python
def setup_windows():
    """
    Configura las ventanas de OpenCV
    """
    cv2.namedWindow('Pokemon Battle', cv2.WINDOW_NORMAL)
    cv2.namedWindow('Battle Menu', cv2.WINDOW_NORMAL)
    cv2.resizeWindow('Pokemon Battle', 800, 600)
    cv2.resizeWindow('Battle Menu', 400, 200)
```

### 11.2 Limpieza de Recursos
```python
def cleanup():
    """
    Limpia recursos y cierra ventanas
    """
    cv2.destroyAllWindows()
    # Limpieza de caché y recursos
```