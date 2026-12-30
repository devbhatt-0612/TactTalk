# TactTalk (HackIndia)
 
A wearable prototype that turns speech into vibration. You speak into a web page, it sends the words over Wi-Fi to an ESP32, and three vibration motors play them as touch patterns.
 
## How It Works
 
1. The web page converts your speech to text in the browser.
2. It sends the text to the ESP32 (`/say?word=...`).
3. Common words play as short custom patterns. Other words are spelled in Morse code.
 
## Tech Stack
 
- **Hardware:** ESP32, 3 vibration motors (ERM/LRA)
- **Firmware:** C++ (Arduino framework), `WiFi.h`, `WebServer.h`
- **Web app:** HTML, CSS, JavaScript, Web Speech API
- **Communication:** HTTP over Wi-Fi, with serial (9600 baud) as a backup
 
## Wiring
 
| Motor | ESP32 pin |
|---|---|
| Motor 1 | GPIO 25 |
| Motor 2 | GPIO 26 |
| Motor 3 | GPIO 27 |
 
Drive each motor through a transistor or motor driver, not directly from a GPIO pin.
 
## Vibration Patterns
 
"Short" is 100 ms and "long" is 600 ms.
 
| Word | Pattern |
|---|---|
| yes | Motor 1, short |
| no | Motor 3, short |
| hello | Motor 1 then Motor 2, short |
| stop | Motor 2, long |
| wait | Motors 1 + 3, short |
| how | Motors 1 + 2, long |
| are | Motors 2 + 3, long |
| you | All motors, short |
| help | All motors, long |
| test | Motors 1, 2, 3 in turn, short |
 
For any other word, Motor 3 taps to mark each new letter and Motor 1 plays its Morse code. Only the letters A-Z are spelled.
 
