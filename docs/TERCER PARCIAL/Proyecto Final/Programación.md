---
titulo: "Proyecto final — Programación"
autor: "Mariel Jocelyn Rosas Herrera"
---

# Proyecto final — Programación

## Qué debía lograr hoy

- [✅] Programar el ESP32 para controlar dos motores DC mediante el puente H TB6612FNG.
- [✅] Utilizar el marcador ArUco 6×6 para detectar la posición y la orientación del carrito.
- [✅] Hacer que la cámara detecte la pelota amarilla o naranja.
- [✅] Hacer que el carrito llegue a la pelota y la lleve hacia la portería.
- [✅] Reducir el error angular al girar y evitar movimientos excesivamente oscilantes.
- [✅] Utilizar la cámara de un teléfono para transmitir el video.

## Qué usé

- ESP32 DevKit con puerto USB-C.
- Arduino IDE o PlatformIO con el núcleo ESP32 3.x.
- Módulo puente H TB6612FNG.
- Cable USB-C para cargar el programa.
- DroidCam para transmitir la cámara del teléfono.
- Generador de marcadores ArUco.
- Python.
- OpenCV, NumPy y PySerial.
- Comunicación serial por Bluetooth.

Para preparar el entorno de Python, la plantilla indica instalar OpenCV con ArUco, NumPy y PySerial:

```bash
pip install opencv-contrib-python numpy pyserial
```

En macOS se puede usar `pip3`. El teléfono y la computadora deben estar conectados a la misma red Wi-Fi; la dirección del video de DroidCam se configura en `CAMARA`, y el puerto Bluetooth del ESP32 en `PUERTO_COM`.

## Qué hice y qué pasó (evidencia)

Aplicamos los conocimientos de las prácticas anteriores al carrito final. Desde Python detectamos el marcador ArUco que representa al robot, calculamos su centro y su orientación, y seleccionamos el punto delantero del carrito como punto de control.

También segmentamos una pelota naranja o amarilla por color HSV. Después calculamos su centro con los momentos de OpenCV. Con esas posiciones se calculan:

- El error del carrito respecto a la pelota.
- El error de la pelota respecto a la portería.
- El ángulo actual del marcador.
- El error angular entre la dirección del carrito y el destino.
- La velocidad lineal y la velocidad angular.
- La escala entre píxeles de la imagen y centímetros de la cancha.
- Si el robot debe ir a la pelota, rodearla o empujarla hacia la portería.

Durante las pruebas marcamos las esquinas de la cancha para transformar las posiciones de píxeles a coordenadas reales. Así se pueden limitar los movimientos a una zona física conocida y enviar la meta a una posición segura dentro del campo.

### Evidencia de las pruebas

![Prueba 1 — Estado del control del robot](../../recursos/imgs/prueba1.jpeg)

*La pantalla muestra el error, el ángulo, las velocidades de las ruedas, la escala y el estado de control.*

![Prueba 2 — Calibración de la cancha](../../recursos/imgs/prueba2.jpeg)

*Vista de la cancha y del carrito durante el proceso de calibración de las esquinas.*

![Prueba 3 — Detección de la pelota](../../recursos/imgs/prueba3.jpeg)

*La pelota aparece detectada y marcada en la imagen de la cámara.*

![Prueba 4 — Control y detección del carrito](../../recursos/imgs/prueba4.jpeg)

*Primera versión de prueba del control. Se mostraban el marcador, la pelota, el destino, el error y el estado `IR_A_PELOTA`.*

![Prueba 5 — Detección de la pelota](../../recursos/imgs/prueba5.jpeg)

*La cámara detecta el marcador del carrito y la pelota por color.*

![Prueba 6 — Prueba del detector](../../recursos/imgs/prueba6.jpeg)

*Captura de la cámara con el aviso de pelota detectada mientras se prueba el programa.*

![Máscara de la pelota](../../recursos/imgs/limpiar.jpeg)

*Vista de la máscara después del procesamiento: el fondo queda negro y la región detectada aparece en blanco.*

## Arquitectura del programa

El sistema completo se divide en varias partes:

| Parte | Función |
|-------|---------|
| Cámara de red | Recibe el video del celular y entrega el cuadro más reciente. |
| Detector ArUco | Obtiene el centro, las esquinas y la orientación del carrito. |
| Detector de pelota | Convierte el cuadro a HSV y busca el contorno circular del objeto. |
| Calibración de la cancha | Convierte coordenadas de píxeles a centímetros con una transformación de perspectiva. |
| Estados del juego | Decide si debe ir por la pelota, rodearla o empujarla. |
| Control PID | Calcula velocidad lineal y corrige el error de posición. |
| Control angular | Corrige la dirección del carrito hacia la meta. |
| Comunicación serial | Envía por Bluetooth las velocidades de ambas ruedas al ESP32. |

## Código completo del carrito autónomo

Este es el programa completo de Python compartido para la práctica. Los apartados siguientes explican sus partes principales. Antes de ejecutarlo, cambia `CAMARA` por la dirección de DroidCam de tu teléfono y `PUERTO_COM` por el puerto serial Bluetooth de tu ESP32.

[Abrir o descargar `robot_autonomo.py`](robot_autonomo.py)

```python
--8<-- "docs/TERCER PARCIAL/Proyecto Final/robot_autonomo.py"
```

## Calibración de la cancha y percepción

La cancha de referencia mide **216 × 175 cm**. Para compensar la perspectiva de la cámara, se marcan sus cuatro esquinas en la imagen en orden: arriba-izquierda, arriba-derecha, abajo-derecha y abajo-izquierda. Con esos puntos, OpenCV calcula una transformación de perspectiva entre píxeles y centímetros. Esto permite estimar posiciones sobre el piso y mantener el carrito y la meta dentro de los márgenes definidos.

La plantilla también tiene en cuenta que el marcador está elevado sobre el piso y que el centro de la pelota está a otra altura. Se corrigen esas posiciones con la altura de la cámara (aproximadamente **230 cm**) para reducir el error de perspectiva.

Para reconocer la portería se define una posición objetivo y un ancho aproximado. La prueba considera que hay gol cuando la posición de la pelota está dentro de la profundidad y el ancho configurados para esa zona. Al detectar gol, el programa detiene las ruedas; se puede reanudar con `r`.

## Código de detección de la pelota

La pelota se localiza mediante un rango HSV. El programa crea una máscara binaria, elimina ruido con erosión, recupera bordes con dilatación y obtiene el centro del contorno con momentos.

```python
def detectar_pelota(imagen):
    hsv = cv2.cvtColor(imagen, cv2.COLOR_BGR2HSV)
    mascara = cv2.inRange(hsv, HSV_BAJO, HSV_ALTO)
    mascara = cv2.erode(mascara, None, iterations=1)
    mascara = cv2.dilate(mascara, None, iterations=2)

    contornos, _ = cv2.findContours(
        mascara,
        cv2.RETR_EXTERNAL,
        cv2.CHAIN_APPROX_SIMPLE,
    )

    for contorno in sorted(contornos, key=cv2.contourArea, reverse=True):
        area = cv2.contourArea(contorno)
        if area < AREA_MIN_PELOTA:
            break

        perimetro = cv2.arcLength(contorno, True)
        circularidad = 4 * math.pi * area / (perimetro * perimetro)
        if circularidad < CIRCULARIDAD_MIN:
            continue

        momentos = cv2.moments(contorno)
        if momentos["m00"] != 0:
            cx = momentos["m10"] / momentos["m00"]
            cy = momentos["m01"] / momentos["m00"]
            return np.array([cx, cy]), mascara

    return None, mascara
```

Durante las pruebas se usó el siguiente rango como referencia:

```python
HSV_BAJO = np.array([10, 170, 150])
HSV_ALTO = np.array([22, 255, 255])
```

Estos valores corresponden a una pelota naranja detectada con una iluminación determinada. Deben recalibrarse si cambia la luz, el piso o el color real de la pelota.

## Posición y orientación del marcador

El centro del marcador representa la posición del eje del carrito. Como el punto que empuja es el hueco frontal, se calcula un punto separado del centro.

```python
def obtener_pose_aruco(esquinas):
    puntos = esquinas.reshape(4, 2)
    centro = puntos.mean(axis=0)
    frente = (puntos[0] + puntos[1]) / 2.0

    theta = math.atan2(
        centro[1] - frente[1],
        frente[0] - centro[0],
    )
    return centro, frente, normalizar_angulo(theta)


def obtener_frente_robot(centro, theta):
    distancia = OFFSET_FRENTE_CM * PIXELES_POR_CM
    return np.array([
        centro[0] + distancia * math.cos(theta),
        centro[1] - distancia * math.sin(theta),
    ])
```

El ángulo se corrige con el desfase real del marcador. En el carrito se verificó en una foto que el lado superior del ArUco apunta hacia el hueco frontal.

## Control de posición con PID

El error de posición se expresa en centímetros y se usa para obtener las velocidades de los dos ejes:

```python
error_anterior = np.zeros(2)
integral = np.zeros(2)
tiempo_anterior = None


def pid_posicion(error):
    global error_anterior, integral, tiempo_anterior

    ahora = time.monotonic()
    derivada = np.zeros(2)

    if tiempo_anterior is not None:
        dt = ahora - tiempo_anterior
        if dt > 1e-3:
            derivada = (error - error_anterior) / dt
            integral += error * dt
            integral = np.clip(integral, -LIMITE_INTEGRAL, LIMITE_INTEGRAL)

    error_anterior = error.copy()
    tiempo_anterior = ahora

    velocidad = Kp * error + Ki * integral + Kd * derivada
    return velocidad[0], velocidad[1]
```

En las pruebas se usaron valores iniciales de `Kp = 1.5`, `Ki = 0.0` y `Kd = 0.0`. El carro comenzó con control principalmente proporcional y después se afinó el control angular.

## Estados para alcanzar y empujar la pelota

El programa administra dos estados principales:

- `IR_A_PELOTA`: coloca el frente del carrito detrás o hacia la pelota.
- `CON_PELOTA`: dirige la pelota hacia la portería sin soltarla.

Si la pelota está alineada con el carro y la portería, el robot puede lanzarse directamente hacia ella. Si está en una posición donde empujarla directamente haría que el carro la desalineara, calcula un punto lateral y rodea la pelota hasta quedar detrás.

```python
def elegir_meta(boca, pelota, centro):
    global estado, lanzando

    if estado == "CON_PELOTA":
        if distancia_cm(boca, pelota) > DIST_PERDIDA_CM:
            estado = "IR_A_PELOTA"
            reiniciar_pid()
        else:
            return np.array(PORTERIA, dtype=float)

    if distancia_cm(boca, pelota) < DIST_CAPTURA_CM:
        estado = "CON_PELOTA"
        reiniciar_pid()
        return np.array(PORTERIA, dtype=float)

    angulo = angulo_pelota_porteria(centro, pelota)
    if angulo < ANGULO_LANZARSE_RAD:
        lanzando = True
    elif angulo > math.radians(100):
        lanzando = False

    if lanzando or not RODEAR:
        return pelota

    return punto_rodeo(centro, pelota)
```

## Velocidad angular y velocidades de las ruedas

Para convertir las velocidades al carrito se usa cinemática diferencial:

```text
velocidad_izquierda = (V - L * w) / R
velocidad_derecha = (V + L * w) / R
```

Donde:

- `V` es la velocidad lineal del carrito.
- `w` es la velocidad angular.
- `L` es la mitad de la distancia entre ruedas.
- `R` es el radio de las ruedas.

El programa limita ambas velocidades y aplica una rampa para que los motores no reciban cambios bruscos. La rampa calcula el tiempo transcurrido y limita cuánto puede cambiar cada rueda en ese intervalo:

```python
ruedas_anteriores = [0.0, 0.0]
tiempo_rampa = None


def aplicar_rampa(izquierda, derecha):
    global ruedas_anteriores, tiempo_rampa

    ahora = time.monotonic()
    dt = 0.05 if tiempo_rampa is None else limitar(ahora - tiempo_rampa, 0.0, 0.2)
    tiempo_rampa = ahora
    paso = ACELERACION_MAX * dt
    nuevas = []

    for objetivo, actual in zip((izquierda, derecha), ruedas_anteriores):
        nuevas.append(actual + limitar(objetivo - actual, -paso, paso))

    ruedas_anteriores[:] = nuevas
    return nuevas[0], nuevas[1]
```

El código también permite calibrar automáticamente si los motores están conectados al revés o si el signo de avance no coincide con el frente del ArUco.

## Comunicación con el ESP32

El programa envía las velocidades por el puerto serial en el formato que recibe el microcontrolador:

```python
def enviar_bt(bt, izquierda, derecha):
    if INTERCAMBIAR_RUEDAS:
        izquierda, derecha = derecha, izquierda

    izquierda *= SIGNO_AVANCE
    derecha *= SIGNO_AVANCE
    izquierda = limitar(izquierda, -10.0, 10.0)
    derecha = limitar(derecha, -10.0, 10.0)

    mensaje = f"{izquierda:.2f},{derecha:.2f}\n"
    bt.write(mensaje.encode("ascii"))
```

El ESP32 debe leer cada línea serial, separar los valores con una coma y convertirlos a señales PWM para el puente H.

## Parámetros usados durante las pruebas

| Parámetro | Valor de prueba |
|-----------|-----------------|
| Longitud de la cancha | 216 cm |
| Ancho de la cancha | 175 cm |
| Altura de cámara | 230 cm |
| Tamaño del marcador | 10 cm |
| Mitad de la distancia entre ruedas `L` | 8.25 cm |
| Radio de rueda `R` | 3.25 cm |
| Offset del frente `OFFSET_FRENTE_CM` | 8.1 cm |
| Velocidad lineal máxima | 18 cm/s |
| Velocidad angular máxima | 3 rad/s |
| Velocidad máxima de rueda | 10 rad/s |
| Periodo de envío Bluetooth | 0.05 s |
| Memoria de detección | 0.6 s |

Estos valores deben recalibrarse según el piso, la batería, la cámara y el tamaño real de las ruedas.

La plantilla usa además una tolerancia de llegada de **2 cm**, un margen de **12 cm** para el carrito respecto al borde y una velocidad de giro en pulsos cortos con pausas para esperar la actualización de la cámara. Estos parámetros ayudan a evitar que el retardo del video produzca correcciones exageradas.

## Controles de teclado

| Tecla | Función |
|-------|---------|
| `k` | Marca las cuatro esquinas reales de la cancha; el carrito se mantiene detenido mientras se calibra. |
| Clic izquierdo | Cambia el destino de la pelota o la portería. |
| Clic derecho | Cambia el centro de la cancha virtual. |
| `c` | Repite la calibración automática de los motores. |
| `a` | Activa o desactiva el autoajuste de ganancias. Está desactivado inicialmente. |
| `f` | Invierte el frente del marcador 180 grados. |
| `r` | Reanuda el juego después de un gol y reinicia el estado de control. |
| Espacio | Envía una orden de paro inmediato. |
| `q` | Termina el programa. |

El programa también se detiene si no se ha calibrado la cancha, si se está marcando el campo, si se detecta un gol o si faltan el marcador o la pelota para calcular el movimiento. Si la cámara deja de enviar imágenes durante varios intentos, finaliza el ciclo; al cerrar normalmente, envía velocidades cero y cierra el puerto serial.

## Juego en equipo (función opcional)

La plantilla contempla un segundo marcador mediante `ID_COMPANERO`. Si se configura, compara la distancia de cada carrito a la pelota: el más cercano ataca y el otro puede colocarse en defensa. Si las distancias son casi iguales, usa el ID menor como desempate. En la configuración compartida, `ID_COMPANERO = None`, así que esta opción no se activa hasta asignar el ID y probarla con otro carrito.

## Autoajuste de parámetros

El autoajuste está desactivado de inicio. Al activarlo con `a`, el programa observa el error angular y la distancia a la meta: si detecta oscilación reduce la ganancia angular proporcional y aumenta gradualmente la derivativa; si gira o avanza demasiado lento puede aumentar las ganancias correspondientes. Cada ajuste se informa en la consola. Se debe probar primero con el ajuste automático apagado y velocidades seguras.

## Qué falló y cómo lo resolví

- **Síntoma:** Se generaba mucho error en la velocidad angular.
- **Cómo lo encontré:** Cuando el carrito avanzaba realizaba giros u oscilaciones muy pronunciadas.
- **Solución:** Bajé la velocidad de giro, tomé en cuenta el retraso de la cámara y agregué pausas breves después de girar o avanzar. También cambié el movimiento para que no estuviera girando todo el tiempo y añadí una zona muerta angular.

- **Síntoma:** El carrito podía perder momentáneamente la pelota o el marcador.
- **Cómo lo encontré:** La luz, la red Wi-Fi o el retraso del video hacía que algunas posiciones no fueran detectadas.
- **Solución:** Guardé la última posición conocida durante 0.6 segundos y añadí una estimación básica de la pose usando las velocidades anteriores de las ruedas.

- **Síntoma:** El carrito podía acercarse al borde de la cancha.
- **Cómo lo encontré:** La meta o la pelota estaban cerca de una pared y el punto calculado quedaba fuera del campo.
- **Solución:** Convertí las posiciones a centímetros y limité las metas con márgenes respecto a los bordes.

- **Síntoma:** Los motores podían recibir cambios bruscos.
- **Cómo lo encontré:** Al cambiar rápido de una velocidad a otra, el carro comenzaba a girar o avanzar con jalones.
- **Solución:** Implementé una rampa de aceleración para aumentar o disminuir gradualmente la velocidad de cada rueda.

- **Síntoma:** El sentido físico de los motores podía no coincidir con el sentido esperado.
- **Cómo lo encontré:** Al pedir avance o giro, el carrito podía moverse hacia atrás o girar al lado contrario.
- **Solución:** Agregué una calibración automática que observa el movimiento del ArUco y ajusta `SIGNO_AVANCE` e `INTERCAMBIAR_RUEDAS`.

## Qué aprendí

Aprendí que para que un robot actúe por sí mismo debe medir el error continuamente y corregirlo. El marcador ArUco permite conocer dónde está el carrito y hacia dónde apunta. La segmentación por HSV permite localizar la pelota y la transformación de perspectiva permite relacionar los píxeles con una distancia real.

También comprendí que la velocidad angular es igual de importante que la velocidad lineal: si el carrito gira demasiado, el movimiento se vuelve inestable; si gira demasiado poco, tarda en alinearse. Finalmente aprendí que controlar el carro no depende solo del PID: hace falta limitar bordes, suavizar arranques, recordar posiciones perdidas y definir estados claros para ir por la pelota y empujarla.

## Siguiente paso

Terminar de calibrar el error de velocidad angular, mejorar la detección de la pelota y ajustar el movimiento hasta conseguir que el carrito alcance la pelota y la empuje repetidamente hacia la portería.
