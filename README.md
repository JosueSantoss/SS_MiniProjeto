# 🔊 Sound-Based Door Control System

### Embedded Systems | Digital Signal Processing | ESP32-C6 | C | FreeRTOS

An embedded system that uses sound frequency recognition to simulate a secure door access mechanism. By capturing audio signals through a MEMS microphone, processing them with digital band-pass filters, and identifying predefined frequency sequences, the system recognizes commands to open or close a door.

Developed as an academic project in Computer and Informatics Engineering, this project explores real-time audio acquisition, digital signal processing, embedded programming, and state-machine-based control.

---

## 📌 Project Overview

The system captures sound through a MEMS microphone connected to an **ESP32-C6 DevKitC-1**.

It continuously samples the incoming audio signal using the ESP32 ADC and processes the acquired samples through three digital band-pass filters, each designed to detect a specific frequency:

| Symbol | Frequency | Meaning |
|:---:|---:|---|
| 0 | 2000 Hz | Frequency symbol 0 |
| 1 | 2780 Hz | Frequency symbol 1 |
| 2 | 3560 Hz | Frequency symbol 2 |

The system identifies individual frequency symbols and combines them into predefined sequences.

Two valid sequences are implemented:

| Command | Frequency Sequence | Action |
|---|---|---|
| Open Door | 2000 → 2780 → 3560 → 2000 Hz | Turn LED ON |
| Close Door | 3560 → 2780 → 2000 → 3560 Hz | Turn LED OFF |

The LED connected to GPIO 11 represents the simulated door state.

---

## ⚙️ System Architecture

The application is organized into two main processing stages:

### 1. Audio Acquisition

The acquisition stage is responsible for capturing audio samples from the microphone.

Main operations:

- Continuous ADC configuration and initialization.
- Audio sampling at 20 kHz.
- 12-bit ADC resolution.
- Frame-based data acquisition.
- ADC conversion callback handling.
- Sample parsing and buffer management.

The acquired samples are organized into buffers containing 2048 samples before being transferred to the processing task.

### 2. Digital Signal Processing

The processing stage receives audio buffers through a FreeRTOS queue and applies three digital band-pass filters.

Each filter targets one of the predefined frequencies:

- 2000 Hz
- 2780 Hz
- 3560 Hz

The filtering operation uses convolution through the ESP-DSP library.

After filtering, the system calculates the energy of each output signal to estimate the presence of the corresponding frequency.

The detected frequency is then evaluated against predefined thresholds and a signal-purity condition to reduce false detections caused by background noise or simultaneous frequencies.

---

## 🧠 Frequency Detection Algorithm

The system uses signal energy to identify which frequency is dominant.

For each filtered signal, the energy is calculated by summing the squared sample values:

```c
energy += filtered_signal[n] * filtered_signal[n];
```

The implementation also considers experimentally measured background noise levels.

The estimated useful signal energy is calculated by subtracting the corresponding noise baseline:

```c
useful_signal = measured_energy - noise_baseline;
```

Negative values are limited to zero.

To improve frequency discrimination, the algorithm applies a purity factor of 3.0.

A frequency is accepted only when:

1. Its useful energy exceeds its minimum detection threshold.
2. Its energy is more than three times the combined useful energy of the other two frequency channels.

This approach helps distinguish the intended frequency from background noise and mixed-frequency signals.

---

## 🔄 State Machine

A finite state machine controls the command recognition process.

Two states are implemented:

- `ESTADO_ESPERA_SEQUENCIA`: Waits for and validates incoming frequency sequences.
- `ESTADO_ERRO_PISCAR`: Handles invalid sequences by blinking the LED for five seconds.

### Command Validation

The system stores the detected frequency symbols and progressively compares them against the valid opening and closing sequences.

If the detected symbols no longer match either valid sequence, the command is rejected.

The error state is activated, and the LED blinks for five seconds before the system returns to the initial state.

When a valid four-symbol sequence is completed:

- The opening command turns the LED ON.
- The closing command turns the LED OFF.

The system then resets its sequence counter and waits for another command.

---

## 🧵 Real-Time Processing & FreeRTOS

The project uses FreeRTOS to separate audio acquisition from signal processing.

Two main execution contexts are involved:

**Acquisition Task (`app_main`)**
- Handles ADC initialization and continuous acquisition.
- Receives ADC conversion notifications.
- Parses acquired frames.
- Organizes samples into audio buffers.
- Sends complete buffers to a FreeRTOS queue.

**Processing Task (`pv_processor_task`)**
- Waits for complete audio buffers.
- Applies the three band-pass filters.
- Calculates signal energy.
- Identifies frequency symbols.
- Executes the state machine.
- Controls the output LED.

A FreeRTOS queue is used to transfer audio buffers between the acquisition and processing stages.

This architecture separates data collection from computational processing, helping avoid direct interference between the two operations.

---

## 🛠️ Hardware Requirements

| Component | Description |
|---|---|
| Microcontroller | ESP32-C6 DevKitC-1 |
| Microphone | Adafruit SPW2430 MEMS Microphone Breakout |
| LED | LED connected to GPIO 11 |
| Connection | Microphone analog output connected to ADC1 Channel 3 |

**Important:** The microphone and ADC configuration must be compatible with the electrical characteristics of the hardware. The project uses an ADC attenuation setting of 2.5 dB to accommodate the microphone output level.

---

## 💻 Technologies & Tools

| Technology | Application |
|---|---|
| C | Embedded application development |
| ESP32-C6 | Main microcontroller |
| ESP-IDF | Embedded development framework |
| FreeRTOS | Task scheduling and synchronization |
| ESP-DSP | Digital signal processing and convolution |
| ADC Continuous Mode | Real-time audio acquisition |
| GPIO | LED output control |
| CMake | Project build configuration |
| Docker | Development environment |

### Communication & Peripheral Concepts

- ADC acquisition
- GPIO configuration
- FreeRTOS queues
- Task notifications
- Interrupt callback handling
- Buffer management
- Real-time signal processing

---

## 🚀 Getting Started

### Prerequisites

Before building the project, make sure you have:

- ESP-IDF development environment installed.
- ESP32-C6 DevKitC-1.
- Compatible MEMS microphone.
- USB connection to the development board.

### Install ESP-DSP Dependency

The project uses the ESP-DSP library.

For a new ESP-IDF project, add the dependency using:

```bash
idf.py add-dependency "espressif/esp-dsp"
```

### Build and Flash

Configure the ESP32-C6 target:

```bash
idf.py set-target esp32c6
```

Build the project:

```bash
idf.py build
```

Flash the firmware:

```bash
idf.py flash
```

Monitor serial output:

```bash
idf.py monitor
```

---

## 🎯 Learning Outcomes

This project provided practical experience with several important areas of computer engineering:

- Real-time audio acquisition using microcontroller ADC peripherals.
- Digital signal processing through FIR band-pass filters.
- Signal energy analysis and frequency discrimination.
- Embedded C programming.
- FreeRTOS task management and synchronization.
- Inter-task communication using queues.
- Finite state machine implementation.
- Hardware and software integration.
- Debugging and threshold calibration in embedded environments.

---

## 👥 Project Collaboration

This project was developed collaboratively as part of an academic engineering activity.

My participation involved contributing directly to the software development and implementation of the embedded signal-processing and command-recognition system.

**Original Repository:** [SS_MiniProjeto](https://github.com/lucasmarquesua/SS_MiniProjeto)

---

## 📚 References

- [ESP-IDF Documentation — ADC](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/adc/index.html)
- [ESP-IDF Documentation — ADC Continuous Mode](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/adc/adc_continuous.html)
- [ESP-DSP Library Documentation](https://docs.espressif.com/projects/esp-dsp/en/latest/esp32/esp-dsp-library.html)
- [ESP-IDF ADC Continuous Read Example](https://github.com/espressif/esp-idf/tree/47faecc3/examples/peripherals/adc/continuous_read)

---

### Built with C, ESP-IDF, FreeRTOS and ESP-DSP.
