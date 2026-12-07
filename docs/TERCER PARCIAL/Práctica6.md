---
titulo: "Sesión 7 — Control PID 101"
autor: "Mariel Jocelyn Rosas Herrera"
---

# Práctica 6 — Sesión 7: Control PID 101

## Qué debía lograr hoy

- [✅] Comprender el funcionamiento del controlador PID.
- [✅] Identificar la función de sus tres componentes: proporcional, integral y derivativo.
- [✅] Aprender cómo se aplican para controlar sistemas mediante Arduino.
- [✅] Relacionar el cálculo del error con el teorema de Pitágoras y la velocidad angular.

## Qué usé

- Teorema de Pitágoras para calcular distancias a partir de coordenadas.
- Fórmula del controlador PID.
- Cálculo de velocidad angular.
- Arduino.

## Qué hice y qué pasó (evidencia)

Un controlador PID compara el valor deseado con el valor medido y usa esa diferencia para corregir el sistema:

```text
error = referencia - medición
```

La corrección se calcula combinando tres componentes:

```text
salida = Kp · error + Ki · integral(error) + Kd · derivada(error)
```

| Componente | Qué aporta | Si no se ajusta bien puede causar |
|------------|------------|-----------------------------------|
| **P (proporcional)** | Reacciona directamente al error y determina qué tan rápido responde el sistema. | Oscilaciones o inestabilidad si la respuesta es demasiado fuerte. |
| **I (integral)** | Acumula el error en el tiempo y ayuda a eliminar el error permanente. | Respuesta lenta, sobreimpulso o saturación del integrador. |
| **D (derivativo)** | Responde a cómo cambia el error y ayuda a frenar o suavizar el movimiento. | Sensibilidad al ruido y una respuesta nerviosa. |

Para obtener la distancia entre dos puntos, se pueden comparar sus coordenadas con el teorema de Pitágoras:

```text
distancia = √((x₂ - x₁)² + (y₂ - y₁)²)
```

La velocidad angular describe cuánto cambia el ángulo durante un intervalo de tiempo:

```text
velocidad angular = cambio de ángulo / cambio de tiempo
```

![Diagrama del error angular y las velocidades del carrito](../recursos/imgs/prac6.jpeg)

*Esquema del carrito con las componentes de velocidad, el ángulo hacia la meta y la corrección angular.*

Se expresa normalmente en radianes por segundo. Estas cantidades permiten describir el error y el movimiento que el controlador debe corregir.

## Qué falló y cómo lo resolví

- **Síntoma:** Se me hicieron confusos los cálculos al integrar `Kp`, `Ki` y `Kd`.
- **Cómo lo encontré:** Mientras el profesor explicaba cómo integrarlos, no lograba relacionar esos valores con la corrección del sistema.
- **Solución:** Me explicaron que las ganancias se ajustan probando cómo responde el sistema y modificándolas según el resultado. Entendí que se puede empezar con valores de prueba y afinarlos de manera controlada, observando la respuesta y evitando oscilaciones o sobreimpulso.

## Qué aprendí

Al programar un sistema para que actúe por su cuenta, siempre se debe considerar el error que puede cometer. El controlador mide ese error y calcula una corrección para responder cuando ocurre. También aprendí que las ganancias del PID afectan de manera distinta la respuesta y deben ajustarse observando el comportamiento del sistema.

## Siguiente paso

Aplicar esta teoría en un programa para que el carrito funcione de manera autónoma.
