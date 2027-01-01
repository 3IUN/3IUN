<p align="center"><img src="docs/banner.svg" alt="3IUN" width="720"></p>

<p align="center">
<a href="https://github.com/3IUN/zen-one/releases/latest"><img src="https://img.shields.io/badge/%E2%AC%87%20Download-ZEN%20ONE-5fd4c4?style=for-the-badge" alt="Download"></a>
<a href="https://github.com/3IUN/zen-one/wiki"><img src="https://img.shields.io/badge/%F0%9F%93%96%20Wiki-ZEN%20ONE-5aa9ff?style=for-the-badge" alt="Wiki ZEN ONE"></a>
<a href="https://github.com/3IUN/zendure-shelly-suite-addon-mqtt/wiki"><img src="https://img.shields.io/badge/%F0%9F%93%96%20Wiki-MQTT--Add--on-ffd25a?style=for-the-badge" alt="Wiki MQTT-Add-on"></a>
</p>

## Hallo 👋

Mein Speicher soll sich selbst regeln. Daraus ist **ZEN ONE** geworden, mit Regler, Dashboard und Konfigurator für **Zendure SolarFlow**. Es läuft auf dem Raspberry Pi, unter Windows und macOS, auf dem ESP32 und als Android-App. Alles Open Source (MIT), mit Anleitung auf Deutsch.

## Projekte

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/3IUN/zen-one"><img src="docs/zen-one.svg" alt="ZEN ONE"></a><br>
<b><a href="https://github.com/3IUN/zen-one">ZEN ONE</a></b><br>
Regler, Dashboard und Konfigurator in einem Programm. Pi, Windows, macOS, ESP32-S3 und Android. Kiosk-fähig für Alexa Echo Show, zwei Zendure-Konten, Statistik und Bericht.<br>
<a href="https://github.com/3IUN/zen-one#installation">Installation</a> · <a href="https://github.com/3IUN/zen-one/wiki">Wiki</a> · <a href="https://github.com/3IUN/zen-one/releases/latest">Download</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/3IUN/zendure-shelly-suite-addon-mqtt"><img src="docs/addon.svg" alt="Zendure MQTT Add-on"></a><br>
<b><a href="https://github.com/3IUN/zendure-shelly-suite-addon-mqtt">Zendure MQTT Add-on</a></b><br>
Holt MQTT-Geräte (Hyper 2000 u. a.) als zenSDK-Geräte in den Controller. Mit Einrichtungsassistent, Mosquitto-Einrichtung und dryRun.<br>
<a href="https://github.com/3IUN/zendure-shelly-suite-addon-mqtt#installation">Installation</a> · <a href="https://github.com/3IUN/zendure-shelly-suite-addon-mqtt/wiki">Wiki</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/3IUN/zendure-controller"><img src="docs/controller.svg" alt="Zendure-Controller"></a><br>
<b><a href="https://github.com/3IUN/zendure-controller">Zendure-Controller</a></b><br>
Regler ohne Shelly-Script, in vier Varianten: ESP32, Raspberry Pi, Windows und Termux. Netzmessung per Shelly 3EM oder HTTP-JSON.<br>
<a href="https://github.com/3IUN/zendure-controller#readme">Anleitung</a> · <a href="https://github.com/3IUN/zendure-controller/releases">Releases</a>
</td>
<td width="50%" valign="top">

### Auf einen Blick

![ZEN ONE](https://img.shields.io/github/v/release/3IUN/zen-one?label=ZEN%20ONE&color=5fd4c4)
![Downloads](https://img.shields.io/github/downloads/3IUN/zen-one/total?label=Downloads&color=5aa9ff)
![Lizenz](https://img.shields.io/badge/Lizenz-MIT-ffd25a)

**Plattformen:** Raspberry Pi · Linux · Windows · macOS · ESP32-S3 · Android

**Technik:** Node.js (TypeScript) · Arduino C++ · Java · Python · MQTT

**Fehler oder Wunsch?** Ein [Issue](https://github.com/3IUN/zen-one/issues) hilft am meisten. Im Konfigurator gibt es dafür unten „Hilfe & Bug melden“, das den Bericht gleich vorbereitet.
</td>
</tr>
</table>


## 📖 Wiki: Wissen zum Nachschlagen

<table>
<tr>
<td width="50%" valign="top">

**ZEN ONE** – [zum Wiki](https://github.com/3IUN/zen-one/wiki)

- [Befehle je Gerät](https://github.com/3IUN/zen-one/wiki/Befehle-je-Ger%C3%A4t): SolarFlow, Hyper, AIO, Hub, Ace – jeder Befehl mit Erklärung
- [Cloud-Anbindung](https://github.com/3IUN/zen-one/wiki/Cloud-Anbindung): zwei Konten, Fehlersuche, D0-Zähler über die Cloud
</td>
<td width="50%" valign="top">

**MQTT-Add-on** – [zum Wiki](https://github.com/3IUN/zendure-shelly-suite-addon-mqtt/wiki)

- [Einrichtung](https://github.com/3IUN/zendure-shelly-suite-addon-mqtt/wiki/Einrichtung) und [Controller anbinden](https://github.com/3IUN/zendure-shelly-suite-addon-mqtt/wiki/Controller-anbinden)
- [Befehle je Gerät](https://github.com/3IUN/zendure-shelly-suite-addon-mqtt/wiki/Befehle-je-Ger%C3%A4t), [Broker und Hyper-Umstellung](https://github.com/3IUN/zendure-shelly-suite-addon-mqtt/wiki/Broker-und-Hyper-Umstellung), [Fehlersuche](https://github.com/3IUN/zendure-shelly-suite-addon-mqtt/wiki/Fehlersuche)
</td>
</tr>
</table>

---

<sub>Der Controller und ZEN ONE bauen auf der Regelung von surfer1264 auf, das MQTT-Add-on ist für seine Suite gemacht. Danke dafür.<br>
Verwendet die Shelly Multi Device Suite von surfer1264 (MIT-Lizenz) · Repository: <a href="https://github.com/surfer1264/Zendure-Stuff">https://github.com/surfer1264/Zendure-Stuff</a> · Doku: <a href="https://surfer1264.github.io/Zendure-Stuff/">https://surfer1264.github.io/Zendure-Stuff/</a></sub>
