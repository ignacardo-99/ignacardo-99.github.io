# BILLE — Tu plata, tus decisiones (v3)

Aplicación web de bienestar financiero desarrollada con React, TypeScript, Vite, Tailwind CSS, Recharts y Lucide.

## Requisitos
- Node.js 20 o superior recomendado
- npm

## Cómo ejecutar
1. Descomprimí el proyecto.
2. Abrí una terminal dentro de la carpeta del proyecto (donde está `package.json`).
3. Ejecutá `npm install` (en PowerShell, si está bloqueado, usá `npm.cmd install`).
4. Ejecutá `npm run dev` (o `npm.cmd run dev`).
5. Abrí la URL local que indique Vite (normalmente `http://localhost:5173`).

## Qué incluye esta versión
- **Dashboard dinámico por período:** balance, ingresos, gastos, tasa de ahorro, evolución real en `Actividad financiera` y dos gráficos de torta simétricos (`De dónde vienen tus ingresos` y `En qué gastás`).
- **Modo privacidad:** botón en el encabezado para ocultar/mostrar todos los importes (`$ •••••`) con un clic.
- **Insights financieros dinámicos:** carrusel generado a partir de tus datos reales (alertas de presupuesto, categoría principal, distribución 50/30/20, gastos hormiga y meta más cercana).
- **Presupuestos mensuales y Termómetro 50/30/20:** topes por categoría con alertas visuales (verde / amarillo / rojo) y diagnóstico automático de Necesidades, Deseos y Ahorro.
- **Movimientos avanzados:** buscador, filtros por período/tipo/categoría/etiqueta, ordenamiento, edición en el lugar y detector automático de **gastos fijos** y **gastos hormiga** (con proyección anual).
- **Objetivos de ahorro:** modal propio para sumar aportes (con montos rápidos y opción de registrar el aporte en Movimientos).
- **Educación financiera joven y amigable:** 10 guías prácticas explicadas en lenguaje claro para todo público (incluyendo tarjetas de crédito con apartado de historial crediticio, préstamos/tasas TNA-TEA-CFT, créditos hipotecarios y compra/ahorro en dólares) con botón **VER MÁS** y ejemplos cotidianos.
- **Animaciones y micro-interacciones:** transiciones suaves entre secciones, entradas escalonadas, resplandor ambiental dark fintech, modales animados, barras con brillo fluido y respeto por `prefers-reduced-motion`.
- **Respaldo y gestión de datos:** exportación a CSV (compatible con Excel/Sheets), copia de seguridad/importación en JSON, modo "Arrancar de cero" y restauración de datos demo.

## Identidad visual BILLE — Stonks Edition
- `public/bille-stonks-logo.png`: logo completo para presentaciones y piezas de marca.
- `public/bille-stonks-mark.png`: recorte del personaje y la flecha de crecimiento, usado en la navegación y como favicon.
- Paleta dark fintech: fondo `#090912`, superficies `#151321`, violeta `#8B5CF6`, verde `#39D98A`.

- **Conversor de divisas ($ ARS / $USD):** alterná toda la aplicación entre Pesos argentinos y Dólares con un clic desde la barra superior, ajustá tu cotización de referencia y usá la calculadora rápida ARS ↔ USD.
- **Métodos de pago en cada movimiento:** registrá y filtrá ingresos y gastos por Efectivo, Billetera Virtual, Tarjeta de Débito, Tarjeta de Crédito o Transferencia Bancaria (con exportación al CSV y envío opcional de cuotas al Radar).
- **Metas de ahorro en USD además de ARS:** creá objetivos directamente en dólares reales (`$USD`) o en pesos (`$ ARS`) con equivalencia automática al cambio actual.
- **Herramientas financieras y Simulador (`Herramientas`):**
  - **Simulador de ahorro:** proyecta el tiempo en años y meses con fecha estimada, desglose visual entre aporte propio e intereses, ajuste por inflación y gráfico con línea de meta.
  - **¿Contado o cuotas?:** compara el costo real en plata de hoy ajustado por inflación.
  - **Horas de trabajo:** traduce cualquier compra a horas y días reales de tu esfuerzo.
  - **Radar de cuotas futuras de tarjeta:** proyecta los próximos 12 meses de pagos comprometidos en tarjeta.
  - **La Vaquita:** divide gastos entre amigos con el mínimo de transferencias, copia el resumen para WhatsApp y registra solo tu parte en Movimientos con un clic.
