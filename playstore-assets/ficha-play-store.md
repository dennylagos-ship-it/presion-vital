# Ficha de Google Play Store — PresiónVital

## 1. Textos en Español (ES)
- **Nombre de la app** (máx. 30 caracteres):
  `PresiónVital: Presión y Glucosa`
- **Descripción breve** (máx. 80 caracteres):
  `Registra tu presión arterial y glicemia con gráficos y reportes PDF médicos.`
- **Descripción completa**:
  ```
  PresiónVital es tu diario personal de salud para registrar y dar seguimiento a tu presión arterial y niveles de glucosa (glicemia) de forma rápida, clara y 100% privada.

  FUNCIONES PRINCIPALES:
  • Registro rápido de Presión Arterial: sistólica, diastólica, pulso, brazo, postura y notas.
  • Control de Glicemia (mg/dL): mediciones en ayunas, postprandiales (2h) o al azar.
  • Clasificación automática según guías AHA / ACC, ADA y OMS con alertas visuales ante valores críticos.
  • Gráficos de tendencia y promedios: comparativas Mañana vs. Tarde/Noche, Ayunas vs. Postprandial y filtros por 7, 30, 90 días o historial completo.
  • Reportes listos para el médico: vista previa PDF, impresión, exportación CSV (Excel) y compartir por WhatsApp o correo.
  • Múltiples perfiles: lleva el control de varios familiares desde un mismo dispositivo.
  • Bilingüe (Español / Inglés) y Modo Oscuro.

  PRIVACIDAD Y AVISO MÉDICO:
  Todos tus datos se guardan exclusivamente de forma local en tu dispositivo. Esta aplicación es una herramienta de registro personal y no sustituye el diagnóstico ni el tratamiento de un profesional de la salud.
  ```

---

## 2. Textos en Inglés (EN)
- **App name** (max 30 chars):
  `PresiónVital: BP & Glucose Log`
- **Short description** (max 80 chars):
  `Track blood pressure & blood glucose with trends, AHA guides & PDF reports.`
- **Full description**:
  ```
  PresiónVital is your private personal health logbook for tracking blood pressure and blood glucose levels quickly and clearly.

  KEY FEATURES:
  • Fast Blood Pressure logging: systolic, diastolic, pulse, arm, posture, and notes.
  • Blood Glucose tracking (mg/dL): fasting, post-meal (2h), or random readings.
  • Automatic classification based on AHA / ACC, ADA & WHO guidelines with visual alerts for critical readings.
  • Trend charts & averages: Morning vs. Evening, Fasting vs. Post-meal, and 7/30/90-day or full history views.
  • Doctor-ready reports: PDF preview, print, CSV export, and instant sharing.
  • Multiple profiles: track health for family members on one device.
  • Bilingual (English / Spanish) & Dark Mode.

  PRIVACY & MEDICAL DISCLAIMER:
  All data is stored 100% locally on your device. This app is a personal tracking tool and is not a medical device; it does not replace professional medical diagnosis or treatment.
  ```

---

## 3. Formularios en Google Play Console
- **Categoría**: Medicina (*Medical*) o Salud y bienestar (*Health & Fitness*).
- **Seguridad de datos (Data Safety)**:
  - ¿La app recopila o comparte datos de usuarios? **No** (almacenamiento 100% local en el dispositivo).
- **Declaración de Apps de Salud (Health Apps)**:
  - Marcar: *Seguimiento de salud y bienestar personal* / *Clinical / Health tracking journal* (sin diagnóstico ni medición directa por sensores).
- **Política de Privacidad**:
  - Publicar `public/privacy.html` (por ejemplo activando **GitHub Pages** en tu repo `dennylagos-ship-it/presion-vital`) y pegar esa URL en Play Console.
- **Archivos en esta carpeta**:
  - `builds/presion-vital-debug.apk` — Para instalar y probar directo en tu teléfono.
  - `builds/presion-vital-release.aab` — Bundle para Play Store (recuerda firmarlo con tu `keystore` desde Android Studio).
  - `icon-512x512.png` — Icono de la app (`512×512 px`).
  - `feature-graphic-1024x500.png` — Gráfico de funciones (`1024×500 px`).
  - `screenshots/` — Capturas de pantalla móvil y reporte PDF.
