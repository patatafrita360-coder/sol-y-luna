# Sol y Luna — Efemérides Astronómicas (PWA)

Aplicación web estática e instalable (PWA) para el cálculo local y 100 % offline de efemérides solares y lunares, brújula astronómica en vivo y mapa celeste con modo Cámara AR.

## Funciones

- **Portada**: visor instrumental del cielo (00:00–24:00), posición solar y lunar en tiempo real, aspecto lunar orientado, crepúsculos y estación actual.
- **Brújula**: rosa de los vientos astronómica en vivo con rumbo del dispositivo, guía hacia el Sol y la Luna y telemetría. En iPhone Safari incluye autorización explícita de sensores (`DeviceOrientationEvent.requestPermission()`).
- **Cielo**: catálogo estelar Hipparcos J2000 (mag ≤ 5,0), 88 constelaciones IAU, Cúpula 360°, Horizonte en 1.ª persona y Cámara AR (`getUserMedia` con `playsinline` y pantalla completa compatible con iPhone Safari).
- **Hoy, Velocidades, Anual y Fases y Datos**: curvas analíticas HiDPI, bóvedas polares, calendario anual de fases lunares exactas y exportación CSV / Excel.

## Ubicación y privacidad

- Arranca siempre en **Madrid (El Retiro)** (`40.4153, -3.6844`, `Europe/Madrid`) con la hora actual en vivo.
- El GPS solo se consulta cuando se pulsa explícitamente el botón **GPS**; no se envía ningún dato a servidores externos.
- Todo el cálculo astronómico se ejecuta localmente en el navegador.

## Instalación en iPhone

1. Abre la URL HTTPS en Safari.
2. Pulsa **Compartir** → **Añadir a pantalla de inicio**.
3. Abre la app desde su icono y acepta los permisos de ubicación, movimiento/orientación o cámara cuando los necesites.
