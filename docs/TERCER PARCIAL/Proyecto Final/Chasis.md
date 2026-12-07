---
titulo: "Proyecto final — Chasis"
autor: "Mariel Jocelyn Rosas Herrera"
---

# Proyecto final — Chasis

## Qué debía lograr hoy

- [✅] Mejorar el diseño y la base del carrito.
- [✅] Preparar e imprimir el marcador para la detección con cámara.
- [✅] Organizar los componentes en el interior del carrito.

## Qué usamos

- Impresora 3D y filamento PLA: verde para la base y los soportes.
- Pintura naranja para la carcasa.
- Software de diseño 3D Onshape.
- Laminador BambuLab.
- 2 motorreductores amarillos tipo TT.
- 2 llantas de goma.
- 1 rueda loca de apoyo.
- Portapilas 4AA con interruptor de 3 posiciones.
- Power bank de 5 V y cable USB.
- ESP32 en protoboard.
- Módulo controlador de motores (puente H).
- Cables jumper, tornillos y tuercas.
- Cinta doble cara y cinta aislante.
- Celular para mostrar el marcador de detección.

## Qué hice y qué pasó (evidencia)

### 1. Diseño e impresión 3D del chasis

Trabajamos en Onshape, dentro del documento **“Carro final”**, y dividimos el diseño en tres piezas: los soportes de los motores, la base y la carcasa. Después preparamos las piezas en BambuLab y las imprimimos en PLA. La base y los soportes son verdes.

Para sujetar los motorreductores TT, descargamos un modelo 3D, lo importamos a Onshape y lo adaptamos a nuestras medidas. Así evitamos diseñar desde cero una geometría que necesita ajustes precisos.

La base la diseñamos nosotros. Es una placa plana con esquinas achaflanadas y recortes laterales para alojar las llantas. Tiene perforaciones para fijar los soportes de los motores y la rueda de apoyo. En las esquinas también tiene resaltes que permiten encajar la base con la carcasa.

La carcasa cubre y protege la electrónica. Incluye el espacio para el portapilas y un lugar fijo para el interruptor en la parte trasera. La pintamos de naranja para distinguir el carrito de la pelota verde y reducir posibles confusiones durante la detección por cámara.

![Chasis del carrito con el marcador de detección](../../recursos/imgs/Chasis_1.jpeg)

*Vista de la parte superior del chasis, con el interruptor y el marcador para la cámara. El patrón de la foto es un marcador ArUco, no un código QR convencional.*

### 2. Alimentación de los motores

Para alimentar los motores usamos un portapilas 4AA, que puede entregar más corriente que una sola pila y permite que el carrito se mueva con más fuerza. El interruptor está montado en un espacio fijo de la carcasa, por lo que queda firme y accesible.

### 3. Alimentación y conexiones del control

El ESP32 se alimenta con una power bank de 5 V mediante un cable USB, independiente de la alimentación de los motores. El ESP32 está montado en una protoboard junto con el módulo controlador de motores, y ambos se conectan mediante cables jumper.

![Interior del carrito](../../recursos/imgs/Intestinos%20de%20carrito.jpeg)

*Vista del interior con los componentes electrónicos, los motores y el cableado.*

### 4. Integración y distribución de componentes

Integramos los componentes en el chasis. Los motorreductores quedan en sus soportes, uno a cada lado, con las llantas hacia afuera. La protoboard con el ESP32 se fija a la base con cinta doble cara y el portapilas queda en la parte trasera. La distribución deja el interruptor accesible y mantiene los componentes dentro de la carcasa.

![Carrito armado](../../recursos/imgs/Foto%20cute%20carrito.jpeg)

*El carrito terminado con el marcador montado en la carcasa.*

### Componentes del carrito

| Pieza | Material | Cantidad | Función |
|-------|----------|----------|---------|
| Base | PLA verde | 1 | Soporta la electrónica, los motores y la rueda de apoyo. |
| Carcasa | PLA pintado de naranja | 1 | Protege la electrónica y aloja el portapilas y el interruptor. |
| Soporte de motor | PLA verde | 2 | Fija cada motorreductor a la base. |
| Motorreductor TT | — | 2 | Proporciona la tracción. |
| Llanta de 65 mm | Goma y plástico | 2 | Hace contacto con el piso y permite el desplazamiento. |
| Rueda loca de apoyo | Metal | 1 | Da apoyo y permite que el carrito gire. |
| Portapilas 4AA con interruptor | — | 1 | Alimenta los motores y permite encenderlos o apagarlos. |
| Power bank de 5 V | — | 1 | Alimenta el ESP32. |
| ESP32 con protoboard | — | 1 | Ejecuta el control del carrito. |
| Módulo controlador de motores | — | 1 | Permite controlar los motores desde el ESP32. |
| Marcador ArUco | Papel impreso | 1 | Ayuda a identificar y localizar el carrito con la cámara. |

## Qué falló y cómo lo resolví

No hubo errores importantes durante el armado. La experiencia del primer proyecto nos ayudó a mejorar el diseño y a organizar mejor los componentes en esta versión.

## Qué aprendí

Aprendí que siempre se puede mejorar un chasis y que el diseño no termina cuando las piezas ya están impresas. También importa dónde quedan los motores, la electrónica, la batería y el interruptor. Separar y ordenar los componentes facilita el armado y deja el carrito listo para integrar la programación.

## Siguiente paso

Realizar la programación para que el carrito pueda moverse por su cuenta, detectar los objetos con la cámara y usar esos datos para decidir cómo avanzar.
