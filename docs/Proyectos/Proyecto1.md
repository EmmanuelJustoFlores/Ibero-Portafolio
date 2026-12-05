# Proyecto 1: KickOff - Vehículo Controlado por Bluetooth (Fútbol RC)

**Asignatura:** Introducción a la Mecatrónica

**Autores:** Emmanuel Justo Flores -208048, Romina Velarde Mata -207345

**Fecha:** Octubre 2026

## 1. Contexto y Objetivo del Proyecto

El objetivo principal de este proyecto es diseñar, construir y programar desde cero un vehículo a control remoto operado mediante comunicación Bluetooth a través de un dispositivo móvil (Android). Este proyecto representa la integración culminante de los conocimientos adquiridos durante el curso: electrónica básica, uso de microcontroladores (ESP32), control de actuadores mecánicos (motores DC con Puente H), sistemas de potencia y diseño mecánico asistido por computadora (CAD).

El desarrollo tiene como meta final la participación del vehículo en un torneo competitivo de **fútbol RC 1v1**, sirviendo como introducción práctica a la robótica móvil, la resolución de problemas en tiempo real y el trabajo en equipo bajo estrictas restricciones de diseño.

## 2. Diseño Mecánico y Manufactura 3D (SolidWorks y Cura)

Para cumplir con las regulaciones de la competencia, el chasis del vehículo no fue un ensamble genérico, sino que fue diseñado a la medida utilizando SolidWorks y preparado para manufactura aditiva (impresión 3D) integrando un concepto de diseño robusto tipo "carcasa".

* **Restricción de Huella:** El diseño se acotó meticulosamente para no superar las dimensiones máximas de $20 \times 20\text{ cm}$, garantizando agilidad y maniobrabilidad en la cancha de fútbol.

* **Modelado del Chasis Principal (Parachoques y Habitáculo):** Se diseñó una base envolvente (*PI3_Chasis*) que protege la integridad del robot. Destaca un frente con cortes angulares a modo de "defensa" o parachoques para soportar colisiones con el balón y otros robots. Internamente, cuenta con un amplio habitáculo central estructurado específicamente para albergar de forma segura el *Power Bank* y la electrónica (ESP32 y Puente H), evitando cables expuestos.

* **Tapa Superior y Personalización:** La pieza superior (*PI3_Parte arriba*) funciona como el techo del vehículo, cerrando el compartimento y protegiendo el hardware. Esta cubierta provee una superficie totalmente plana y horizontal que cumple dos propósitos: alojar la identidad visual del equipo (arte gráfico y el banderín de "Miranda's Team") y garantizar el espacio mínimo despejado de $6 \times 6\text{ cm}$ requerido para la futura colocación de un marcador fiducial ArUco (visión por computadora).

### Archivos de Fabricación 3D (Descargas)

Descarga los modelos originales en formato STL listos para imprimir:

* [📥 Descargar diseño del Chasis (.STL)](../recursos/imgs/Chasis_2.STL)

* [📥 Descargar diseño de la Parte Superior (.STL)](../recursos/imgs/Parte%20arriba_2.STL)

## 3. Control Inalámbrico y Aplicación Móvil

Para la interfaz de usuario y el envío de comandos hacia el microcontrolador, se utilizó un dispositivo Android corriendo la aplicación **Arduino Bluetooth Control**.

Esta aplicación permite emparejar el teléfono directamente con el módulo Bluetooth Classic del ESP32 y configurar botones en un mando virtual (*gamepad*). Al presionar o soltar los botones, la app envía los caracteres predefinidos en nuestro protocolo hacia el vehículo sin latencia perceptible.

## 4. Arquitectura de Hardware y Asignación de Pines

Para garantizar la máxima estabilidad del sistema y evitar conflictos de arranque (*Wrong boot mode*), se seleccionaron salidas puras libres de restricciones (*strapping pins*) para controlar el **Driver TB6612FNG**.

### 4.1. Diagrama de Conexiones (Esquemático Físico)

```text
[ Batería LiPo 7.6V ]
     (+) ────> [ Interruptor ] ────> (VM)  Driver TB6612FNG [Fuerza Motores]
     (-) ─────────────────┬────────> (GND) Driver TB6612FNG
                          │
[ ESP32 DevKit V1 ]       │ (Tierra Común)
     (GND) <──────────────┘
     (3.3V) ───────────────────────> (VCC) Driver TB6612FNG [Lógica]
     (Pin 23) ─────────────────────> (STBY) Activa el driver
     (Pin 22) ─────────────────────> (PWMA) PWM Motor Izquierdo
     (Pin 21) ─────────────────────> (AIN1) Dir. Izquierda 1
     (Pin 19) ─────────────────────> (AIN2) Dir. Izquierda 2
     (Pin 18) ─────────────────────> (PWMB) PWM Motor Derecho
     (Pin 27) ─────────────────────> (BIN1) Dir. Derecha 1
     (Pin 26) ─────────────────────> (BIN2) Dir. Derecha 2

[ Driver TB6612FNG (Salidas de Potencia) ]
     (AO1, AO2) ───────────────────> [ Motor TT Izquierdo ]
     (BO1, BO2) ───────────────────> [ Motor TT Derecho ]
```

### 4.2. Tabla de Asignación

| Pin ESP32 | Pin Driver TB6612 | Función Principal | Justificación Técnica | 
| ----- | ----- | ----- | ----- | 
| **GPIO 23** | **STBY** | Habilitación del driver | Despierta el circuito lógico. Si está en `LOW`, los motores se desconectan. | 
| **GPIO 22** | **PWMA** | Velocidad Motor Izquierdo | Soporta modulación por ancho de pulso (PWM) pura. | 
| **GPIO 21** | **AIN1** | Dirección Izquierda 1 | Salida digital segura, sin interferencia en la memoria flash. | 
| **GPIO 19** | **AIN2** | Dirección Izquierda 2 | Salida digital segura, libre de *strapping pins*. | 
| **GPIO 18** | **PWMB** | Velocidad Motor Derecho | Soporta modulación por ancho de pulso (PWM) pura. | 
| **GPIO 27** | **BIN1** | Dirección Derecha 1 | Salida digital segura. | 
| **GPIO 26** | **BIN2** | Dirección Derecha 2 | Salida digital segura. | 

## 5. Alimentación y Seguridad Eléctrica

El sistema maneja dos flujos de energía totalmente independientes para proteger el "cerebro" (ESP32) del "músculo" (Motores):

1. **Circuito de Potencia (Batería LiPo 7.6V):** La batería Tattu de 450 mAh se conecta exclusivamente al pin **VM** (Voltage Motor) del puente H a través de un **interruptor físico (Switch)**. Esto permite cortar la fuerza motriz de los motores de inmediato en caso de emergencia sin apagar el microcontrolador.

2. **Circuito Lógico:** El ESP32 se alimenta independientemente (ej. vía USB o Power Bank), y provee **3.3V** al pin **VCC** del driver para que sus compuertas lógicas operen correctamente.

3. **Tierra Común (GND):** Es obligatorio unir físicamente la masa de la batería, del driver y del ESP32 para que las señales digitales de control tengan una referencia eléctrica estable y el ruido de los motores no reinicie el microcontrolador.

!!! warning "Precauciones Críticas con la Batería LiPo"
    Las baterías de polímero de litio son altamente volátiles y requieren un manejo riguroso:
    * **Peligros:** Un cortocircuito, perforación o exposición a altas temperaturas puede provocar fuego incontrolable.
    * **Sobredescarga:** Nunca permitir que el voltaje baje de los 6.8V en total (3.4V por celda). Descargarla en exceso provoca el "efecto globo" (hinchazón) y la destruye químicamente, volviéndola un riesgo de incendio.
    * **Carga Segura (Cargador B3):** Solo debe cargarse utilizando el puerto de balanceo en un cargador dedicado (como el B3 Compact 20W). La batería está lista para usarse **únicamente cuando todos los LEDs (Cell 1 y Cell 2) cambian a color VERDE fijo**. *Jamás se debe dejar cargando sin supervisión.*

## 6. Lógica de Control (Cero Bloqueos y Failsafe)

El programa fue estructurado bajo la filosofía de **cero bloqueos**. El microcontrolador nunca se queda esperando con funciones como `delay()`. En cada iteración del bucle principal (`loop`), el sistema realiza las siguientes tareas de forma ultra-rápida:

1. **Lectura Bluetooth No Bloqueante:** Se revisa si hay datos disponibles. De ser así, se leen mediante `readStringUntil('\n')`, se sanean con `.trim()` para eliminar retornos de carro, y se interpretan al instante.

2. **Mapeo y Matemática de Movimiento:** Un switch case traduce caracteres (`F`, `B`, `L`, `R`, etc.) en configuraciones de pines `IN1`/`IN2`. Para las curvas (`G`, `H`, `I`, `J`), la llanta interna gira a $v/4$ y la externa a la velocidad total, logrando giros pivotados suaves.

3. **Seguridad (Failsafe Automático):** El código detecta el envío continuo de la app. Si la comunicación falla o pasan más de **600 milisegundos** sin recibir una orden nueva, el vehículo activa automáticamente la función de detención total por seguridad.

## 7. Ensamblaje Físico del Vehículo

Durante la fase de construcción, se integró toda la electrónica en una protoboard para facilitar las pruebas, acomodando cuidadosamente el cableado hacia el puente H y el microcontrolador. Posteriormente, el circuito se montó sobre el chasis ligero diseñado para la competencia, garantizando la visibilidad del marcador ArUco en la tapa superior.

## 8. Reporte de Fallas y Problemas de Conexión

Durante el ensamblaje y las pruebas de hardware, nos enfrentamos a diversos retos técnicos en el cableado que fueron diagnosticados y resueltos:

* **Falla 1: Motores sin respuesta a pesar de recibir comandos Bluetooth.**
  * **Síntoma:** La aplicación indicaba que el comando se enviaba y el ESP32 lo procesaba (visible en el monitor serial), pero los motores no giraban.
  * **Solución:** Se descubrió que faltaba establecer la **tierra común (GND)** entre la placa ESP32, el driver TB6612FNG y la batería LiPo. Al conectar todos los GND mediante un jumper en la protoboard, el driver pudo interpretar correctamente las señales lógicas de 3.3V.

* **Falla 2: Movimiento errático o falso contacto en el puente H.**
  * **Síntoma:** Al acelerar, de repente un motor se detenía o el carro giraba sobre su propio eje sin motivo aparente.
  * **Solución:** El exceso de cables Dupont (jumpers) en la protoboard generó falsos contactos debido a la vibración de los motores. Se solucionó revisando y empujando firmemente cada conexión (especialmente los pines PWM y de dirección) y organizando el cableado para evitar tirones al avanzar.

* **Falla 3: Inversión de giro (El carro avanzaba hacia atrás al presionar "Adelante").**
  * **Síntoma:** La lógica del código estaba correcta, pero el carro retrocedía en lugar de avanzar rectilíneamente.
  * **Solución:** Los cables de salida de los motores TT (`AO1`/`AO2` y `BO1`/`BO2`) estaban invertidos físicamente. Se invirtió la polaridad de los cables directamente en las borneras de salida del puente H, alineando el comportamiento físico con la matemática del código.

## 9. Demostraciones en Video

A continuación se presentan los videos del vehículo en funcionamiento, tanto en las pruebas individuales de movilidad como durante el entorno de la competencia final:

* **Prueba de Movilidad (Individual):**
  * **Descripción:** Demostración de los movimientos direccionales, respuesta a los comandos Bluetooth y autonomía de movimiento en pista abierta.

<video src="https://github.com/user-attachments/assets/4f9bdf51-f607-4962-baed-b36940e11052" controls="controls" style="max-width: 100%; height: auto;">
</video>

* **Competencia de Fútbol RC (Prueba en Equipo):**
  * **Descripción:** Participación del vehículo "Miranda's Team" en la cancha de competencia enfrentando a otros equipos en el torneo de la clase.

<video src="https://github.com/user-attachments/assets/6621abef-f92f-40b9-8621-cc9160d76684" controls="controls" style="max-width: 100%; height: auto;">
</video>

## 10. Conclusión

El **Proyecto 1: KickOff** representó un desafío integral que logró unificar la teoría electrónica, la programación de microcontroladores y el diseño mecánico en un producto físico y funcional. Implementar una arquitectura de software sin bloqueos (evitando el uso de `delay()`) fue fundamental para lograr un control remoto responsivo, en tiempo real y libre de latencia.

Adicionalmente, el manejo directo del puente H TB6612FNG y la modulación PWM nos permitió comprender a fondo cómo se traduce el voltaje en torque y velocidad. Por último, la implementación estricta de medidas de seguridad —como el *failsafe* en el código y el switch físico para la agresiva batería LiPo— garantizó un entorno de pruebas seguro. El vehículo demostró ser mecánicamente sólido y electrónicamente estable para la competencia.

## 11. Código Fuente Completo (`FutbolRC_v3.ino`)

```cpp
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

// --- Configuración de Pines TB6612FNG (Pines seguros) ---
const int STBY = 23;
const int PWMA = 22; // Canal PWM 0
const int AIN1 = 21;
const int AIN2 = 19;
const int PWMB = 18; // Canal PWM 1
const int BIN1 = 27;
const int BIN2 = 26;

// --- Variables de Control Lógico ---
int valVelocidad = 255; 
char movimiento = 'S';
unsigned long ultimaOrden = 0;
bool envioContinuo = false;

void setup() {
  Serial.begin(115200);
  
  // Configuración de pines de dirección
  pinMode(STBY, OUTPUT);
  pinMode(AIN1, OUTPUT); pinMode(AIN2, OUTPUT);
  pinMode(BIN1, OUTPUT); pinMode(BIN2, OUTPUT);
  
  // Configuración de los canales PWM (5kHz, 8 bits de resolución: 0-255)
  ledcSetup(0, 5000, 8); ledcAttachPin(PWMA, 0);
  ledcSetup(1, 5000, 8); ledcAttachPin(PWMB, 1);
  
  // Arranque seguro: Motores detenidos antes de despertar el driver
  detener();
  digitalWrite(STBY, HIGH);
  
  // Inicialización del Bluetooth (Nombre visible en la app de Android)
  SerialBT.begin("ESP32_FutbolRC");
  SerialBT.setTimeout(10); // Timeout ultra corto para evitar bloqueos
  Serial.println("Bluetooth Listo. Esperando conexion desde Arduino Bluetooth Control...");
}

void loop() {
  // 1. Lectura Inalámbrica sin bloqueos
  if (SerialBT.available()) {
    String comando = SerialBT.readStringUntil('\n');
    comando.trim(); // Limpia caracteres invisibles \r
    if(comando.length() > 0) {
      procesarComando(comando[0]);
    }
  }
  
  // 2. Protocolo de Seguridad (Failsafe)
  if (envioContinuo && (millis() - ultimaOrden > 600)) {
    detener();
    envioContinuo = false;
    movimiento = 'S';
    Serial.println("Failsafe activado: Conexion perdida o boton soltado. Motores detenidos.");
  }
}

void procesarComando(char cmd) {
  cmd = toupper(cmd);
  ultimaOrden = millis();
  envioContinuo = true; // Activa el monitoreo de tiempo límite
  
  // Ajuste de velocidades mediante números
  if (cmd >= '0' && cmd <= '9') {
    valVelocidad = (cmd == '9') ? 255 : (cmd - '0') * 25;
    aplicarMovimiento(); 
    return;
  }
  if (cmd == 'Q') { valVelocidad = 255; aplicarMovimiento(); return; }
  
  // Comandos de Dirección y Movimiento
  if (cmd == 'F' || cmd == 'B' || cmd == 'L' || cmd == 'R' || 
      cmd == 'G' || cmd == 'I' || cmd == 'H' || cmd == 'J') {
    movimiento = cmd;
    aplicarMovimiento();
  } else if (cmd == 'S') {
    detener();
    movimiento = 'S';
    envioContinuo = false; // El usuario soltó el control explícitamente
  }
}

void aplicarMovimiento() {
  int vIzq = 0, vDer = 0;
  
  // Cálculo matemático para la distribución de giro
  switch(movimiento) {
    case 'F': vIzq = valVelocidad;      vDer = valVelocidad;      break; // Adelante
    case 'B': vIzq = -valVelocidad;     vDer = -valVelocidad;     break; // Atras
    case 'L': vIzq = -valVelocidad;     vDer = valVelocidad;      break; // Pivot Izquierda
    case 'R': vIzq = valVelocidad;      vDer = -valVelocidad;     break; // Pivot Derecha
    case 'G': vIzq = valVelocidad / 4;  vDer = valVelocidad;      break; // Curva Adelante-Izq
    case 'I': vIzq = valVelocidad;      vDer = valVelocidad / 4;  break; // Curva Adelante-Der
    case 'H': vIzq = -valVelocidad / 4; vDer = -valVelocidad;     break; // Curva Atras-Izq
    case 'J': vIzq = -valVelocidad;     vDer = -valVelocidad / 4; break; // Curva Atras-Der
    case 'S': vIzq = 0;                 vDer = 0;                 break; // Alto Total
  }
  
  moverMotor(0, AIN1, AIN2, vIzq);
  moverMotor(1, BIN1, BIN2, vDer);
}

void moverMotor(int canalPWM, int in1, int in2, int velocidad) {
  // Lógica de tabla de verdad del TB6612FNG
  if (velocidad > 0) {
    digitalWrite(in1, HIGH);
    digitalWrite(in2, LOW);
  } else if (velocidad < 0) {
    digitalWrite(in1, LOW);
    digitalWrite(in2, HIGH);
  } else {
    digitalWrite(in1, LOW);
    digitalWrite(in2, LOW);
  }
  // Se aplica el valor absoluto al PWM
  ledcWrite(canalPWM, abs(velocidad));
}

void detener() {
  moverMotor(0, AIN1, AIN2, 0);
  moverMotor(1, BIN1, BIN2, 0);
}
```
## 12. Paquete de Visión y Seguimiento (`futbol_rc`)
### Nuevo Chasis (Diseño CAD / Manufactura 3D)

Se incorporó una nueva versión del chasis para alojar los componentes y planes de construcción.
<img width="952" height="516" alt="image" src="https://github.com/user-attachments/assets/e0f71b97-2e2a-4076-a2ca-7648a8a03be2" />

- [📥 Descargar Nuevo Chasis (.STL)](../recursos/imgs/Chasis_Nuevo.STL)

- El paquete `futbol_rc` reúne los scripts y archivos de calibración para detectar la pelota y coordinar el seguimiento desde cámara.

### Descarga del Paquete

- [📦 Descargar paquete `futbol_rc` (ZIP)](../recursos/imgs/CREO%20QUE%20ESTE%20ES%20EL%20BUENO%20BUENO.zip)

### Resumen de Cada Apartado del ZIP

- **`futbol_rc/detectar_pelota.py`:** Segmenta la pelota por color y área mínima usando la configuración de color y calcula su posición en el cuadro de video.
## Detección de la Pelota por Color (`detectar_pelota.py`)

El módulo `detectar_pelota.py` realiza la segmentación visual de la pelota en espacio de color **HSV** mediante **OpenCV** y proporciona herramientas interactivas de calibración y guardado en `config_pelota.json`.

### Funcionamiento General

* **Configuración y colores base:** Define los parámetros de captura (`640x480`), archivos de configuración (`config_pelota.json` y `config_camara.json`), área mínima (`400` px²), circularidad mínima (`0.5`), kernel morfológico elíptico (`7x7`), tolerancias de calibración por clic (`10, 80, 80`) y rangos HSV predefinidos para 10 colores (`Rojo`, `Naranja`, `Amarillo`, `Verde`, `Cian`, `Azul`, `Magenta`, `Blanco`, `Gris` y `Negro`), contemplando el cruce circular del matiz `H` en el rojo (`h_min > h_max`).
* **Gestión de cámara:** `abrir_camara()` utiliza DirectShow (`CAP_DSHOW`) en Windows; `listar_camaras()` escanea los primeros índices disponibles y `elegir_camara()` permite reutilizar o actualizar la última cámara guardada en `config_camara.json`.
* **Detección por visión (`crear_mascara` y `detectar_pelota`):** Convierte el cuadro de `BGR` a `HSV`, construye la máscara binaria, limpia ruido y huecos con operaciones morfológicas de apertura y cierre, evalúa contornos externos y devuelve `(cx, cy, radio)` en píxeles del contorno redondeado de mayor área (o `None` si no hay coincidencia).
* **Calibración y persistencia:** `rango_desde_clic()` estima el rango HSV a partir de un parche alrededor del clic (promediando `H` de forma circular y usando la mediana en `S` y `V`), mientras que `guardar_rango()` y `cargar_rango()` persisten y recuperan la configuración desde `config_pelota.json`.
* **Bucle interactivo (`main`):** Muestra las ventanas **Deteccion**, **Mascara** y **Ajustes** (con barras deslizantes para `H`, `S` y `V` mín/máx), calcula los FPS, dibuja la detección sobre una copia del cuadro y responde a las teclas `1-9`/`0` (colores base), `s` (guardar configuración) y `q` (salir).

### Código Fuente (`detectar_pelota.py`)

```python
"""
Detección de la pelota por color (HSV) — Proyecto Final: Fútbol RC (nivel N2)

Uso:
    python detectar_pelota.py          # cámara 0
    python detectar_pelota.py 1        # otra cámara

Cómo elegir el color de la pelota (ventanas "Deteccion", "Mascara" y "Ajustes"):
    1-9, 0   cargar un color de la tabla del curso:
             1 Rojo, 2 Naranja, 3 Amarillo, 4 Verde, 5 Cian,
             6 Azul, 7 Magenta, 8 Blanco, 9 Gris, 0 Negro
    clic     calibrar con la pelota: clic en el centro de la pelota (no en un brillo)
    barras   ajustar a mano H, S y V mínimo/máximo en la ventana "Ajustes"
    s        guardar el rango en config_pelota.json (documentar en la bitácora, R8)
    q        salir

Se ve bien cuando la pelota queda blanca en "Mascara" y el resto negro.

Para usarlo en el programa de control:
    from detectar_pelota import detectar_pelota, cargar_rango
    rango = cargar_rango()
    pelota, _ = detectar_pelota(frame, rango)   # (cx, cy, radio) en píxeles, o None
"""
import json
import math
import os
import sys
import time

import cv2
import numpy as np

# ===================== Configuración =====================
CAMARA = 0
ANCHO, ALTO = 640, 480
ARCHIVO_CONFIG = os.path.join(os.path.dirname(os.path.abspath(__file__)), "config_pelota.json")

AREA_MIN = 400           # px²: los contornos más chicos se descartan como ruido
CIRCULARIDAD_MIN = 0.5   # área del contorno / área de su círculo envolvente (1 = círculo)
KERNEL = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (7, 7))

# Tolerancias al calibrar con un clic: valor del parche ± tolerancia
TOL_H, TOL_S, TOL_V = 10, 80, 80

# Rango HSV = (h_min, h_max, s_min, s_max, v_min, v_max), valores de OpenCV (H 0-179).
# Si h_min > h_max el matiz "da la vuelta" (rojo): se acepta h >= h_min o h <= h_max.
COLORES = {
    "Rojo":     (170, 10, 120, 255,  70, 255),
    "Naranja":  ( 10, 20, 120, 255,  80, 255),
    "Amarillo": ( 20, 35, 120, 255, 120, 255),
    "Verde":    ( 35, 85,  60, 255,  60, 255),
    "Cian":     ( 85, 100, 60, 255,  60, 255),
    "Azul":     (100, 130, 60, 255,  60, 255),
    "Magenta":  (140, 170, 60, 255,  60, 255),
    "Blanco":   (  0, 179,  0,  30, 200, 255),
    "Gris":     (  0, 179,  0,  50,  50, 200),
    "Negro":    (  0, 179,  0, 255,   0,  50),
}
TECLAS = {ord(t): nombre for t, nombre in zip("1234567890", COLORES)}

BARRAS = [("H min", 179), ("H max", 179), ("S min", 255),
          ("S max", 255), ("V min", 255), ("V max", 255)]
VENTANA_AJUSTES = "Ajustes"


# ===================== Cámara =====================
ARCHIVO_CAMARA = os.path.join(os.path.dirname(os.path.abspath(__file__)), "config_camara.json")


def abrir_camara(indice):
    """Abre la cámara; en Windows usa DirectShow (más rápido y compatible con cámaras externas)."""
    if sys.platform.startswith("win"):
        return cv2.VideoCapture(indice, cv2.CAP_DSHOW)
    return cv2.VideoCapture(indice)


def listar_camaras(max_indice=6):
    """Índices de cámaras que abren y entregan imagen."""
    encontradas = []
    for i in range(max_indice):
        cap = abrir_camara(i)
        ok = cap.isOpened() and cap.read()[0]
        cap.release()
        if ok:
            encontradas.append(i)
    return encontradas


def elegir_camara():
    """Pregunta qué cámara usar. Enter = la última usada. Regresa el índice."""
    ultima = None
    try:
        with open(ARCHIVO_CAMARA) as f:
            ultima = int(json.load(f)["camara"])
    except Exception:
        pass

    while True:
        print("\nBuscando cámaras...")
        camaras = listar_camaras()
        print("=== Elige la cámara ===")
        if camaras:
            for i in camaras:
                print(f"  {i}) Cámara {i}")
            print("  (normalmente 0 = cámara de la laptop; la externa suele ser 1 o 2)")
        else:
            print("  No se detectó ninguna cámara. Revisa que esté conectada y que otra app no la use.")
        por_defecto = f" [Enter = {ultima}]" if ultima is not None else ""
        resp = input(f"Número de cámara{por_defecto} (r = buscar de nuevo): ").strip().lower()
        if resp == "r":
            continue
        if resp == "" and ultima is not None:
            return ultima
        if resp.isdigit():
            indice = int(resp)
            try:
                with open(ARCHIVO_CAMARA, "w") as f:
                    json.dump({"camara": indice}, f)
            except OSError as e:
                print(f"[AVISO] No se pudo guardar la cámara ({e}).")
            return indice


# ===================== Detección =====================
def crear_mascara(hsv, rango):
    """Máscara (255 = dentro del rango) para un rango HSV; soporta el rojo."""
    h_min, h_max, s_min, s_max, v_min, v_max = rango
    if h_min <= h_max:
        return cv2.inRange(hsv, np.array([h_min, s_min, v_min], np.uint8),
                                np.array([h_max, s_max, v_max], np.uint8))
    # El matiz da la vuelta: dos rangos, uno hasta 179 y otro desde 0
    m1 = cv2.inRange(hsv, np.array([h_min, s_min, v_min], np.uint8),
                          np.array([179, s_max, v_max], np.uint8))
    m2 = cv2.inRange(hsv, np.array([0, s_min, v_min], np.uint8),
                          np.array([h_max, s_max, v_max], np.uint8))
    return m1 | m2


def detectar_pelota(frame, rango):
    """Regresa ((cx, cy, radio) o None, máscara limpia). Coordenadas en píxeles."""
    # 1) Color: HSV y máscara
    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
    mascara = crear_mascara(hsv, rango)

    # 2) Limpieza: apertura quita el ruido, cierre rellena los huecos
    mascara = cv2.morphologyEx(mascara, cv2.MORPH_OPEN, KERNEL)
    mascara = cv2.morphologyEx(mascara, cv2.MORPH_CLOSE, KERNEL)

    # 3) Contornos: el de mayor área que además sea redondeado
    contornos, _ = cv2.findContours(mascara, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    pelota, mejor_area = None, AREA_MIN
    for c in contornos:
        area = cv2.contourArea(c)
        if area < mejor_area:
            continue
        (cx, cy), r = cv2.minEnclosingCircle(c)
        if r <= 0 or area / (math.pi * r * r) < CIRCULARIDAD_MIN:
            continue  # mancha alargada o irregular: no es la pelota
        pelota, mejor_area = (int(cx), int(cy), int(r)), area

    # 4) El centro del círculo envolvente es la posición de la pelota
    return pelota, mascara


# ===================== Calibración =====================
def rango_desde_clic(hsv, x, y, radio=5):
    """Rango HSV a partir de un parche alrededor del clic: mediana ± tolerancia."""
    parche = hsv[max(0, y - radio):y + radio + 1,
                 max(0, x - radio):x + radio + 1].reshape(-1, 3)

    # El matiz es circular (0 y 179 son vecinos): se promedia como ángulo
    ang = parche[:, 0].astype(float) * (2 * math.pi / 180)
    h = int(round(math.degrees(math.atan2(np.sin(ang).mean(), np.cos(ang).mean())) / 2)) % 180
    s = int(np.median(parche[:, 1]))
    v = int(np.median(parche[:, 2]))

    return ((h - TOL_H) % 180, (h + TOL_H) % 180,   # h_min > h_max = da la vuelta
            max(0, s - TOL_S), min(255, s + TOL_S),
            max(0, v - TOL_V), min(255, v + TOL_V))


def nombre_de_rango(rango):
    for nombre, r in COLORES.items():
        if r == tuple(rango):
            return nombre
    return "Personalizado"


def guardar_rango(rango):
    with open(ARCHIVO_CONFIG, "w") as f:
        json.dump({"nombre": nombre_de_rango(rango), "rango_hsv": list(rango)}, f, indent=2)


def cargar_rango():
    """Rango guardado con la tecla 's', o None si no existe."""
    try:
        with open(ARCHIVO_CONFIG) as f:
            return tuple(json.load(f)["rango_hsv"])
    except (OSError, KeyError, ValueError):
        return None


# ===================== Ventanas y barras =====================
def crear_ventana_ajustes(rango):
    cv2.namedWindow(VENTANA_AJUSTES, cv2.WINDOW_NORMAL)
    cv2.resizeWindow(VENTANA_AJUSTES, 420, 260)
    for (nombre, maximo), valor in zip(BARRAS, rango):
        cv2.createTrackbar(nombre, VENTANA_AJUSTES, int(valor), maximo, lambda _: None)


def poner_rango(rango):
    for (nombre, _), valor in zip(BARRAS, rango):
        cv2.setTrackbarPos(nombre, VENTANA_AJUSTES, int(valor))


def leer_rango():
    return tuple(cv2.getTrackbarPos(nombre, VENTANA_AJUSTES) for nombre, _ in BARRAS)


def al_clic(evento, x, y, flags, estado):
    if evento == cv2.EVENT_LBUTTONDOWN:
        estado["clic"] = (x, y)   # se atiende en el ciclo principal


# ===================== Programa principal =====================
def main():
    camara = int(sys.argv[1]) if len(sys.argv) > 1 else elegir_camara()
    cap = abrir_camara(camara)
    if not cap.isOpened():
        raise RuntimeError("No se pudo abrir la cámara")
    cap.set(cv2.CAP_PROP_FRAME_WIDTH, ANCHO)
    cap.set(cv2.CAP_PROP_FRAME_HEIGHT, ALTO)
    cap.set(cv2.CAP_PROP_BUFFERSIZE, 1)   # frames frescos

    crear_ventana_ajustes(cargar_rango() or COLORES["Rojo"])
    cv2.namedWindow("Deteccion")
    estado = {"clic": None}
    cv2.setMouseCallback("Deteccion", al_clic, estado)

    fps, t_anterior = 0.0, time.time()
    mensaje, t_mensaje = "", 0.0

    while True:
        ok, frame = cap.read()
        if not ok:
            break

        ahora = time.time()
        dt = ahora - t_anterior
        t_anterior = ahora
        if dt > 0:
            fps = 1 / dt if fps == 0 else 0.9 * fps + 0.1 / dt

        # Clic sobre la pelota: calibrar el rango con ese color
        if estado["clic"] is not None:
            x, y = estado["clic"]
            estado["clic"] = None
            poner_rango(rango_desde_clic(cv2.cvtColor(frame, cv2.COLOR_BGR2HSV), x, y))

        rango = leer_rango()
        pelota, mascara = detectar_pelota(frame, rango)

        # Dibujar sobre una copia para conservar el cuadro limpio
        salida = frame.copy()
        if pelota:
            cx, cy, r = pelota
            cv2.circle(salida, (cx, cy), r, (0, 255, 255), 2)
            cv2.circle(salida, (cx, cy), 5, (0, 0, 255), -1)
            cv2.putText(salida, f"({cx}, {cy}) r={r}", (cx + 10, cy - 10),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 255), 1)
            estado_texto = "Pelota detectada"
        else:
            estado_texto = "Pelota NO detectada"

        lineas = [f"Color: {nombre_de_rango(rango)}   FPS: {fps:.0f}",
                  f"HSV {rango}", estado_texto]
        if ahora - t_mensaje < 2:
            lineas.append(mensaje)
        for i, texto in enumerate(lineas):
            cv2.putText(salida, texto, (10, 20 + 20 * i),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.5, (255, 255, 255), 1)
        cv2.putText(salida, "1-9,0 color | clic: calibrar | s: guardar | q: salir",
                    (10, salida.shape[0] - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.45, (255, 255, 255), 1)

        cv2.imshow("Deteccion", salida)
        cv2.imshow("Mascara", mascara)

        tecla = cv2.waitKey(1) & 0xFF
        if tecla == ord('q'):
            break
        elif tecla in TECLAS:
            poner_rango(COLORES[TECLAS[tecla]])
        elif tecla == ord('s'):
            guardar_rango(rango)
            mensaje, t_mensaje = "Guardado en config_pelota.json", ahora
            print("Rango HSV guardado:", rango)

    cap.release()
    cv2.destroyAllWindows()


if __name__ == "__main__":
    main()
```
- **`futbol_rc/seguir_pelota.py`:** Integra la captura de cámara, la detección de la pelota y los parámetros del vehículo y la portería para calcular las acciones de seguimiento.
## Control Autónomo y Seguimiento (`seguir_pelota.py`)

El script coordina la visión por computadora (marcadores ArUco y detección de pelota), los controladores **PID** y el envío de consignas al **ESP32** para operar en los modos **N1** (`marcador`), **N2** (`pelota`) y **N3** (`gol`).

### Funcionamiento General

* **Configuración y modos:** Soporta los protocolos `"M"` (`"M,izq,der\n"`) y `"CHARS"` (comandos de un carácter y velocidad `0-9`), define IDs de marcadores (`ID_CARRO`, `ID_OBJETIVO`, aliados `1..10` y enemigos `11..20`), ganancias PID, umbrales de llegada y aproximación, histéresis de posesión de la pelota y persistencia en `config_coche.json` y `config_porteria.json`.
* **Detección ArUco y errores (`detectar_poses`, `calcular_errores`):** Localiza marcadores del diccionario `DICT_4X4_50`, calcula su centro, frente y orientación (*heading*), y determina la distancia y el error angular normalizado a $[-\pi, \pi]$ hacia el punto objetivo.
* **Estrategia de gol y cooperación (`punto_aproximacion`, `siguiente_fase`, `otro_con_pelota`, `punto_defensa`):** Gestiona las fases `"alinear"` y `"empujar"` respecto a la portería contraria (rodeando la pelota si la ruta directa pasa cerca de ella), detecta anotaciones o goles en contra dentro de las porterías dibujadas y evalúa si un compañero posee la pelota.
* **Lazo PID y enlace con ESP32 (`PID`, `Coche`, `elegir_puerto`):** Calcula acciones proporcional, integral (con límite anti-windup) y derivativa con tiempo real, gira primero si el error angular supera `ANGULO_PRIMERO_GIRA`, aplica `PWM_MIN` y transmite por puerto serie a `115200` baudios (o imprime órdenes en **MODO PRUEBA** sin puerto).
* **Ventana de control y atajos (`main`):** Dibuja porterías, poses, trayectoria y telemetría en la ventana `"Control"` y responde a `g` (arrancar), `ESPACIO` / `s` (paro inmediato), `m` (cambiar modo), `p` / `o` (dibujar portería contraria/propia), `x` (intercambiar cancha), `c` (borrar porterías), `ESC` (cancelar dibujo) y `q` (salir).

### Código Fuente (`seguir_pelota.py`)

```python
"""
Fútbol RC — N2 (Cazar) y N3 (Anotar): el carro llega a la pelota verde y la empuja a la portería.

Arquitectura del curso (cámara cenital fija sobre la cancha):
    Cámara  -> cada cuadro es una medición
    Laptop  -> detecta el ArUco del carro (posición y heading) y la pelota (color),
               calcula e_dist y e_ang, corre dos PID y manda las velocidades
    ESP32   -> solo aplica las velocidades (failsafe si dejan de llegar)

Teclas (ventana "Control"):
    g        arrancar (modo autónomo)
    ESPACIO  PARO inmediato (también la tecla s)
    p        dibujar la portería CONTRARIA (arrastra el mouse: esquina a esquina)
    o        dibujar la portería PROPIA (igual).  ESC cancela.  c = borrar las dos
    x        cambio de cancha: intercambia portería propia y contraria
    m        cambiar modo: gol (N3) -> pelota (N2) -> marcador ArUco ID 0 (N1)
    q        salir (el carro se detiene)

Archivos junto a este script: detectar_pelota.py (rango HSV en config_pelota.json).
"""
import json
import math
import os
import sys
import time
import traceback

import cv2
import numpy as np

try:
    import serial
    import serial.tools.list_ports
except ImportError:
    serial = None

from detectar_pelota import (detectar_pelota, cargar_rango, COLORES,
                             elegir_camara, abrir_camara)

# ===================== Configuración =====================
PROTOCOLO = "M"          # "M"     -> firmware del curso: "M,izq,der\n" (-255..255)
                         # "CHARS" -> firmware actual (F,G,H,L,R,B,S y velocidad 0-9)
ID_CARRO = 7             # ID del marcador pegado a NUESTRO carro
ID_OBJETIVO = 0          # ID del marcador objetivo (nivel N1)
UMBRAL_LLEGADA = 40      # px: a esta distancia "llegó"
ANGULO_PRIMERO_GIRA = 45 # grados: con más error que esto no avanza, solo gira

# Ganancias PID (documentarlas en la bitácora, R8)
KP_GIRO, KI_GIRO, KD_GIRO = 120.0, 0.0, 8.0
KP_AVANCE, KI_AVANCE, KD_AVANCE = 0.9, 0.0, 0.0
LIMITE_GIRO, LIMITE_AVANCE = 180, 200

SIGNO_GIRO = -1          # si con el carro girando solo se va al lado contrario, cambia a +1
PWM_MIN = 70             # PWM mínimo de arranque de los motores TT; 0 = no usar

# Estrategia de gol (N3), en píxeles de la imagen
D_APROX = 90             # distancia detrás de la pelota del punto de aproximación
R_EVITAR = 50            # si el camino al punto de aproximación pasa así de cerca de la pelota, se rodea
D_LATERAL = 140          # qué tan al costado se rodea la pelota
TOL_LATERAL = 30         # desalineación lateral permitida para empezar a empujar
UMBRAL_APROX = 20        # px: llegada al punto de aproximación (más estricta que UMBRAL_LLEGADA)
# (el gol se detecta cuando el centro de la pelota entra al rectángulo de la portería)
TIEMPO_LIMITE = 60       # s (N3: gol en <= 60 s); solo se muestra en pantalla

# Carros (marcadores ArUco, diccionario 4x4_50)
ID_AMIGO_MAX = 10            # IDs 1..10 = carros nuestros (el tuyo es ID_CARRO)
ID_ENEMIGO_MIN, ID_ENEMIGO_MAX = 11, 20   # IDs 11..20 = carros enemigos
R_POSESION = 90              # px: un carro a esta distancia de la pelota "la tiene"
R_POSESION_SALE = 130        # px: para dejar de considerarla suya (evita parpadeo)
CEDER_A_ENEMIGOS = False     # False: si un ENEMIGO la tiene, la perseguimos (para quitársela)
DEFENDER = False             # True: si un compañero tiene la pelota, ir a defender nuestra portería
D_DEFENSA = 150              # px: distancia de nuestra portería (hacia la pelota) donde defiende

_DIR = os.path.dirname(os.path.abspath(__file__))
ARCHIVO_PUERTO = os.path.join(_DIR, "config_coche.json")
ARCHIVO_PORTERIA = os.path.join(_DIR, "config_porteria.json")

# ===================== Marcadores ArUco =====================
DICCIONARIO = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
try:  # OpenCV >= 4.7
    DETECTOR = cv2.aruco.ArucoDetector(DICCIONARIO, cv2.aruco.DetectorParameters())

    def _detectar_aruco(gris):
        return DETECTOR.detectMarkers(gris)
except AttributeError:  # OpenCV más viejo
    _PARAMS = cv2.aruco.DetectorParameters_create()

    def _detectar_aruco(gris):
        return cv2.aruco.detectMarkers(gris, DICCIONARIO, parameters=_PARAMS)


def detectar_poses(frame):
    """Regresa {id: (centro(x, y), heading_rad, frente(x, y))}."""
    gris = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    esquinas, ids, _ = _detectar_aruco(gris)
    poses = {}
    if ids is not None:
        for c, id_ in zip(esquinas, ids.flatten()):
            pts = c[0]                      # TL, TR, BR, BL (del patrón)
            centro = pts.mean(axis=0)       # posición del carro
            frente = (pts[0] + pts[1]) / 2  # punto medio del borde superior
            heading = math.atan2(frente[1] - centro[1],
                                 frente[0] - centro[0])
            poses[int(id_)] = ((float(centro[0]), float(centro[1])), heading,
                               (float(frente[0]), float(frente[1])))
    return poses


# ===================== Errores =====================
def calcular_errores(pose_carro, p_objetivo):
    """pose_carro: ((x, y), heading). p_objetivo: (x, y). Regresa (e_dist, e_ang)."""
    (cx, cy), heading = pose_carro
    ang_objetivo = math.atan2(p_objetivo[1] - cy, p_objetivo[0] - cx)
    e_ang = ang_objetivo - heading
    e_ang = math.atan2(math.sin(e_ang), math.cos(e_ang))   # normalizar a [-pi, pi]
    e_dist = math.hypot(p_objetivo[0] - cx, p_objetivo[1] - cy)
    return e_dist, e_ang


# ===================== Estrategia de gol (N3) =====================
def unit(v):
    n = math.hypot(v[0], v[1])
    return (v[0] / n, v[1] / n) if n > 1e-6 else (1.0, 0.0)


def dist_punto_segmento(p, a, b):
    """Distancia del punto p al segmento a-b."""
    abx, aby = b[0] - a[0], b[1] - a[1]
    L2 = abx * abx + aby * aby
    t = 0.0 if L2 == 0 else max(0.0, min(1.0, ((p[0] - a[0]) * abx + (p[1] - a[1]) * aby) / L2))
    return math.hypot(p[0] - (a[0] + t * abx), p[1] - (a[1] + t * aby))


def punto_aproximacion(car, bola, G):
    """Punto DETRÁS de la pelota (del lado contrario a la portería). Si el camino
    pasaría por la pelota, primero se va a un punto a su costado para rodearla."""
    u = unit((G[0] - bola[0], G[1] - bola[1]))           # de la pelota hacia la portería
    A = (bola[0] - u[0] * D_APROX, bola[1] - u[1] * D_APROX)
    if dist_punto_segmento(bola, car, A) >= R_EVITAR:
        return A                                          # camino libre
    perp = (-u[1], u[0])
    lado = 1 if ((car[0] - bola[0]) * perp[0] + (car[1] - bola[1]) * perp[1]) >= 0 else -1
    return (bola[0] + perp[0] * lado * D_LATERAL - u[0] * D_APROX * 0.3,
            bola[1] + perp[1] * lado * D_LATERAL - u[1] * D_APROX * 0.3)


def siguiente_fase(fase, car, bola, G):
    """'alinear': ir al punto detrás de la pelota. 'empujar': apuntar a la portería."""
    u = unit((G[0] - bola[0], G[1] - bola[1]))
    rel = (car[0] - bola[0], car[1] - bola[1])
    atras = -(rel[0] * u[0] + rel[1] * u[1])             # >0: el carro está detrás de la pelota
    lateral = abs(rel[0] * u[1] - rel[1] * u[0])         # desalineación respecto a la línea pelota-portería
    if fase == "alinear":
        if atras > D_APROX * 0.4 and lateral < TOL_LATERAL:
            return "empujar"
    elif atras < 0 or lateral > 2 * TOL_LATERAL:         # pasó la pelota o se desalineó
        return "alinear"
    return fase


def normalizar_rect(p0, p1):
    return (min(p0[0], p1[0]), min(p0[1], p1[1]), max(p0[0], p1[0]), max(p0[1], p1[1]))


def centro_rect(r):
    return ((r[0] + r[2]) / 2, (r[1] + r[3]) / 2)


def dentro_rect(p, r):
    return r[0] <= p[0] <= r[2] and r[1] <= p[1] <= r[3]


def cargar_porterias():
    """{'contraria': (x1, y1, x2, y2) o None, 'propia': ...} dibujadas con el mouse."""
    por = {"contraria": None, "propia": None}
    try:
        with open(ARCHIVO_PORTERIA) as f:
            d = json.load(f)
        for k in por:
            if k in d and len(d[k]) == 4:
                por[k] = tuple(d[k])
    except Exception:
        pass
    return por


def guardar_porterias(por):
    try:
        with open(ARCHIVO_PORTERIA, "w") as f:
            json.dump({k: list(v) for k, v in por.items() if v}, f)
    except OSError as e:
        print(f"[AVISO] No se pudo guardar la portería ({e}).")


def es_amigo(id_):
    return id_ != ID_CARRO and 1 <= id_ <= ID_AMIGO_MAX


def es_enemigo(id_):
    return ID_ENEMIGO_MIN <= id_ <= ID_ENEMIGO_MAX


def otro_con_pelota(poses, car_xy, bola, ya_cedia):
    """True si un compañero (ID 1..10, no el nuestro) tiene la pelota: está cerca de ella y
    más cerca que nosotros. Con histéresis: una vez cedida, se necesita que se aleje más.
    Los enemigos (11..20) solo cuentan si CEDER_A_ENEMIGOS = True."""
    umbral = R_POSESION_SALE if ya_cedia else R_POSESION
    d_mia = math.hypot(car_xy[0] - bola[0], car_xy[1] - bola[1])
    for id_, (centro, _, _) in poses.items():
        if not (es_amigo(id_) or (CEDER_A_ENEMIGOS and es_enemigo(id_))):
            continue
        d = math.hypot(centro[0] - bola[0], centro[1] - bola[1])
        if d < umbral and d < d_mia:
            return True
    return False


def punto_defensa(bola, G_propia):
    """Punto entre nuestra portería y la pelota, a D_DEFENSA de la portería."""
    u = unit((bola[0] - G_propia[0], bola[1] - G_propia[1]))
    return (G_propia[0] + u[0] * D_DEFENSA, G_propia[1] + u[1] * D_DEFENSA)


# ===================== PID =====================
class PID:
    def __init__(self, kp, ki, kd, limite=255, limite_integral=100):
        self.kp, self.ki, self.kd = kp, ki, kd
        self.limite = limite
        self.limite_integral = limite_integral
        self.reiniciar()

    def reiniciar(self):
        self.integral = 0.0
        self.error_anterior = 0.0
        self.t_anterior = time.time()

    def calcular(self, error):
        t = time.time()
        dt = t - self.t_anterior            # dt real
        if dt <= 0:
            dt = 1e-3
        self.t_anterior = t

        self.integral += error * dt
        L = self.limite_integral            # anti-windup
        self.integral = max(-L, min(L, self.integral))

        derivada = (error - self.error_anterior) / dt
        self.error_anterior = error

        u = self.kp * error + self.ki * self.integral + self.kd * derivada
        return max(-self.limite, min(self.limite, u))


def limitar(x):
    return int(max(-255, min(255, x)))


def aplicar_pwm_min(u):
    """Si la salida es distinta de 0 pero menor al PWM mínimo, sube a PWM_MIN."""
    if PWM_MIN and u != 0 and abs(u) < PWM_MIN:
        return PWM_MIN if u > 0 else -PWM_MIN
    return u


# ===================== Comunicación con el ESP32 =====================
def a_chars(izq, der):
    """Traduce velocidades (-255..255) a los comandos del firmware de un carácter."""
    mag = max(abs(izq), abs(der))
    if mag < 20:
        return 'S', '0'
    vel = '9' if mag >= 230 else str(max(1, min(8, round(mag / 25))))
    if izq > 0 and der > 0:
        if abs(izq - der) < 0.25 * mag:
            cmd = 'F'
        else:
            cmd = 'G' if der > izq else 'H'    # G = curva a la izquierda, H = a la derecha
    elif izq < 0 and der < 0:
        cmd = 'B'
    elif izq >= 0 > der:
        cmd = 'R'                              # giro a la derecha sobre su eje
    elif der >= 0 > izq:
        cmd = 'L'                              # giro a la izquierda sobre su eje
    else:
        cmd = 'S'
    return cmd, vel


def _probar(puerto):
    try:
        s_ = serial.Serial(puerto, 115200, timeout=0)
        s_.close()
        return True
    except Exception as e:
        print(f"   No abre {puerto}: {e}")
        return False


def elegir_puerto():
    """Regresa un puerto que abra, o None (modo prueba)."""
    if serial is None:
        return None
    try:
        with open(ARCHIVO_PUERTO) as f:
            guardado = json.load(f)["puerto"]
        if _probar(guardado):
            return guardado
    except Exception:
        pass

    while True:
        puertos = list(serial.tools.list_ports.comports())
        print("\n=== Elige el puerto del coche (ESP32) ===")
        if not puertos:
            print("No hay puertos. Empareja el ESP32 por Bluetooth primero.")
        for i, p_ in enumerate(puertos, 1):
            print(f"  {i}) {p_.device}  -  {p_.description}")
        print("  Windows: usa el puerto Bluetooth SALIENTE; si uno falla, prueba el otro.")
        resp = input("Número (Enter = MODO PRUEBA sin coche, r = volver a listar): ").strip().lower()
        if resp == "":
            return None
        if resp == "r":
            continue
        if resp.isdigit() and 1 <= int(resp) <= len(puertos):
            dev = puertos[int(resp) - 1].device
            print("Probando", dev, "...")
            if _probar(dev):
                try:
                    with open(ARCHIVO_PUERTO, "w") as f:
                        json.dump({"puerto": dev}, f)
                except OSError as e:
                    print(f"[AVISO] No se pudo guardar el puerto ({e}).")
                return dev


class Coche:
    """Habla con el ESP32. Sin puerto: MODO PRUEBA (solo imprime las órdenes)."""

    def __init__(self, puerto):
        self.ser = None
        self.ultimo = None
        self.vel_chars = None
        if puerto is None or serial is None:
            print("MODO PRUEBA: sin coche, solo cámara y detección.")
            return
        try:
            self.ser = serial.Serial(puerto, 115200, timeout=0.01, write_timeout=0.05)
            time.sleep(2)                        # el enlace tarda en levantar
            self.ser.reset_input_buffer()
            self.ser.reset_output_buffer()
            print(f"Conectado al coche en {puerto} (protocolo {PROTOCOLO})")
        except Exception as e:
            print(f"[AVISO] No se pudo abrir {puerto}: {e}. MODO PRUEBA.")

    @property
    def conectado(self):
        return self.ser is not None

    def _escribir(self, datos):
        if self.ser is not None:
            try:
                self.ser.write(datos)
            except Exception as e:
                print("[AVISO] Se perdió la conexión con el coche:", e)
                self.ser = None

    def mover(self, izq, der):
        """Se llama en cada ciclo (el firmware se detiene si dejan de llegar órdenes)."""
        if PROTOCOLO == "M":
            self._escribir(f"M,{int(izq)},{int(der)}\n".encode("ascii"))
            clave = (int(izq), int(der))
        else:
            cmd, vel = a_chars(izq, der)
            if vel != self.vel_chars:
                self._escribir(vel.encode("ascii"))
                self.vel_chars = vel
            self._escribir(cmd.encode("ascii"))
            clave = (cmd, vel)
        if self.ser is None and clave != self.ultimo:
            print("orden:", clave)               # modo prueba
        self.ultimo = clave

    def cerrar(self):
        try:
            for _ in range(3):                   # nunca dejar el carro andando
                self.mover(0, 0)
                time.sleep(0.02)
            if self.ser is not None:
                self.ser.close()
        except Exception:
            pass


# ===================== Programa principal =====================
def main():
    coche = Coche(elegir_puerto())
    cap = abrir_camara(elegir_camara())
    if not cap.isOpened():
        coche.cerrar()
        raise RuntimeError("No se pudo abrir la cámara (elige otra en la lista)")
    cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
    cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)
    cap.set(cv2.CAP_PROP_BUFFERSIZE, 1)          # frames frescos

    rango_verde = cargar_rango() or COLORES["Verde"]
    pid_giro = PID(KP_GIRO, KI_GIRO, KD_GIRO, limite=LIMITE_GIRO)
    pid_avance = PID(KP_AVANCE, KI_AVANCE, KD_AVANCE, limite=LIMITE_AVANCE)

    marcha = False           # arranca detenido: se activa con 'g'
    modos = ["gol", "pelota", "marcador"]    # N3, N2, N1
    modo = modos[0]
    fase = "alinear"
    porterias = cargar_porterias()
    colores_port = {"propia": (255, 200, 0), "contraria": (0, 165, 255)}
    nombres_port = {"propia": "PORTERIA PROPIA", "contraria": "PORTERIA CONTRARIA (atacamos)"}
    mouse = {"definiendo": False, "cual": "contraria", "p0": None, "p1": None,
             "arrastrando": False, "listo": False}
    cede_estado = False      # un compañero tiene la pelota (con histéresis)
    t_inicio, t_gol, en_contra = None, None, False
    mensaje, t_mensaje = "", 0.0
    fps, t_ant = 0.0, time.time()

    def al_mouse(evento, x, y, flags, st):
        if not st["definiendo"]:
            return
        if evento == cv2.EVENT_LBUTTONDOWN:
            st["p0"], st["p1"], st["arrastrando"] = (x, y), (x, y), True
        elif evento == cv2.EVENT_MOUSEMOVE and st["arrastrando"]:
            st["p1"] = (x, y)
        elif evento == cv2.EVENT_LBUTTONUP and st["arrastrando"]:
            st["p1"], st["arrastrando"], st["listo"] = (x, y), False, True

    cv2.namedWindow("Control")
    cv2.setMouseCallback("Control", al_mouse, mouse)

    try:
        while True:
            ok, frame = cap.read()
            if not ok:
                break
            ahora = time.time()
            dt = ahora - t_ant
            t_ant = ahora
            if dt > 0:
                fps = 1 / dt if fps == 0 else 0.9 * fps + 0.1 / dt

            # 1) Medir: carros, porterías y pelota
            poses = detectar_poses(frame)
            carro = poses.get(ID_CARRO)

            if mouse["listo"]:                       # terminó de arrastrar un rectángulo
                mouse["listo"] = False
                r = normalizar_rect(mouse["p0"], mouse["p1"])
                if r[2] - r[0] >= 10 and r[3] - r[1] >= 10:
                    porterias[mouse["cual"]] = r
                    guardar_porterias(porterias)
                    mensaje, t_mensaje = f"{nombres_port[mouse['cual']]} guardada", ahora
                    mouse["definiendo"] = False
                else:
                    mensaje, t_mensaje = "Rectángulo muy pequeño: vuelve a arrastrar", ahora

            G = centro_rect(porterias["contraria"]) if porterias["contraria"] else None
            G_propia = centro_rect(porterias["propia"]) if porterias["propia"] else None

            objetivo, bola = None, None
            if modo in ("pelota", "gol"):
                pelota, _ = detectar_pelota(frame, rango_verde)
                if pelota:
                    bola = (pelota[0], pelota[1])

            # ¿Un compañero tiene la pelota? Entonces no la perseguimos
            cede = False
            if bola and carro and modo in ("pelota", "gol"):
                cede = otro_con_pelota(poses, carro[0], bola, cede_estado)
            cede_estado = cede

            if modo == "marcador":
                if ID_OBJETIVO in poses:
                    objetivo = poses[ID_OBJETIVO][0]
            elif cede:
                fase = "alinear"
                if DEFENDER and G_propia:
                    objetivo = punto_defensa(bola, G_propia)
            elif modo == "pelota":
                objetivo = bola
            elif bola and G and carro:               # modo gol
                if marcha and dentro_rect(bola, porterias["contraria"]):
                    marcha, en_contra = False, False           # ¡GOL!
                    t_gol = time.time() - t_inicio if t_inicio else 0.0
                    print(f"GOL en {t_gol:.1f} s")
                elif marcha and porterias["propia"] and dentro_rect(bola, porterias["propia"]):
                    marcha, en_contra = False, True            # gol en contra
                    t_gol = time.time() - t_inicio if t_inicio else 0.0
                    print(f"GOL EN CONTRA a los {t_gol:.1f} s")
                else:
                    fase = siguiente_fase(fase, carro[0], bola, G)
                    objetivo = G if fase == "empujar" else punto_aproximacion(carro[0], bola, G)

            # 2) Calcular y mandar
            izq = der = 0
            e_dist = e_ang = None
            if marcha and carro and objetivo:
                e_dist, e_ang = calcular_errores((carro[0], carro[1]), objetivo)
                umbral = UMBRAL_APROX if (modo == "gol" and fase == "alinear" and not cede) \
                    else UMBRAL_LLEGADA
                if e_dist < umbral:
                    v = w = 0                    # llegó: alto total
                    pid_giro.reiniciar()
                    pid_avance.reiniciar()
                else:
                    w = pid_giro.calcular(e_ang) * SIGNO_GIRO
                    v = pid_avance.calcular(e_dist)
                    if abs(e_ang) > math.radians(ANGULO_PRIMERO_GIRA):
                        v = 0                    # primero gira
                izq = aplicar_pwm_min(limitar(v - w))
                der = aplicar_pwm_min(limitar(v + w))
            coche.mover(izq, der)                # sin marcador u objetivo: alto

            # 3) Dibujar para depurar
            salida = frame.copy()
            capa = salida.copy()
            for cual, r in porterias.items():    # zona de gol semitransparente
                if r:
                    cv2.rectangle(capa, (r[0], r[1]), (r[2], r[3]), colores_port[cual], -1)
            salida = cv2.addWeighted(capa, 0.25, salida, 0.75, 0)
            for cual, r in porterias.items():
                if r:
                    cv2.rectangle(salida, (r[0], r[1]), (r[2], r[3]), colores_port[cual], 2)
                    cv2.putText(salida, nombres_port[cual], (r[0] + 3, max(12, r[1] - 5)),
                                cv2.FONT_HERSHEY_SIMPLEX, 0.45, colores_port[cual], 1)
            if mouse["definiendo"] and mouse["p0"] and mouse["p1"]:     # rectángulo en curso
                cv2.rectangle(salida, mouse["p0"], mouse["p1"], colores_port[mouse["cual"]], 2)

            for id_, (centro, _, frente) in poses.items():
                p1 = (int(centro[0]), int(centro[1]))
                p2 = (int(frente[0]), int(frente[1]))
                if id_ == ID_CARRO:
                    color, etiqueta = (0, 255, 0), f"ID {id_} (yo)"
                elif es_amigo(id_):
                    color, etiqueta = (255, 255, 0), f"ID {id_} (companero)"
                elif es_enemigo(id_):
                    color, etiqueta = (0, 0, 255), f"ID {id_} (enemigo)"
                else:
                    color, etiqueta = (255, 0, 0), f"ID {id_}"
                cv2.circle(salida, p1, 6, color, -1)
                cv2.arrowedLine(salida, p1, p2, color, 2)
                cv2.putText(salida, etiqueta, (p1[0] + 8, p1[1] - 8),
                            cv2.FONT_HERSHEY_SIMPLEX, 0.45, color, 1)
            if objetivo:
                cv2.circle(salida, (int(objetivo[0]), int(objetivo[1])), 8, (0, 0, 255), 2)
                if carro:
                    cv2.line(salida, (int(carro[0][0]), int(carro[0][1])),
                             (int(objetivo[0]), int(objetivo[1])), (255, 0, 255), 1)
            if modo in ("pelota", "gol") and bola:
                cv2.circle(salida, bola, 12, (0, 255, 255), 2)

            if mouse["definiendo"]:
                estado = f"DIBUJA {nombres_port[mouse['cual']]}: arrastra el mouse (ESC cancela)"
            elif t_gol is not None and not marcha:
                estado = (f"GOL EN CONTRA a los {t_gol:.1f} s" if en_contra
                          else f"GOL! en {t_gol:.1f} s")
            else:
                estado = "MARCHA" if marcha else "PARO (g = arrancar)"
            if modo == "gol" and not mouse["definiendo"]:
                estado += f" | fase: {fase}"
                if marcha and t_inicio:
                    estado += f" | t={time.time() - t_inicio:.0f}/{TIEMPO_LIMITE}s"
                if not G:
                    estado += " | falta dibujar la porteria contraria (p)"
            if cede:
                estado += " | CEDE: un companero tiene la pelota"
            lineas = [f"{estado}",
                      f"modo: {modo} | FPS {fps:.0f}"
                      + ("" if coche.conectado else " | MODO PRUEBA"),
                      f"carro ID{ID_CARRO}: {'ok' if carro else 'NO visto'} | "
                      f"objetivo: {'ok' if objetivo else 'NO visto'}"]
            if e_dist is not None:
                lineas.append(f"dist={e_dist:.0f}px ang={math.degrees(e_ang):.0f}deg "
                              f"izq={izq} der={der}")
            if ahora - t_mensaje < 3:
                lineas.append(mensaje)
            for i, texto in enumerate(lineas):
                cv2.putText(salida, texto, (10, 20 + 20 * i),
                            cv2.FONT_HERSHEY_SIMPLEX, 0.5, (255, 255, 255), 1)
            cv2.putText(salida, "g arrancar | ESPACIO paro | m modo | p/o porterias | x cancha | c borrar | q salir",
                        (10, salida.shape[0] - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.4,
                        (255, 255, 255), 1)
            cv2.imshow("Control", salida)

            tecla = cv2.waitKey(1) & 0xFF
            if tecla == ord('q'):
                break
            elif tecla in (ord(' '), ord('s')):
                marcha = False
                coche.mover(0, 0)                # R6: paro inmediato
            elif tecla == 27:                    # ESC: cancelar el dibujo
                mouse.update(definiendo=False, arrastrando=False, listo=False)
            elif tecla == ord('g'):
                if modo == "gol" and not porterias["contraria"]:
                    modo = "pelota"
                    mensaje, t_mensaje = "Sin porteria: cambiando a modo PELOTA (N2)", ahora
                marcha = True
                mouse["definiendo"] = False
                fase, t_inicio, t_gol, en_contra = "alinear", time.time(), None, False
                pid_giro.reiniciar()
                pid_avance.reiniciar()
            elif tecla == ord('m'):
                modo = modos[(modos.index(modo) + 1) % len(modos)]
                marcha, fase = False, "alinear"
            elif tecla in (ord('p'), ord('o')):
                marcha = False
                coche.mover(0, 0)
                mouse.update(definiendo=True, cual="contraria" if tecla == ord('p') else "propia",
                             p0=None, p1=None, arrastrando=False, listo=False)
            elif tecla == ord('x'):              # cambio de cancha
                marcha = False
                coche.mover(0, 0)
                porterias["propia"], porterias["contraria"] = porterias["contraria"], porterias["propia"]
                guardar_porterias(porterias)
                mensaje, t_mensaje = "Cambio de cancha: porterias intercambiadas", ahora
            elif tecla == ord('c'):
                marcha = False
                coche.mover(0, 0)
                porterias["propia"] = porterias["contraria"] = None
                guardar_porterias(porterias)
                mensaje, t_mensaje = "Porterias borradas", ahora
    finally:
        coche.cerrar()                           # al salir: nunca dejar el carro andando
        cap.release()
        cv2.destroyAllWindows()


if __name__ == "__main__":
    try:
        main()
    except SystemExit as e:
        print(e)
    except Exception:
        traceback.print_exc()
    input("\nPrograma terminado. Presiona Enter para cerrar...")
```
- **`futbol_rc/config_camara.json`:** Almacena la configuración de la cámara empleada para la captura de video.
- **`futbol_rc/config_coche.json`:** Guarda los ajustes y parámetros asociados al coche en la cancha.
- **`futbol_rc/config_porteria.json`:** Define las referencias o coordenadas de la portería.
- **`futbol_rc/config_pelota.json`:** Contiene los rangos de color y umbrales para identificar la pelota.
- **`futbol_rc/requirements.txt`:** Lista las dependencias de Python necesarias para ejecutar los scripts.
- **`futbol_rc/LEEME.txt`:** Incluye las notas y guías de uso del paquete.
- **`futbol_rc/__pycache__/detectar_pelota.cpython-315.pyc`:** Bytecode compilado generado automáticamente por Python para acelerar la importación del módulo.
