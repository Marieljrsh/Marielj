---
titulo: "Proyecto final — Código QR y control del carrito"
autor: "Mariel Jocelyn Rosas Herrera"
---

# Proyecto final — Código QR

## Qué debía lograr hoy

- [✅] Conectar un control de Xbox al ESP32 por Bluetooth.
- [✅] Mover el carrito con el joystick izquierdo.
- [✅] Cambiar la velocidad con los botones.
- [✅] Detener el carrito si se pierde la conexión.

## Qué usé

- ESP32 con Bluetooth integrado.
- Driver de motores TB6612FNG (puente H) y dos motorreductores TT.
- Portapilas 4AA con interruptor para los motores.
- Power bank de 5 V para el ESP32.
- Marcador ArUco 6×6.
- Cámara y computadora con Python y OpenCV para la detección autónoma.
- Control de Xbox para el control manual por Bluetooth.

## Qué hice y qué pasó (evidencia)

![Marcador ArUco del carrito, imagen qr 889](../../recursos/imgs/qr%20889.jpeg)

*Marcador ArUco 6×6 colocado en el carrito para que la cámara pueda identificarlo.*

En la parte superior de la carcasa colocamos un marcador ArUco 6×6, centrado sobre el eje de las ruedas. El marcador permite identificar al carrito y estimar su posición y orientación dentro de la cancha.

En las pruebas de conducción autónoma, una cámara colocada sobre la cancha detectó el marcador y la pelota por su color. Programamos el procesamiento en Python con OpenCV, en Visual Studio Code. El programa analiza las imágenes, calcula la distancia y el ángulo entre el frente del carrito y la pelota, y transforma esa información en velocidades para las ruedas.

Las velocidades se envían por Bluetooth al ESP32, que controla los motores mediante el TB6612FNG. El carrito puede orientarse hacia la pelota, controlarla con el hueco frontal y llevarla al destino seleccionado en la pantalla, manteniéndose dentro de los límites de la cancha establecidos para esta prueba: **336 × 245 cm**.

Además, los objetivos de esta sesión incluyen el control manual con un mando de Xbox: usar el joystick izquierdo para mover el carrito, cambiar la velocidad con los botones y detenerlo cuando se pierda la conexión. Este modo manual es distinto del control autónomo por cámara descrito arriba.

> **Nota sobre el marcador:** el nombre de la foto y la lista de materiales indican 889, mientras que la descripción original menciona el identificador 899. Hay que confirmar cuál es el ID configurado en el detector para que coincida con el marcador impreso.

## Qué falló y cómo lo resolví

- **Síntoma:** El marcador no se detectaba y la cámara no mostraba la identificación.
- **Cómo lo encontré:** El detector no reconocía el patrón del marcador durante la prueba.
- **Solución:** Mejoramos la calidad de impresión para que el patrón quedara más nítido y pudiera detectarse mejor con la cámara.

## Qué aprendí

Aprendí que un marcador ArUco permite que la cámara identifique al carrito y estime su posición y orientación. Con esa información, el programa puede calcular errores y convertirlos en instrucciones para las ruedas. También entendí que el control manual por mando y el control autónomo por cámara son formas distintas de manejar el mismo carrito.
La calidad de impresión del marcador y la conexión Bluetooth influyen en que el sistema funcione como se espera.

## Siguiente paso

Seguir probando el carrito y participar en la competencia.
