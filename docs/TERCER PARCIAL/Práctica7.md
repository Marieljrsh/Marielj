---
titulo: "Sesión 8 — Detección de marcadores ArUco"
autor: "Mariel Jocelyn Rosas Herrera"
---

# Práctica 7 — Sesión 8: Detección de marcadores ArUco

## Qué debía lograr hoy

- [✅] Identificar la posición y orientación del marcador ArUco con la cámara.
- [✅] Usar OpenCV para detectar y seguir el marcador en el video.
- [✅] Calcular la diferencia entre la posición actual y la posición deseada.
- [✅] Aplicar un controlador PID para corregir el movimiento del carrito.
- [✅] Enviar instrucciones al ESP32 para controlar los motores.
- [✅] Comprender cómo la detección continua forma un sistema de control de lazo cerrado.

## Qué usé

- Python y OpenCV.
- Una cámara web.
- Marcadores ArUco de un diccionario 6×6.
- NumPy y PySerial para procesar coordenadas y comunicarme por un puerto serial.
- ESP32, controlador de motores y el carrito.

> Los marcadores ArUco no son códigos QR convencionales: son marcadores fiduciales que permiten identificar una etiqueta y localizarla dentro de la imagen.

## Qué hice y qué pasó (evidencia)

Empecé probando la detección del contenido del QR y de los identificadores ArUco. Después agregué el cálculo del centro de cada marcador y del QR en coordenadas de píxeles. En la prueba de control se detectó el marcador **42**, se calculó su orientación y se dibujó una línea entre su centro y el punto de referencia para visualizar el error.

![Detección de varios marcadores ArUco](../recursos/imgs/Arucos.jpeg)

*Se muestran varios identificadores y los centros calculados por el detector.*

![Detección del marcador ArUco 42](../recursos/imgs/punto_aruco.jpeg)

*El marcador 42 aparece delimitado y su centro se muestra en coordenadas de la imagen.*

![Cálculo del ángulo theta del marcador](../recursos/imgs/thetha.jpeg)

*El programa calcula el ángulo theta del marcador ArUco y dibuja una línea para mostrar su orientación.*

![Punto de referencia de la imagen](../recursos/imgs/punto.jpeg)

*Se muestra el punto de referencia en la imagen; en esta captura no aparece un marcador detectado.*

![Centro del marcador y error respecto al punto de referencia](../recursos/imgs/puntoacódigo.jpeg)

*La línea conecta el centro detectado con el punto de referencia; también se muestran los errores en X y Y.*

El error de posición en cada eje se puede expresar como la diferencia entre el punto de referencia y el centro detectado:

```text
error_x = x_referencia - x_centro
error_y = y_referencia - y_centro
```

Si se necesita conocer la distancia directa entre ambos puntos, se puede combinar el error de X y el de Y con el teorema de Pitágoras:

```text
distancia = √(error_x² + error_y²)
```

El ciclo de control funciona así: la cámara mide la posición del marcador; el programa calcula el error y el PID genera una corrección para las ruedas; el ESP32 recibe las instrucciones y mueve el carrito. La cámara vuelve a medir su posición para calcular la siguiente corrección. Esa realimentación continua es lo que convierte el proceso en un lazo cerrado.

## Códigos

### Código 1 — Detector de QR y ArUco

Este programa detecta el contenido de un código QR y los identificadores de los marcadores ArUco visibles en la cámara. El diccionario de este primer ejemplo es `DICT_4X4_50`; debe coincidir con el marcador que se quiera detectar.

```python

qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(
    cv2.aruco.DICT_4X4_50
)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

try:
    while True:
        ret, frame = cap.read()
        if not ret:
            break

        data, points, _ = qr_detector.detectAndDecode(frame)
        if points is not None:
            pts = points.astype(int).reshape(-1, 1, 2)
            cv2.polylines(frame, [pts], True, (0, 255, 225), 2)

            if data:
                cv2.putText(
                    frame,
                    data,
                    tuple(pts[0, 0]),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.7,
                    (0, 255, 0),
                    2,
                )

        corners, ids, _ = aruco_detector.detectMarkers(frame)
        if ids is not None:
            cv2.aruco.drawDetectedMarkers(frame, corners, ids)
            for marker_id in ids.flatten():
                print("ArUco ID:", marker_id)

        cv2.imshow("QR + ArUco Detector", frame)
        if cv2.waitKey(1) & 0xFF == ord("q"):
            break
finally:
    cap.release()
    cv2.destroyAllWindows()
```

### Código 2 — Detector QR, error desde el centro y control PID

Esta versión encuentra el centro de un marcador ArUco, calcula el error respecto al centro de la imagen y usa sus componentes proporcional, integral y derivativa para calcular velocidades. También calcula la orientación del marcador y envía las velocidades de las ruedas por comunicación serial.

```python
import cv2
import math
import time
import serial
import numpy as np

# Centro de la imagen para una cámara de 640 x 480; ajústalo a la resolución real.
mx = 320
my = 240

error_x = 0.0
error_y = 0.0
error_x_anterior = 0.0
error_y_anterior = 0.0
integral_x = 0.0
integral_y = 0.0

kp = 2.0
kd = 1.0
ki = 0.5

# Parámetros geométricos: deben calibrarse para el carrito.
L = 15.0
r = 10.0
Kp_theta = 1.0
TARGET_MARKER_ID = 42
PORT = "COM3"  # Cámbialo por el puerto serial de la computadora.

qr_detector = cv2.QRCodeDetector()
aruco_dict = cv2.aruco.getPredefinedDictionary(
    cv2.aruco.DICT_6X6_50
)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

cap = cv2.VideoCapture(0)
if not cap.isOpened():
    raise RuntimeError("No se pudo abrir la cámara")

bt = None

try:
    bt = serial.Serial(PORT, 115200, timeout=1)
    tiempo_anterior = time.time()

    while True:
        ret, frame = cap.read()
        if not ret:
            break

        data, qr_points, _ = qr_detector.detectAndDecode(frame)
        if qr_points is not None:
            qr_corners = qr_points.reshape(4, 2)
            qr_cx, qr_cy = np.mean(qr_corners, axis=0).astype(int)
            qr_pts = qr_corners.astype(int).reshape(-1, 1, 2)
            cv2.polylines(frame, [qr_pts], True, (0, 255, 0), 2)
            cv2.circle(frame, (qr_cx, qr_cy), 5, (0, 0, 255), -1)
            cv2.putText(
                frame,
                f"QR: ({qr_cx}, {qr_cy})",
                (qr_cx + 10, qr_cy - 10),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.6,
                (0, 255, 0),
                2,
            )
            if data:
                cv2.putText(
                    frame,
                    data,
                    tuple(qr_pts[0, 0]),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.6,
                    (0, 255, 0),
                    2,
                )

        corners, ids, _ = aruco_detector.detectMarkers(frame)
        if ids is not None:
            cv2.aruco.drawDetectedMarkers(frame, corners, ids)

            for marker_id, corner in zip(ids.flatten(), corners):
                if int(marker_id) != TARGET_MARKER_ID:
                    continue

                pts = corner.reshape(4, 2)
                cx, cy = np.mean(pts, axis=0).astype(int)

                # El punto medio del borde superior representa el frente del marcador.
                frente_x, frente_y = (pts[0] + pts[1]) / 2
                theta_actual = math.atan2(cy - frente_y, cx - frente_x)

                error_x = mx - cx
                error_y = my - cy

                ahora = time.time()
                dt = ahora - tiempo_anterior
                tiempo_anterior = ahora

                if dt > 0:
                    derivada_x = (error_x - error_x_anterior) / dt
                    derivada_y = (error_y - error_y_anterior) / dt
                    integral_x += error_x * dt
                    integral_y += error_y * dt
                else:
                    derivada_x = 0.0
                    derivada_y = 0.0

                error_x_anterior = error_x
                error_y_anterior = error_y

                vx = kp * error_x + kd * derivada_x + ki * integral_x
                vy = kp * error_y + kd * derivada_y + ki * integral_y

                theta_deseado = math.atan2(vy, vx)
                diferencia_theta = (
                    theta_deseado - theta_actual + math.pi
                ) % (2 * math.pi) - math.pi
                omega = Kp_theta * diferencia_theta
                velocidad = math.hypot(vx, vy)

                velocidad_izquierda = (velocidad - L * omega) / r
                velocidad_derecha = (velocidad + L * omega) / r
                mensaje = f"{velocidad_izquierda},{velocidad_derecha}\n"
                bt.write(mensaje.encode("ascii"))

                cv2.line(
                    frame,
                    (int(frente_x), int(frente_y)),
                    (cx, cy),
                    (0, 127, 0),
                    2,
                    cv2.LINE_AA,
                )
                cv2.circle(frame, (cx, cy), 5, (0, 0, 255), -1)
                cv2.line(frame, (mx, my), (cx, cy), (127, 127, 127), 2)
                cv2.putText(
                    frame,
                    f"ID {marker_id}: ({cx}, {cy})",
                    (cx + 10, cy + 20),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.5,
                    (255, 0, 0),
                    2,
                )
                cv2.putText(
                    frame,
                    f"Theta: {theta_actual:.2f} rad",
                    (10, 80),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.5,
                    (255, 0, 0),
                    2,
                )
                print("Vx:", vx, "Vy:", vy)
                break

        cv2.circle(frame, (mx, my), 5, (0, 0, 255), -1)
        cv2.putText(
            frame,
            f"E_x: {error_x:.0f}, E_y: {error_y:.0f}",
            (10, 30),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.7,
            (255, 255, 0),
            2,
        )
        cv2.imshow("QR + ArUco Detector", frame)

        if cv2.waitKey(1) & 0xFF == ord("q"):
            break
finally:
    cap.release()
    if bt is not None:
        bt.close()
    cv2.destroyAllWindows()
```

**Notas antes de ejecutarlo:**

- El segundo código usa `DICT_6X6_50` y solo controla con el marcador cuyo ID coincide con `TARGET_MARKER_ID`.
- Para estas clases de ArUco se necesita una versión de OpenCV que incluya `cv2.aruco` y `ArucoDetector`.
- Cambia `PORT`, el centro `mx, my` y los parámetros `L`, `r`, `kp`, `ki` y `kd` según tu computadora, cámara y carrito.
- El código usa PySerial. Para que la conexión sea por Bluetooth, el ESP32 debe estar emparejado y aparecer como un puerto serial disponible; si no, `PORT` debe corresponder al puerto USB serial conectado.
- Las velocidades calculadas parten de coordenadas de imagen; las unidades y la escala deben calibrarse antes de usarlas para controlar motores.
- Abre el puerto serial una sola vez antes del ciclo. La sintaxis de comentarios de Python es `#`, y `math.atan2` necesita recibir las dos componentes `vy` y `vx`.
- Antes de probar el envío serial, verifica que el puerto, el formato del mensaje y los límites de velocidad coincidan con el programa del microcontrolador. Haz las primeras pruebas con las ruedas levantadas.

## Qué falló y cómo lo resolví

- **Síntoma:** No pude acceder a la cámara con la instalación de Python que tenía.
- **Cómo lo encontré:** Al ejecutar la prueba, la cámara no se abría ni cargaba el video.
- **Solución:** Descargué e instalé un componente adicional para habilitar el acceso a la cámara. En mi computadora Mac fue necesario usar una configuración distinta; no anoté el nombre exacto de ese componente.
- **Al pasar de la detección al control:** algunos detalles del primer borrador impedían ejecutar o calcular bien el movimiento. En la versión documentada usé `#` para comentarios de Python, pasé `vy` y `vx` por separado a `math.atan2` y abrí el puerto serial una sola vez, fuera del ciclo de cámara.

## Qué aprendí

Aprendí que la cámara puede darme la posición y orientación del marcador, no solo una imagen. Con esa información calculo el error entre dónde está y dónde quiero que esté. El PID convierte ese error en una corrección y el ESP32 puede usarla para mover los motores.
Al volver a medir después del movimiento, el carrito puede corregirse continuamente en un lazo cerrado.

## Siguiente paso

Aplicar lo aprendido al carrito: detectar la pelota y la portería, obtener sus posiciones en la imagen y calcular el error entre ellas. Después, usar el PID y enviar las instrucciones de movimiento al ESP32 para guiar el carrito hacia el objetivo.
