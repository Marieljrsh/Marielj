---
fecha: 2026-10-23
autor: "Mariel Jocelyn Rosas Herrera"
---

# Proyecto Parte 1 — Control remoto del carrito

## Objetivos de la sesión

- [✅] Enlazar un control de Xbox con el ESP32 mediante Bluetooth
- [✅] Manejar el carrito con el stick izquierdo
- [✅] Elegir la velocidad con los botones del control
- [✅] Frenar el carrito si el control se desconecta
- [✅] Extra · Analizar la prioridad de movimientos y las limitaciones del programa

## Materiales

- ESP32 con Bluetooth integrado
- Control de Xbox con Bluetooth
- Librería `BLEGamepadClient`
- Driver de motores TB6612 (puente H) con dos motorreductores TT
- Portapilas 4AA con interruptor para los motores y power bank de 5 V para el ESP32
- Programa del carrito (código más abajo)

## Desarrollo y resultados

### Cómo funciona la conexión

El ESP32 actúa como cliente BLE y el control de Xbox como dispositivo al que se conecta. Para emparejarlos, mantuve presionado el botón de sincronización del control y, desde el programa, `controller.begin()` se encarga de buscarlo y enlazarse solo. Luego, en cada ciclo del `loop`, el ESP32 lee la posición del stick y el estado de los botones. Como el stick casi nunca queda exactamente en cero, los ejes se comparan contra una zona muerta de 0.4: si no la superan, se considera que el stick está en reposo y el carrito se detiene.

### Controles

| Entrada del control | Acción del carrito |
| ------------------- | ------------------ |
| Stick izquierdo ⬆️ | Avanza |
| Stick izquierdo ⬇️ | Retrocede |
| Stick izquierdo ➡️ | Gira a la derecha sobre su eje |
| Stick izquierdo ⬅️ | Gira a la izquierda sobre su eje |
| Stick suelto | Se detiene |
| Botón A | Velocidad lenta (170) |
| Botón B | Velocidad media (210, valor inicial al encender) |
| Botón X | Velocidad rápida (255) |
| Control desconectado | Se detiene (failsafe) |

### Orden de prioridad de los movimientos

El programa revisa las condiciones una por una y ejecuta solo la primera que se cumple:

| Prioridad | Condición | Resultado |
| --------- | --------- | --------- |
| 1 | Stick hacia adelante | Avanza |
| 2 | Stick hacia atrás | Retrocede |
| 3 | Stick a la derecha | Gira a la derecha |
| 4 | Stick a la izquierda | Gira a la izquierda |
| 5 | Ninguna | Alto |

Por eso, si el stick queda en diagonal, el carrito avanza o retrocede en línea recta y se ignora el giro. Si el stick responde al revés en el control, se cambia `ARRIBA_ES_POSITIVO` a `false`.

### Un ciclo del `loop`

1. Se declaran las banderas de movimiento en 0.
2. Se pregunta si el control sigue conectado. Si no, se apagan los motores y se vuelve a empezar.
3. Se leen el stick y los botones.
4. Se convierten los ejes en banderas usando la zona muerta.
5. Se actualiza la velocidad si se presionó A, B o X.
6. Se ejecuta el movimiento según la prioridad.
7. Se espera 20 ms antes del siguiente ciclo, es decir, unas 50 lecturas por segundo.

### Código

```cpp
#include <Arduino.h>
#include <BLEGamepadClient.h>

// Motor izquierdo (canal A del TB6612)
#define nAlto 17   // AIN1
#define nBajo 16   // AIN2
#define pwma  23   // PWMA
// Motor derecho (canal B del TB6612)
#define rAlto 19   // BIN1
#define rBajo 18   // BIN2
#define pwmb  22   // PWMB
// =====================================================

const bool ARRIBA_ES_POSITIVO = true;

// ----- Velocidades (botones A, B y X) -----
const int velA = 170;   // botón A: lenta
const int velB = 210;   // botón B: media
const int velX = 255;   // botón X: rápida
int vel = velB;

const float ZONA = 0.4;

XboxController controller;

// dir: 1 = adelante, -1 = atrás, 0 = alto
void motorIzq(int dir) {
  digitalWrite(nAlto, dir == 1  ? HIGH : LOW);
  digitalWrite(nBajo, dir == -1 ? HIGH : LOW);
  ledcWrite(pwma, dir == 0 ? 0 : vel);
}

void motorDer(int dir) {
  digitalWrite(rAlto, dir == 1  ? HIGH : LOW);
  digitalWrite(rBajo, dir == -1 ? HIGH : LOW);
  ledcWrite(pwmb, dir == 0 ? 0 : vel);
}

void alto() {
  motorIzq(0);
  motorDer(0);
}

void setup() {
  pinMode(rAlto, OUTPUT);
  pinMode(rBajo, OUTPUT);
  pinMode(nAlto, OUTPUT);
  pinMode(nBajo, OUTPUT);

  // PWM a 1 kHz, 8 bits (core ESP32 3.x)
  ledcAttachChannel(pwma, 1000, 8, 0);
  ledcAttachChannel(pwmb, 1000, 8, 1);

  alto();               // arranca detenido
  controller.begin();
}

void loop() {
  int adelante = 0, atras = 0, dere = 0, izq = 0;

  // FAILSAFE: sin control conectado -> detener
  if (!controller.isConnected()) {
    alto();
    delay(20);
    return;
  }

  XboxControlsState s;
  controller.read(&s);

  float ejeY = s.leftStickY;
  float ejeX = s.leftStickX;

  // Stick arriba = adelante, stick abajo = atrás
  if (ARRIBA_ES_POSITIVO) {
    if (ejeY >  ZONA) adelante = 1;
    if (ejeY < -ZONA) atras = 1;
  } else {
    if (ejeY < -ZONA) adelante = 1;
    if (ejeY >  ZONA) atras = 1;
  }

  // Stick a la derecha / izquierda
  if (ejeX >  ZONA) dere = 1;
  if (ejeX < -ZONA) izq = 1;

  // Botones A, B y X: velocidad
  if (s.buttonA) vel = velA;
  if (s.buttonB) vel = velB;
  if (s.buttonX) vel = velX;

  // Movimiento
  if (adelante) {
    motorIzq(1);  motorDer(1);
  } else if (atras) {
    motorIzq(-1); motorDer(-1);
  } else if (dere) {          // izquierda avanza, derecha retrocede
    motorIzq(1);  motorDer(-1);
  } else if (izq) {           // derecha avanza, izquierda retrocede
    motorIzq(-1); motorDer(1);
  } else {
    alto();
  }

  delay(20);
}
```

### Limitaciones del programa

- Los movimientos son de todo o nada: pasada la zona muerta de 0.4, el motor recibe la misma velocidad sin importar cuánto se incline el stick. El joystick entrega valores continuos, pero el código solo usa si pasaron o no el umbral.
- No hay curvas: como el programa da prioridad a avanzar y retroceder, el carrito nunca avanza girando a la vez.
- `vel` es una sola variable para los dos motores, así que no se puede dar más velocidad a un lado que al otro.
- La velocidad no cambia mientras no se presione A, B o X; no hay un botón para frenar de golpe distinto al de soltar el stick.
- El failsafe solo cubre la pérdida de conexión. Si el control sigue conectado pero se traba con el stick inclinado, el carrito sigue moviéndose.
- La zona muerta de 0.4 es amplia: evita movimientos accidentales, pero también quita sensibilidad al empezar a mover el stick.

## Problemas encontrados y cómo los resolví

-