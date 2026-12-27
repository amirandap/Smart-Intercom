<div align="center">

# 🔔 Smart-Intercom

**Turn an old apartment intercom into a smart doorbell you control from Telegram.**

![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![Python](https://img.shields.io/badge/Python%203-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)

[Features](#-features) •
[How it works](#-how-it-works) •
[Hardware](#-hardware) •
[Quick start](#-quick-start) •
[Commands](#-telegram-commands) •
[MQTT](#-mqtt-mode-optional)

</div>

---

> [!CAUTION]
> This is an old hobby project that controls a **real door lock**. The bot does not check who is sending commands: anyone who finds it can send `Abrir` (open) or `/on` (auto-open). Add a chat ID check before using it on a real door.

## ✨ Features

| | |
|---|---|
| 🔊 **Greets visitors** | Plays a recorded message when someone rings |
| 🎙️ **Records the answer** | 3 seconds of audio, sent to your chat |
| 📸 **Shows who is there** | Snapshot from your CCTV camera |
| 🚪 **Opens remotely** | One tap in Telegram |
| 🤖 **Auto-open mode** | Lets visitors in without asking you |

Works with traditional Commax and generic intercoms found in apartment buildings.

## ⚙️ How it works

```mermaid
flowchart LR
    A([🔔 Someone rings]) --> B[Play greeting]
    B --> C[Record 3 s]
    C --> D[Camera snapshot]
    D --> E[Send to Telegram]
    E --> F{Auto-open?}
    F -- On --> G([🚪 Door opens])
    F -- Off --> H[You decide]
    H -- Abrir --> G
```

## 🧰 Hardware

- Raspberry Pi
- USB sound card with microphone input and audio output
- Relays or an equivalent interface circuit between the Pi and the intercom
- IP camera with an ISAPI snapshot endpoint (Hikvision style)

| Physical pin | BCM GPIO | Direction | Purpose |
|:---:|:---:|:---:|---|
| 16 | 23 | Input | Doorbell signal |
| 7 | 4 | Output | Engage intercom line |
| 11 | 17 | Output | Engage intercom line |
| 13 | 27 | Output | Door release |

> [!IMPORTANT]
> This repository has no wiring diagram. Check your intercom's voltages and isolate them from the GPIO pins.

## 🚀 Quick start

The scripts expect the user `pi` and the folder `/home/pi/`.

### 1. Install

```bash
sudo apt install python3-pip python3-rpi.gpio alsa-utils git
```

```bash
pip3 install telepot requests
```

```bash
git clone https://github.com/amirandap/Smart-Intercom.git
```

```bash
cp Smart-Intercom/v27.py Smart-Intercom/greeting.wav /home/pi/
```

> [!NOTE]
> `telepot` is no longer maintained. Recent Raspberry Pi OS releases may require a virtual environment for `pip`.

### 2. Create your bot

1. In Telegram, open **@BotFather** and send `/newbot`.
2. Copy the token.
3. Send a message to your new bot and get your chat ID.

### 3. Configure

Edit `/home/pi/v27.py`:

| Replace | With |
|---|---|
| `BOT:KEY` | Your bot token |
| `569563829` (**every** occurrence) | Your chat ID |
| IP and channel in `image_url` | Your camera's |
| `CCTVUSERNAME` / `CCTVPASSWORD` | Your camera login |

Check your sound card with `aplay -l` and `arecord -l`, and adjust the `plughw` values if needed. Recording runs through `sudo`, so `pi` needs passwordless sudo for `arecord`.

> [!WARNING]
> Never commit your token or passwords.

### 4. Run as a service

```bash
sudo cp Smart-Intercom/telecom.service /etc/systemd/system/
```

```bash
sudo systemctl enable --now telecom.service
```

```bash
journalctl -u telecom.service -f
```

## 💬 Telegram commands

| Command | Action |
|---|---|
| `Abrir` | Open the door (2 second pulse) |
| `Repetir` | Record again and send photo + audio |
| `Status` | Show whether auto-open is on |
| `/on` | Turn auto-open on |
| `/off` | Turn auto-open off |
| `/hi` | Check that the bot is alive |
| `/probando` | Test recording and sending |

The keyboard also shows a `China` button that does nothing. Auto-open resets to off on restart.

## 🏠 MQTT mode (optional)

<details>
<summary><b>Expose the doorbell and lock to your home automation system</b></summary>

<br>

`config.yml` publishes the doorbell (BCM 23) and the lock (BCM 27) over MQTT using [pi-mqtt-gpio](https://github.com/flyte/pi-mqtt-gpio).

It uses the same pins as `v27.py`, so run one or the other unless you have verified they work together.

```bash
pip3 install pi-mqtt-gpio
```

Edit the broker host, user and password in `config.yml`, then:

```bash
cp Smart-Intercom/config.yml /home/pi/
```

```bash
sudo cp Smart-Intercom/mqtt.service /etc/systemd/system/
```

```bash
sudo systemctl enable --now mqtt.service
```

</details>

## 📁 Project structure

```text
Smart-Intercom/
├── v27.py            # Main script: detection, audio, snapshot, bot
├── s1.py             # Earlier variant, not needed
├── greeting.wav      # Message played to the visitor
├── answer.wav        # Sample recording, overwritten on each ring
├── telecom.service   # systemd unit for v27.py
├── config.yml        # pi-mqtt-gpio configuration
└── mqtt.service      # systemd unit for MQTT mode
```

## 🤝 Contributing

This was my first published code. Issues, improvements and suggestions are welcome.

---

<div align="center">

Made with ☕ and a Raspberry Pi

</div>
