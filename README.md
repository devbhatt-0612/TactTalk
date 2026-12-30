<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TactTalk (HackIndia)</title>
<style>
  :root { color-scheme: light; --bg:#fff; --fg:#1f2328; --line:#d1d9e0; --soft:#f6f8fa; }
  @media (prefers-color-scheme: dark) {
    :root { color-scheme: dark; --bg:#0d1117; --fg:#e6edf3; --line:#3d444d; --soft:#161b22; }
  }
  body { background:var(--bg); color:var(--fg); font-family:system-ui,sans-serif; line-height:1.6; max-width:760px; margin:auto; padding:24px; }
  h1, h2 { border-bottom:1px solid var(--line); padding-bottom:6px; }
  table { border-collapse:collapse; width:100%; }
  th, td { border:1px solid var(--line); padding:6px 12px; text-align:left; }
  th { background:var(--soft); }
  code { background:var(--soft); padding:2px 6px; border-radius:4px; }
</style>
</head>
<body>

<h1>TactTalk (HackIndia)</h1>
<p>A wearable prototype that turns speech into vibration. You speak into a web page, it sends the words over Wi-Fi to an ESP32, and three vibration motors play them as touch patterns.</p>

<h2>How It Works</h2>
<ol>
  <li>The web page converts your speech to text in the browser.</li>
  <li>It sends the text to the ESP32 (<code>/say?word=...</code>).</li>
  <li>Common words play as short custom patterns. Other words are spelled in Morse code.</li>
</ol>

<h2>Tech Stack</h2>
<ul>
  <li><strong>Hardware:</strong> ESP32, 3 vibration motors (ERM/LRA)</li>
  <li><strong>Firmware:</strong> C++ (Arduino framework), <code>WiFi.h</code>, <code>WebServer.h</code></li>
  <li><strong>Web app:</strong> HTML, CSS, JavaScript, Web Speech API</li>
  <li><strong>Communication:</strong> HTTP over Wi-Fi, with serial (9600 baud) as a backup</li>
</ul>

<h2>Wiring</h2>
<table>
  <tr><th>Motor</th><th>ESP32 pin</th></tr>
  <tr><td>Motor 1</td><td>GPIO 25</td></tr>
  <tr><td>Motor 2</td><td>GPIO 26</td></tr>
  <tr><td>Motor 3</td><td>GPIO 27</td></tr>
</table>
<p>Drive each motor through a transistor or motor driver, not directly from a GPIO pin.</p>

<h2>Vibration Patterns</h2>
<p>“Short” is 100 ms and “long” is 600 ms.</p>
<table>
  <tr><th>Word</th><th>Pattern</th></tr>
  <tr><td>yes</td><td>Motor 1, short</td></tr>
  <tr><td>no</td><td>Motor 3, short</td></tr>
  <tr><td>hello</td><td>Motor 1 then Motor 2, short</td></tr>
  <tr><td>stop</td><td>Motor 2, long</td></tr>
  <tr><td>wait</td><td>Motors 1 + 3, short</td></tr>
  <tr><td>how</td><td>Motors 1 + 2, long</td></tr>
  <tr><td>are</td><td>Motors 2 + 3, long</td></tr>
  <tr><td>you</td><td>All motors, short</td></tr>
  <tr><td>help</td><td>All motors, long</td></tr>
  <tr><td>test</td><td>Motors 1, 2, 3 in turn, short</td></tr>
</table>
<p>For any other word, Motor 3 taps to mark each new letter and Motor 1 plays its Morse code. Only the letters A-Z are spelled.</p>

</body>
</html>
