# Protector Inteligente de Voltaje

**Murati Systems** · Prototipo de banco · ESP32 · C (ESP-IDF)

Sistema embebido que protege electrodomésticos y equipos sensibles contra
sobretensiones y subtensiones de la red eléctrica, cortando la carga con un relé
y reconectándola de forma segura.

---

## ⚠️ ADVERTENCIA DE SEGURIDAD

**Este proyecto es un prototipo de banco. No debe conectarse a la red eléctrica
(120/220 V) ni a cargas de potencia.**

- La tensión de red se **simula con un potenciómetro**.
- No se ha probado con red real, ni con aislamiento, fusibles o carcasa de seguridad.
- Trabajar con tensión de red puede causar descargas, incendios y daños a equipos.
- Si piensas replicarlo con tensión real, hazlo solo con asesoría de alguien con
  experiencia en electrónica de potencia y bajo tu propia responsabilidad.

---

## Qué hace

- Mide la tensión con el ADC de 12 bits del ESP32.
- Filtra la señal: mediana de 31 muestras, promedio móvil exponencial, zona muerta e histéresis de 3 V.
- Decide con una **máquina de estados** cuándo cortar y cuándo reconectar la carga.
- Permite elegir entre **cuatro perfiles**: Nevera, PC Gaming, Laboratorio/Sensible y Manual.
  Cada uno tiene sus propios límites de voltaje y tiempo de espera antes de reconectar
  (por ejemplo, la nevera espera 180 s para no forzar el compresor).
- Guarda la configuración y el historial de los últimos picos de falla en memoria Flash (NVS),
  y se conservan aunque se corte la energía.

## Qué lo diferencia de un protector comercial

Los protectores comunes usan un umbral fijo. Este permite ajustar los límites y los tiempos
según el equipo conectado, y se configura de tres formas:

1. Pantalla OLED con tres botones.
2. Página web local, desde el teléfono.
3. Aplicación de escritorio para Windows (C#/.NET 8).

## Diseño

- **Funciona sin internet ni nube.** Si no encuentra el router, crea su propia red WiFi.
- Servidor HTTP local protegido por clave.
- **La protección corre en una tarea independiente que arranca antes que la WiFi**,
  de modo que una falla de red nunca impide el corte.

## Diagrama de bloques


```mermaid
flowchart LR
    R[Tensión simulada<br/>potenciómetro] --> A[ADC 12 bits]
    A --> F[Filtrado<br/>mediana · EMA · zona muerta · histéresis]
    F --> M{Máquina de estados}
    M -->|fuera de rango| C[Corte de carga<br/>relé]
    M -->|dentro de rango y tiempo de espera cumplido| N[Carga conectada]
    P[Perfiles y límites<br/>Flash NVS] --> M
    UI[OLED + botones · Web · App Windows] --> P
    M --> H[Historial de fallas<br/>Flash NVS]
```

## Estado actual y próximos pasos

- [x] Prototipo de banco con tensión simulada
- [x] Perfiles configurables y persistencia en NVS
- [x] Configuración por OLED, web y aplicación de escritorio
- [ ] Medición de corriente alterna real con sensor ZMPT101B (valor RMS, calibración, offset)
- [ ] Medir el tiempo de respuesta del corte
- [ ] Etapa de potencia con aislamiento y protecciones (no iniciada)

## Contenido de este repositorio

Documentación, diagrama, fotos y video del prototipo funcionando.
El código fuente completo no es público; puede solicitarse a través del contacto de abajo.

## Contacto

Christian Murati · christian.murati.ing@gmail.com

## Licencia

Todos los derechos reservados © 2026 Christian Murati.
