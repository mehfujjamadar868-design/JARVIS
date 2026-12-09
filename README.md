# JARVIS

A personal AI assistant built progressively with Python, with a low-cost ESP32-based physical interface.

## Project Vision

Build JARVIS step by step from a local Python assistant into a practical **dual-mode AI assistant** that can work both independently and with a connected computer or phone.

## Dual-Mode Hardware Goal

The long-term goal is to build a physical JARVIS body using an ESP32 and low-cost components, targeting a total initial hardware budget of **₹1,000 or less**.

### 1. Standalone Mode (Offline)

JARVIS should be able to operate without a laptop, phone, or internet connection for a small set of basic functions:

- Show its current state and simple messages on an OLED display.
- Respond to a physical activation button.
- Provide basic predefined interactions such as greetings and status responses.
- Use RGB LEDs and a buzzer for status indications and notifications.
- Support only the offline features that can realistically run on the ESP32.

*Note: Full natural-language voice recognition and advanced AI are not promised in standalone mode.*

### 2. Connected Mode (ESP32 + Python JARVIS)

When connected over Wi-Fi to the existing Python JARVIS running on a computer or supported phone host, the ESP32 should act as the physical interface while the host provides the heavier processing:

- Speech-to-text (STT) and voice processing.
- AI reasoning and command understanding.
- Memory and conversation context.
- Internet access and advanced automation.
- Text-to-speech (TTS) and audio responses.

The ESP32 should handle the physical controls and peripherals, including the OLED, activation button, RGB status LED, microphone, speaker and buzzer.

## Hardware Prototype

The ESP32 circuit is being designed and tested virtually in Wokwi before moving to physical hardware.

- **Wokwi circuit simulation:** [JARVIS ESP32 Hardware Prototype](https://wokwi.com/projects/482770434431320065)

## Planned Hardware

- ESP32 development board
- OLED display
- Push button
- RGB LED with current-limiting resistors
- Buzzer
- INMP441 I2S microphone
- MAX98357A I2S audio amplifier
- 4Ω speaker
- Breadboard, jumper wires and suitable power connections

The final component selection must stay within the budget where practical.

## Development Roadmap

- [x] Phase 1 — Voice input and speech output (Python foundation)
- [x] Phase 2 — Modular command architecture
- [ ] Phase 3 — LLM brain
- [ ] Phase 4 — Tool calling
- [ ] Phase 5 — Memory
- [ ] Phase 6 — Planning
- [ ] Phase 7 — Testing and reliability
- [ ] Hardware Phase 1 — Finalize and test the ESP32 circuit in Wokwi
- [ ] Hardware Phase 2 — Implement reliable standalone controls and offline interactions
- [ ] Hardware Phase 3 — Integrate ESP32 with the Python JARVIS host over Wi-Fi
- [ ] Hardware Phase 4 — Implement real microphone input and speaker output
- [ ] Hardware Phase 5 — Test, optimize and document the complete dual-mode system

## Current Python Features

- Voice recognition
- Text-to-speech
- Command routing
- Browser actions
- Google and YouTube search
- Windows app control
- Date and time utilities

## Development Approach

**Build → Test → Improve → Document → Commit**

Each phase is developed and tested before moving to the next. Hardware simulation, firmware behavior and real-world audio performance will be validated separately.

## Overall Goal

Create a useful, modular personal assistant that combines the intelligence and capabilities of the existing Python JARVIS with an affordable ESP32-powered physical body.
