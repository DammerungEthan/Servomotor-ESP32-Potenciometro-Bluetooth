<div align="center">

# 🦾 Servomotor SG90 con ESP32

**Controla un servo de 0° a 180° girando una perilla o desde tu celular**

![ESP32](https://img.shields.io/badge/ESP32-WROOM--32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino_IDE-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![Bluetooth](https://img.shields.io/badge/Bluetooth_Cl%C3%A1sico-0082FC?style=for-the-badge&logo=bluetooth&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

[Conexiones](#-conexiones) · [Instalación](#-instalación) · [Uso por Bluetooth](#-control-por-bluetooth) · [Consideraciones](#%EF%B8%8F-consideraciones)

</div>

---

## ✨ Dos formas de control

| 🎛️ Potenciómetro | 📱 Bluetooth |
|---|---|
| Gira la perilla y el servo sigue el movimiento. | Envía un ángulo desde un celular Android. |
| [`servo_potenciometro.ino`](servo_potenciometro.ino) | [`servo_bluetooth.ino`](servo_bluetooth.ino) |

> [!IMPORTANT]
> Cada método tiene su propio programa. Carga **solo uno a la vez** en el ESP32.

## 🧰 Materiales

- Placa ESP32 (ESP32-WROOM-32)
- Servomotor SG90
- Fuente externa regulada de 5 V
- Cables jumper y protoboard
- Potenciómetro *(solo para el control con perilla)*
- Celular Android *(solo para el control Bluetooth)*

## 🔌 Conexiones

> Los diagramas son esquemáticos: la posición de los pines cambia según el modelo de placa. Guíate por el nombre impreso en cada pin.

### 🎛️ Con potenciómetro

<p align="center">
  <img src="images/conexion_potenciometro.png" alt="Diagrama de conexión: potenciómetro en GPIO 34, servo en GPIO 18 y fuente externa de 5 V con GND común" width="850">
</p>

### 📱 Con Bluetooth

<p align="center">
  <img src="images/conexion_bluetooth.png" alt="Diagrama de conexión: celular enlazado por Bluetooth al ESP32, servo en GPIO 18 y fuente externa de 5 V con GND común" width="850">
</p>

### 📋 Tabla de pines

| Componente | Cable / Terminal | Conexión |
|---|---|---|
| Servo SG90 | 🟤 Marrón (GND) | GND común |
| Servo SG90 | 🔴 Rojo (VCC) | Fuente externa de 5 V |
| Servo SG90 | 🟠 Naranja (señal) | GPIO 18 |
| Potenciómetro | Terminal central | GPIO 34 |
| Potenciómetro | Terminal exterior | GND |
| Potenciómetro | Terminal exterior | 3.3 V |

## 🚀 Instalación

1. Instala el [Arduino IDE](https://www.arduino.cc/en/software).
2. Agrega el soporte para placas **esp32** (de Espressif Systems) desde el Gestor de placas.
3. Instala la librería **ESP32Servo** desde el Gestor de librerías.
4. Abre el programa que quieras usar, selecciona tu placa y puerto, y súbelo.

> [!TIP]
> Abre el Monitor Serie a **9600 baudios** para ver las lecturas y los ángulos.

## 📱 Control por Bluetooth

Se usa la aplicación [Arduino Bluetooth Controller](https://play.google.com/store/search?q=arduino+bluetooth+controller&c=apps).

1. Carga `servo_bluetooth.ino` en el ESP32.
2. Deja el ESP32 encendido y activa el Bluetooth del celular.
3. Abre la aplicación.
4. Selecciona **Plugins** para acceder a los dispositivos Bluetooth.
5. Busca `ESP32_Servo` y conéctate.
6. Entra en **Terminal**.
7. Escribe un número entre `0` y `180`.
8. Envíalo con el botón de envío o con Enter.

### 🎮 Comandos

Puedes enviar cualquier número entero de `0` a `180`. Los valores mayores se ignoran.

| Envías | El servo se mueve a |
|:---:|:---:|
| `0` | 0° |
| `45` | 45° |
| `90` | 90° *(posición inicial)* |
| `135` | 135° |
| `180` | 180° |

El ESP32 responde `Angulo recibido: <valor>` para confirmar cada movimiento.

## ⚠️ Consideraciones

- Alimenta el servo con una **fuente externa regulada de 5 V**.
- Une el **GND de la fuente con el GND del ESP32** (tierra común).
- Conecta el potenciómetro a **3.3 V, no a 5 V**: los pines del ESP32 no toleran 5 V.
- Si intercambias los terminales exteriores del potenciómetro, solo cambia el sentido de giro.
- El Bluetooth es clásico (SPP): funciona en el ESP32-WROOM-32, pero no en modelos como ESP32-S2, S3 o C3.

## 📂 Estructura del proyecto

```text
├── images/
│   ├── conexion_potenciometro.png
│   └── conexion_bluetooth.png
├── servo_potenciometro.ino
├── servo_bluetooth.ino
└── README.md
```
