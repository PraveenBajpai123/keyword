# Week 4 Report: Keyword Spotting on the ESP32-S3

## Objective
Move the int8 keyword-spotting model (BC-ResNet-2, 27,284 parameters, 12 classes: 10 command words plus "silence" and "unknown") from the plain ESP32 to the ESP32-S3, verify it gives exactly the same answers, measure its speed, and design the hardware for a voice-controlled demo.

## Work done

### 1. Development setup
- Set up a new Windows machine: Python 3.11, ESP-IDF v5.4.2, ESP-DL 3.3.14, esp-ppq 1.3.13, and Arduino IDE with the ESP32 core.
- Host check: the simulated int8 model scored 97.06% with logits identical to the chip on 4,890 / 4,890 test clips. The firmware built successfully.
- Identified the new board: **ESP32-S3-EYE** (ESP32-S3 rev v0.1, 8 MB flash, 8 MB octal PSRAM, native USB, built-in microphone, 1.3" display, camera).

| Front | Back |
|---|---|
| ![ESP32-S3-EYE front](1_esp32s3eye_front.jpg) | ![ESP32-S3-EYE back](2_esp32s3eye_back.jpg) |

*Figure 1: The ESP32-S3-EYE board, front and back, with its main parts labelled.*

### 2. Porting the model to the ESP32-S3 (experiment E34)
- Re-quantized the model for the S3 target and confirmed on the PC that accuracy is unchanged.
- Added an S3-only configuration without touching the plain-ESP32 build.
- Problems solved:
  - The board boot-looped: its PSRAM is octal, not quad. Fixed in the configuration.
  - The model would not load: ESP-DL needed a fixed 100 KB internal-RAM limit once PSRAM was enabled.
  - Native USB disconnects on every reset, so the output was lost. Added a start-up delay and a capture script that reconnects.
  - A newer ESP-DL version was pulled in automatically and did not fit in flash. Pinned it to 3.3.14.
- Result: 4/4 test vectors correct, built-in self-test passed, outputs bit-identical to the plain ESP32.

### 3. Full evaluation on the ESP32-S3 (experiment E35)
- Ported the evaluation server from UART to the S3's native USB.
- Ran all 4,890 test clips on the chip.

| | Float model (PC) | int8, ESP32 | int8, ESP32-S3 |
|---|---|---|---|
| Accuracy | 98.02% | 97.06% | **97.06%** |
| Time per inference | – | 951.6 ms | **218.8 ms** |

- The S3's outputs (all 12 scores) were identical to the plain ESP32's and to the PC simulation on **every one of the 4,890 clips**.
- The S3 is **4.3× faster**, and its latency is very steady (218.7–220.6 ms).
- The 1.0-point loss from float to int8 comes from quantization, not from the chip.

![Accuracy graph](accuracy_graph.png)

*Figure 2: Overall accuracy (left; the axis starts at 95%) and accuracy per word (right).*

![Latency graph](latency_graph.png)

*Figure 3: Time per inference. Left: mean on each board. Right: every one of the 4,890 clips.*

### 4. Analysis
- Confusion matrix: "silence" is never mistaken for a word (100%). "stop" (99.5%) and "yes" (99.3%) are the most reliable words.
- **"go" is the weakest word (88.1%)**. It is mostly confused with "down" (16 times), "unknown" (15) and "no" (7).
- "on" and "off" are confused with each other only 5 times in about 800 clips.
- Produced a confusion matrix, an accuracy graph and a latency graph.

![Confusion matrix](confusion_matrix_esp32s3.png)

*Figure 4: Confusion matrix of the ESP32-S3 on 4,890 test clips. Rows are the spoken word, columns the chip's answer; the diagonal is correct.*

### 5. Hardware design for the voice-control demo
- The ESP32-S3-EYE has no free GPIO pins, so the design uses two boards:
  - **ESP32-S3-EYE**: listens with its built-in mic, runs the model and shows the word on its screen.
  - **ESP-WROOM-32 board**: switches the relay, LEDs and speaker. The two boards talk wirelessly using ESP-NOW.
- Wiring: LEDs on GPIO 32 and 33 (330 Ω each), relay on GPIO 26, LM386 amplifier on GPIO 25 driving an 8 Ω speaker, all powered from USB through the breadboard rails.
- Prepared labelled photos of every part and a wiring diagram.

![Wiring diagram](wiring_diagram.svg)

*Figure 5: Wiring diagram of the two-board voice-control system.*

| Relay module | Breadboard |
|---|---|
| ![Relay module](3_relay_module.jpg) | ![Breadboard](4_breadboard.jpg) |

*Figure 6: Relay module pins (left) and breadboard layout (right).*

| Speaker | 5 V adapter | SPH0645 microphone |
|---|---|---|
| ![Speaker](6_speaker_8ohm.jpg) | ![Adapter](5_adapter_5V_2A.jpg) | ![SPH0645](7_sph0645_mic_spare.jpg) |

*Figure 7: Speaker connections, the 5 V adapter (kept for later) and the spare SPH0645 microphone.*

## Results summary
- The keyword-spotting model runs on the ESP32-S3 at **97.06% accuracy and 218.8 ms per inference**, 4.3× faster than the plain ESP32, with no loss in accuracy.
- Chip results match the PC simulation exactly, so the deployment is verified.

## Challenges
- Board-specific settings (octal PSRAM, native USB) needed several fixes before the model would run.
- The board once stalled during the long evaluation (it ended up in download mode). Unplugging and replugging it fixed this, and the run continued from where it stopped.
- The S3-EYE has no free pins for external parts, which led to the two-board design.

## Plan for next week
1. Get the ESP32-S3-EYE's built-in microphone working and test live word detection.
2. Buy the LM386 module and jumper wires, and wire the ESP-WROOM-32 board.
3. Link the two boards with ESP-NOW so spoken words control the relay, LEDs and speaker.
4. Measure accuracy with real voices through the live microphone and compare it with the 97.06% on the test set.
5. Add a web dashboard that shows the detected words.
