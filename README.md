# Solar Velux blinds in Home Assistant with a Heltec LoRa board

Control solar-powered Velux blackout blinds from Home Assistant, without a Velux gateway and without the cloud. A small OLED screen shows their position. Your Velux remote keeps working. Optional: control them by voice with a [Google Nest](#7-optional-voice-control-with-google-nest).

The hard part, the io-homecontrol radio protocol, is done by [Home IO Control](https://github.com/laberning/home_io_control) by Lars Berning. This repository is a worked example on top of it: two blinds that share one older Velux remote, a combined screen, and what I learned along the way.

<img src="images/heltec-display.jpg" width="560" alt="The Heltec board with the blinds fully open on its screen, in Dutch">

*My own board, with Dutch texts. The config here shows English texts, and you can change them.*

## How it works

```mermaid
flowchart LR
  H[Home Assistant] <-->|Wi-Fi| E[Heltec LoRa 32 V3]
  E <-->|868 MHz io-homecontrol| B1[Large blind]
  E <-->|868 MHz io-homecontrol| B2[Small blind]
  R[Velux remote] -->|868 MHz| B1
  R -->|868 MHz| B2
  R -.->|overheard| E
```

## Hardware

| Part | Notes |
| --- | --- |
| Heltec WiFi LoRa 32 V3 | Order the **863-870 MHz** version. The radio (SX1262) and the screen are on the board |
| 868 MHz antenna | Usually included |
| USB-C cable and 5 V charger | Power |
| Velux solar blackout blinds | With io-homecontrol, for the European 868 MHz band |
| Their Velux remote or wall switch | Mine: 3UR B01, type 860963. Newer blinds often have a KLI 312 |

You also need Home Assistant with ESPHome Device Builder.

> [!WARNING]
> Always screw the antenna on **before** you power the board. Sending without an antenna can damage the radio.

Nothing to wire or solder. A Heltec **V4** looks almost the same but needs other settings: use the [matching starter config](https://github.com/laberning/home_io_control/tree/main/config/examples) and copy my `cover` and `display` parts into it.

### Internal connections (Heltec V3)

| Signal | GPIO |
| --- | --- |
| Radio clock, MOSI, MISO | 9, 10, 11 |
| Radio chip select, reset, DIO1, busy | 8, 12, 14, 13 |
| OLED SDA, SCL, reset | 17, 18, 21 |
| Power for the OLED (active low) | 36 |
| PRG button | 0 |

## Installation

### 1. Make up two codes

- **Node ID:** 6 hex characters (0-9, A-F), for example `A1B2C3`.
- **System key:** 32 hex characters. Treat it as a password: whoever has it can move your blinds. Keep it, because if you lose it you have to pair everything again.

### 2. Flash the starter config

1. Add the lines from [`secrets.example.yaml`](secrets.example.yaml) to your ESPHome **Secrets**, with your own values.
2. Create a new device with the [starter config for the Heltec V3](https://github.com/laberning/home_io_control/blob/main/config/examples/heltec-v3.yaml) and fill in your node ID.
3. Connect the board by USB. If it is not found, hold PRG, press RST and release PRG. Choose **Install**. Later updates go over Wi-Fi.
4. Add the discovered device in Home Assistant.

### 3. Pair the blinds

Keep the ESPHome log open. Pair one blind at a time.

| Your remote | What to press |
| --- | --- |
| KLI 312 wall switch | The **gear** button, about 1 second. Never press Pair after the gear button: that clears the wall switch |
| 3UR B01 (mine) | The small button on the **back**, about 2 seconds. Let go as soon as the blind jogs |

1. Press the button from the table.
2. Straight away, press **Discover & Pair** on the device page in Home Assistant.
3. The log prints a block with an `io_device_id`. Write it down. Two or three attempts are normal.
4. **Two blinds on one remote?** Both wake up, but only one is paired per attempt. Repeat the steps until the other one answers too.

> [!CAUTION]
> Do not hold the button on the remote for longer. That can remove the remote from the blind.

### 4. Find the ID of your remote

Press a button on the remote and look for `rx 1W remote XXXXXX` in the log. Those six characters are the remote ID.

### 5. Flash the final config

Replace the starter with [`velux-hub.yaml`](velux-hub.yaml), fill in the IDs and install. Keep the **same node ID and system key**.

### 6. Optional: both blinds as one

Copy [`velux_group.yaml`](velux_group.yaml) to `/config/packages/`, check the entity IDs and restart. Packages must be enabled in `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

### 7. Optional: voice control with Google Nest

I also control the blinds from any Nest in the house, with the free Google Assistant integration of Home Assistant:

| English | Dutch |
| --- | --- |
| Close the blackout blinds | Doe de verduistering dicht |
| Open the Velux | Open de Velux |
| Set the blackout blinds to 50 percent | Zet de verduistering op 50 procent |

1. Link Home Assistant to Google. You do that once for all your devices. I described the steps in [VOICE-CONTROL.md](https://github.com/StevieV74/projector-lift-homeassistant/blob/main/VOICE-CONTROL.md) of my projector project.
2. Add the blinds as in [`google_assistant.example.yaml`](google_assistant.example.yaml). Use the group, so that both blinds move together. The name you give here is the name you say.
3. Restart Home Assistant and say "Hey Google, sync my devices".

You need no Nest in the bedroom itself: because you say the name, it works from any room.

## What you have to fill in

Search the files for `FILL IN`.

| Where | What |
| --- | --- |
| `secrets.yaml` | Wi-Fi name and password, API key, OTA password, your system key |
| `velux-hub.yaml` | `node_id`: your own |
| `velux-hub.yaml` | `large_blind_id` and `small_blind_id`: printed when pairing |
| `velux-hub.yaml` | `remote_id`: from the log |
| `velux-hub.yaml`, optional | Texts on the screen |
| `velux_group.yaml` | Entity IDs of your blinds |
| `google_assistant.example.yaml`, optional | Your Google project ID, and the entity ID and name of the blinds |

Never publish your system key, also not in a log or an issue.

## Good to know

- **Position after using the remote.** Solar blinds sleep to save power. After a press on the Velux remote, the position in Home Assistant is not always updated, even with `linked_remotes`. After a command from Home Assistant it is.
- `low_power: true` is required for solar blinds. Without it, they do not wake up.
- A short press on PRG switches the screen off or on.

For pairing problems, see the [troubleshooting page of Home IO Control](https://github.com/laberning/home_io_control/blob/main/docs/troubleshooting.md).

## Based on and related projects

- [Home IO Control](https://github.com/laberning/home_io_control) by Lars Berning: the ESPHome component that this config uses. You need it, ESPHome downloads it by itself
- [Page about the Velux DSL solar blackout blind](https://github.com/laberning/home_io_control/blob/main/docs/devices/velux-dsl.md): pairing and settings for this type of blind
- [Page about linked remotes](https://github.com/laberning/home_io_control/blob/main/docs/configuration/remotes.md): how the board listens to your Velux remote
- [Google Assistant integration for Home Assistant](https://www.home-assistant.io/integrations/google_assistant/): the voice control
- [iown-homecontrol](https://github.com/Velocet/iown-homecontrol) by Velocet: open documentation of the io-homecontrol protocol

## Photos

<!-- Add photos to the images folder (see images/README.md), then remove the comment marks:
![The back of the remote](images/remote-back.jpg)
-->
A photo of the remote will follow.

## Support

Did this save you some time? You can [buy me a coffee](https://buymeacoffee.com/steviev). Questions and improvements are welcome as an issue.

## Status

The files here are a cleaned-up English version of what runs in my house. They pass the ESPHome 2026.12 and Home Assistant configuration checks, but I have not flashed them in exactly this form. If something is wrong, please open an issue.

License: [MIT](LICENSE). `velux-hub.yaml` is based on the starter config of [Home IO Control](https://github.com/laberning/home_io_control), copyright 2026 Lars Berning and other contributors, also under the MIT license. Not affiliated with Velux or Heltec.
