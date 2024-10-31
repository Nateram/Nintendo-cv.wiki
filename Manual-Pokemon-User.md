# Manual de Usuario - Juego de Batalla Pokémon

## 1. Introducción
Este juego es un simulador de batallas Pokémon por turnos donde dos Pokémon se enfrentan en combate. El juego presenta una interfaz gráfica que muestra a los Pokémon, sus barras de vida y un menú de movimientos. Los Pokémon disponibles son:
- Ceruledge
- Zeraora
- Gengar
- MissingNo
- Agumon
- Shadow
- Gallade
- Eelektross
- Zoroark
- Luxray
- Froslass
- Sceptile
- Gardevoir
- Haxorus
- Chandelure
- Volcarona
- Metagross
- Noivern
- Aegislash
- Mimikyu

### 1.1 Características principales
- Sistema de batalla por turnos
- Animaciones de ataques y efectos visuales
- Sistema de tipos de movimientos
- Interfaz gráfica intuitiva
- Mecánicas de curación y daño

## 2. Materiales

### 2.1 Requerimientos de hardware
- Procesador: 1.6 GHz o superior
- Memoria RAM: 2GB mínimo
- Espacio en disco: 100MB libre
- Tarjeta gráfica: Compatible con OpenGL 2.0

### 2.2 Requerimientos de software
- Sistema operativo: Windows 7/10/11, macOS 10.12+, o Linux
- Python 3.7 o superior
- Bibliotecas Python requeridas:
  - OpenCV (cv2) versión 4.0+
  - NumPy versión 1.19+
  - Random (incluido en Python)
  - Time (incluido en Python)
  - Math (incluido en Python)

### 2.3 Archivos necesarios
- Script principal del juego
- Carpeta "Juegos/Imagenes/" con imágenes de todos los Pokémon disponibles
  - Nota: Las imágenes deben tener fondo verde (RGB: 0, 255, 0) para permitir la transparencia
  - El sistema utiliza una función específica que elimina este tono de verde para crear transparencia en los sprites

### 2.4 Sistema de Tipos
El juego incluye los siguientes tipos de movimientos:
- PHYSICAL: Movimientos físicos básicos
- FIRE: Movimientos de tipo fuego
- WATER: Movimientos de tipo agua
- ELECTRIC: Movimientos eléctricos
- GROUND: Movimientos de tipo tierra
- STEEL: Movimientos de tipo acero
- DARK: Movimientos siniestros
- POISON: Movimientos venenosos
- PSYCHIC: Movimientos psíquicos
- HEAL: Movimientos curativos
- ICE: Movimientos de hielo
- DRAGON: Movimientos tipo dragón
- FAIRY: Movimientos de tipo hada
- GRASS: Movimientos de tipo planta

## 3. Manual de uso

### 3.1 Instalación
1. Instalar Python desde python.org
2. Instalar las bibliotecas requeridas usando pip:
   ```
   pip install opencv-python numpy
   ```
3. Colocar las imágenes en la carpeta correcta
4. Ejecutar el script principal

### 3.2 Controles básicos
- **W** o **↑**: Mover selección hacia arriba
- **S** o **↓**: Mover selección hacia abajo
- **A** o **←**: Mover selección hacia la izquierda
- **D** o **→**: Mover selección hacia la derecha
- **Espacio** o **Enter**: Confirmar selección
- **R**: Reiniciar batalla
- **Esc**: Salir del juego

### 3.3 Interfaz del juego
1. **Ventana principal**:
   - Área superior: Campo de batalla
   - Área inferior: Mensajes de batalla
   - Lateral: Barras de vida

2. **Ventana de menú**:
   - Cuadrícula 2x2 de movimientos
   - Códigos de color por tipo de movimiento
   - Información de daño/curación

### 3.4 Mecánicas del juego
1. **Inicio de batalla**:
   - Al comenzar, se seleccionan automáticamente dos Pokémon aleatorios
   - Cada Pokémon comienza con 100 HP

2. **Sistema de turnos**:
   - El jugador siempre realiza el primer movimiento
   - Después del turno del jugador, el enemigo realiza su movimiento automáticamente

3. **Movimientos**:
   - Cada Pokémon tiene 4 movimientos diferentes
   - Los movimientos pueden ser:
     - Ataques (causan daño)
     - Curaciones (restauran HP)
   - Los movimientos están codificados por colores según su tipo

4. **Elementos visuales**:
   - Barra de vida:
     - Verde: HP > 50%
     - Amarillo: 20% < HP ≤ 50%
     - Rojo: HP ≤ 20%
   - Efectos visuales:
     - Flash rojo al recibir daño
     - Animaciones de movimientos
     - Mensajes de batalla

### 3.5 Movimientos por Pokémon

#### Ceruledge
- Terremoto (28 DMG) - GROUND
- Espada Santa (25 DMG) - STEEL
- Pulso Umbrio (22 DMG) - DARK
- Nitrocarga (20 DMG) - FIRE

#### Zeraora
- Ataque Arena (20 DMG) - GROUND
- Plasma Feroz (24 DMG) - ELECTRIC
- Velocidad Extrema (18 DMG) - PHYSICAL
- Hiperpocion (-25 HP, cura) - HEAL

#### Gengar
- Bola Sombra (23 DMG) - DARK
- Bomba Lodo (25 DMG) - POISON
- Psiquico (25 DMG) - PSYCHIC
- Maldicion (-22 HP, cura) - HEAL

#### MissingNo
- Error Fatal (30 DMG) - PSYCHIC
- Corrupcion (25 DMG) - DARK
- Terremoto (28 DMG) - GROUND
- Bug (-30 HP, cura) - HEAL

#### Agumon
- Llama Bebe (18 DMG) - FIRE
- Golpe Veneno (22 DMG) - POISON
- Aliento Dragon (22 DMG) - DRAGON
- Evolucion (-28 HP, cura) - HEAL

#### Shadow
- Pulso Oscuro (28 DMG) - DARK
- Rayo Hielo (25 DMG) - ICE
- Bomba Lodo (24 DMG) - POISON
- Aura Oscura (-24 HP, cura) - HEAL

#### Gallade
- Psico-corte (24 DMG) - PSYCHIC
- Cabeza Metal (20 DMG) - STEEL
- Terremoto (28 DMG) - GROUND
- Recuperacion (-25 HP, cura) - HEAL

#### Eelektross
- Trueno (25 DMG) - ELECTRIC
- Cola Ferrea (20 DMG) - STEEL
- Ataque Arena (18 DMG) - GROUND
- Descanso (-25 HP, cura) - HEAL

#### Zoroark
- Pulso Umbrio (24 DMG) - DARK
- Lanzamugre (20 DMG) - POISON
- Psiquico (21 DMG) - PSYCHIC
- Ilusion (-22 HP, cura) - HEAL

#### Luxray
- Colmillo Rayo (22 DMG) - ELECTRIC
- Golpe Veneno (20 DMG) - POISON
- Brillo Magico (24 DMG) - FAIRY
- Descanso (-23 HP, cura) - HEAL

#### Froslass
- Ventisca (25 DMG) - ICE
- Beso Drenaje (22 DMG) - FAIRY
- Cola Dragon (20 DMG) - DRAGON
- Nieve Curativa (-24 HP, cura) - HEAL

#### Sceptile
- Tormenta Floral (26 DMG) - GRASS
- Garra Metal (24 DMG) - STEEL
- Meteoro Dragon (28 DMG) - DRAGON
- Sintesis (-25 HP, cura) - HEAL

#### Gardevoir
- Psiquico (28 DMG) - PSYCHIC
- Luz Lunar (22 DMG) - FAIRY
- Voz Cautivadora (24 DMG) - FAIRY
- Paz Mental (-26 HP, cura) - HEAL

#### Haxorus
- Garra Dragon (27 DMG) - DRAGON
- Guillotina (30 DMG) - STEEL
- Pulso Dragon (25 DMG) - DRAGON
- Danza Dragon (-23 HP, cura) - HEAL

#### Chandelure
- Fuego Fatuo (24 DMG) - FIRE
- Fuerza Lunar (23 DMG) - FAIRY
- Llamarada (28 DMG) - FIRE
- Absorber (-22 HP, cura) - HEAL

#### Volcarona
- Danza Llama (26 DMG) - FIRE
- Garra Metal (22 DMG) - STEEL
- Vendaval (24 DMG) - DRAGON
- Escudo Polen (-25 HP, cura) - HEAL

#### Metagross
- Puño Meteoro (28 DMG) - STEEL
- Cabeza Hierro (25 DMG) - STEEL
- Garra Dragon (24 DMG) - DRAGON
- Agilidad (-24 HP, cura) - HEAL

#### Noivern
- Estruendo (25 DMG) - DRAGON
- Pulso Dragon (26 DMG) - DRAGON
- Bomba Magica (22 DMG) - FAIRY
- Supersonica (-23 HP, cura) - HEAL

#### Aegislash
- Espada Santa (27 DMG) - STEEL
- Filo Real (23 DMG) - STEEL
- Golpe Real (25 DMG) - STEEL
- Escudo Real (-24 HP, cura) - HEAL

#### Mimikyu
- Garra Umbria (24 DMG) - DARK
- Juego Sucio (22 DMG) - DARK
- Brillo Magico (25 DMG) - FAIRY
- Disfraz (-26 HP, cura) - HEAL


### 3.6 Sistema de Transparencia
El juego utiliza un sistema de transparencia basado en el color verde para los sprites de los Pokémon:
- Las imágenes deben tener un fondo verde específico (RGB: 0, 255, 0)
- El sistema detecta automáticamente este color verde y lo convierte en transparente
- Esto permite que los Pokémon se muestren correctamente sobre el fondo de batalla
- La transparencia se aplica en tiempo real durante el renderizado

Consideraciones para las imágenes:
- Usar exactamente el tono de verde especificado (RGB: 0, 255, 0)
- Evitar usar este tono de verde en los sprites de los Pokémon
- Mantener bordes limpios para mejor resultado
- Asegurar que la imagen tenga buena calidad para evitar artefactos

## 4. Resolución de problemas

### 4.1 Problemas comunes y soluciones
1. **El juego no inicia**:
   - Verificar que Python está instalado correctamente
   - Comprobar que todas las bibliotecas están instaladas
   - Verificar que las imágenes están en la ubicación correcta

2. **Errores de visualización**:
   - Actualizar los drivers de la tarjeta gráfica
   - Verificar la resolución mínima requerida (800x600)
   - Reiniciar el juego

3. **Problemas de rendimiento**:
   - Cerrar aplicaciones en segundo plano
   - Verificar los requisitos mínimos del sistema
   - Actualizar las bibliotecas de Python

### 4.2 Contacto y soporte
Si encuentras algún error o tienes sugerencias, puedes:
- Reportar problemas en el repositorio del proyecto
- Contactar al equipo de desarrollo
- Consultar la documentación en línea

## 5. Consejos y estrategias
1. **Gestión de HP**:
   - Utiliza movimientos de curación cuando tu HP esté por debajo del 50%
   - Considera el daño que puede hacer el enemigo en su turno

2. **Selección de movimientos**:
   - Los movimientos más fuertes suelen ser más efectivos al inicio
   - Guarda las curaciones para momentos críticos
   - Observa los patrones del enemigo

3. **Estrategia general**:
   - Mantén un balance entre ataque y defensa
   - Anticipa los movimientos del oponente
   - Utiliza las curaciones de manera estratégica