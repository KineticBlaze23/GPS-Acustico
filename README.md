# GPS Acustico - Posicionamiento Acustico 1D

Sistema de estimacion de posicion unidimensional (1D) basado en el tiempo de vuelo (ToF) de senales acusticas, desarrollado para la materia de Metodos Numericos. El sistema combina adquisicion de audio a 40 kHz con un microfono digital INMP441 en ESP32-S3, sincronizacion temporal por hardware mediante un reloj TCXO DS3231 (pulso SQW de 1 Hz) y procesamiento numerico en Python mediante filtro adaptado por FFT, envolvente de Hilbert, interpolacion parabolica sub-muestra y calibracion de deriva por minimos cuadrados.

## Integrantes

- David Alejandro López Meza
- Miguel Ángel Robles Vélez
- Fabio Dilan Pillajo Sotalin
- Valeria Carolina Robalino Trujillo

## Nivel de Avance Alcanzado

**Nivel actual: Nivel 4 (100 %)**

Resumen segun la rubrica de evaluacion:

- **Nivel 1 (50 %):** Componentes conseguidos, prototipo armado (ESP32-S3 + INMP441 + DS3231), plan de trabajo y bitacora iniciada (`docs/Bitacoras_GPS_Acustico.pdf`).
- **Nivel 2 (70 %):** El receptor graba la forma de onda con marcas de tiempo (`codigo_microfono/codigo_microfono.ino`), y un programa lee las grabaciones y las grafica en unidades fisicas de presion sonora en Pascales (`src/receptor.py`).
- **Nivel 3 (85 %):** Grabaciones procesadas con metodos numericos: deteccion de la senal e instantes de llegada (ToA) mediante filtro adaptado, envolvente de Hilbert e interpolacion parabolica sub-muestra (`src/procesar_posicion.py`).
- **Nivel 4 (100 %):** Primera validacion frente a una referencia medida, con el error cuantificado (dispersion RMS de calibracion y limite teorico `c/(2*fs)`), evidenciada en `data/processed/evidencia_posicion_acustica.png`.

## Rutas del Repositorio (Rubrica)

| Elemento requerido | Ruta en el repositorio | Descripcion |
| :--- | :--- | :--- |
| Presentacion | `docs/GPS_Acústico_1D.pdf` | Presentacion del proyecto GPS Acustico 1D. |
| Bitacora | `docs/Bitacoras_GPS_Acustico.pdf` | Registro cronologico de avances, pruebas y calibraciones. |
| Informe tecnico | `docs/Informe_GPS_Acustico.pdf` | Documentacion tecnica y resultados del proyecto. |
| Firmware del receptor | `codigo_microfono/codigo_microfono.ino` | Firmware ESP32-S3: lectura I2S del INMP441 a 40 kHz, captura de flancos 1 Hz del DS3231 y envio de tramas binarias de 30 bytes de cabecera + muestras `int16` por puerto serie (2,000,000 baudios). |
| Programa que genera la senal | `src/generar_senales.py` | Genera un chirp lineal (1500 a 8000 Hz, 80 ms, ventana Tukey) cada 2.0 s con tono anti-suspension (18.5 kHz) para parlantes Bluetooth. Exporta `data/senales_referencia/senal_pulso.wav` y la plantilla `data/processed/plantillas_senales.npz`. |
| Programa que lee y grafica las grabaciones | `src/receptor.py` y `src/procesar_posicion.py` | `src/receptor.py` recibe las tramas del ESP32-S3, verifica bloques perdidos, calcula `fs_real` mediante regresion lineal contra el DS3231 y grafica la senal en unidades fisicas (Pa). `src/procesar_posicion.py` aplica filtro adaptado (FFT), envolvente de Hilbert, interpolacion parabolica sub-muestra y calibracion de deriva, generando la grafica en `data/processed/evidencia_posicion_acustica.png`. |
| Grabaciones crudas y su descripcion | `data/raw/grabacion_cruda.npz`, `data/raw/corrida_01.npz`, `data/raw/audio_crudo_sin_filtro.wav` | Ver seccion "Descripcion de las Grabaciones Crudas" mas abajo. *(Nota: `data/raw/` esta en `.gitignore` por el tamano de los archivos).* |
| Primera validacion y evidencia grafica | `data/processed/evidencia_posicion_acustica.png` | Grafica de validacion de la senal completa y desplazamiento vs. tiempo con error cuantificado. |
| Fotos del receptor y linea de pruebas | `docs/GPS_Acústico_1D.pdf` y `docs/Informe_GPS_Acustico.pdf` | Evidencia fotografica del montaje hardware y linea de pruebas documentada en los archivos PDF de `docs/`. |

## Descripcion de las Grabaciones Crudas

Los archivos `.npz` en `data/raw/` almacenan directamente los datos capturados por el receptor junto con sus marcas de tiempo y diagnostico de reloj:

- **`data/raw/grabacion_cruda.npz`** (ultima captura activa) y **`data/raw/corrida_01.npz`** (copia de respaldo de la corrida 01):
  - Duracion aproximada: 46 segundos (`1,840,128` muestras a ~40,000 Hz).
  - `voltaje`: arreglo `float64` con la senal acustica normalizada en fraccion de escala completa.
  - `fs_real`: frecuencia de muestreo real estimada por regresion lineal frente al reloj DS3231.
  - `seq`, `ts_esp_us`, `sqw_n`, `sqw_us`, `n_muestras`: arreglos por bloque (`3,594` bloques) con numero de secuencia, marca temporal del ESP32 en microsegundos, contador de flancos de 1 Hz del DS3231, instante del ultimo flanco y cantidad de muestras del bloque.
  - `perdidos`, `fs_ppm`, `residuo_rms_us`: metricas de integridad de transmision, deriva en ppm y residuo RMS temporal.
- **`data/raw/audio_crudo_sin_filtro.wav`** y **`tests/prueba_mic.wav`**: grabaciones iniciales de verificacion del microfono en formato WAV.

## Estructura del Proyecto

```text
GPS Acustico/
├── .gitignore
├── README.md
├── codigo_microfono/
│   └── codigo_microfono.ino                  # Firmware ESP32-S3 (I2S + DS3231 + trama binaria serial)
├── data/
│   ├── processed/
│   │   ├── evidencia_posicion_acustica.png   # Validacion: senal completa y desplazamiento vs. tiempo
│   │   ├── plantillas_senales.npz            # Plantilla del chirp y parametros de emision
│   │   └── prueba_mic_limpio.wav             # Audio de prueba filtrado
│   ├── raw/                                  # Grabaciones crudas (.npz y .wav, ignorado en .gitignore)
│   │   ├── audio_crudo_sin_filtro.wav
│   │   ├── corrida_01.npz
│   │   └── grabacion_cruda.npz
│   └── senales_referencia/
│       └── senal_pulso.wav                   # Audio de referencia (chirp 1.5-8 kHz cada 2 s)
├── docs/
│   ├── Bitacoras_GPS_Acustico.pdf            # Bitacora del proyecto
│   ├── GPS_Acústico_1D.pdf                   # Presentacion del proyecto
│   └── Informe_GPS_Acustico.pdf              # Informe tecnico del proyecto
├── src/
│   ├── generar_senales.py                    # Generacion del chirp lineal y plantilla de correlacion
│   ├── receptor.py                           # Captura serial, control de calidad DS3231 y grafica en Pa
│   └── procesar_posicion.py                  # Filtro adaptado, ToA sub-muestra y grafica de desplazamiento
└── tests/
    ├── prueba_audio_mic.py                   # Prueba rapida de captura de audio
    └── prueba_mic.wav                        # Audio grabado de prueba
```

## Requisitos de Hardware y Conexiones

- Placa de desarrollo **ESP32-S3**.
- Microfono digital I2S **INMP441**:
  - `WS` (LRCLK) -> GPIO 10
  - `SCK` (BCLK) -> GPIO 47
  - `SD` (DOUT) -> GPIO 21
  - `L/R` -> GND (canal izquierdo)
  - `VDD` -> 3.3 V, `GND` -> GND
- Modulo de reloj de precision **DS3231** (TCXO, pulso SQW de 1 Hz):
  - `SDA` -> GPIO 8
  - `SCL` -> GPIO 9
  - `SQW` -> GPIO 11 (con `INPUT_PULLUP` en el ESP32-S3)
  - Direccion I2C: `0x68`
- Parlante para reproducir `data/senales_referencia/senal_pulso.wav`.

## Requisitos de Software

- Python 3.8 o superior.
- Librerias requeridas: `numpy`, `scipy`, `matplotlib`, `pyserial`.

Instalacion de dependencias:
```bash
pip install numpy scipy matplotlib pyserial
```

## Flujo de Trabajo

1. **Generar la senal de referencia:**
   ```bash
   python src/generar_senales.py
   ```
   Crea `data/senales_referencia/senal_pulso.wav` y `data/processed/plantillas_senales.npz`.

2. **Cargar el firmware en el ESP32-S3:**
   Abrir `codigo_microfono/codigo_microfono.ino` en Arduino IDE (core Arduino-ESP32 2.0.x recomendado), compilar y cargar. Cerrar el Monitor Serie antes de ejecutar Python.

3. **Capturar grabacion y graficar en unidades fisicas:**
   Verificar `PUERTO` (por defecto `COM4`) y `ETIQUETA` en `src/receptor.py`, reproducir el audio de referencia y ejecutar:
   ```bash
   python src/receptor.py
   ```
   Guarda `data/raw/grabacion_cruda.npz` (y su copia con etiqueta) y muestra la senal capturada en Pascales (`Pa`).

4. **Procesar posicion y generar graficas de desplazamiento:**
   ```bash
   python src/procesar_posicion.py
   ```
   Calcula los tiempos de llegada (ToA) y el desplazamiento 1D respecto a la posicion inicial, imprime el reporte en consola y guarda `data/processed/evidencia_posicion_acustica.png`.
