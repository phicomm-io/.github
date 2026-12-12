# OpenIoT Firmware

[简体中文](https://github.com/phicomm-io/.github/blob/main/profile/README.md)

OpenIoT is community-maintained, open-source IoT firmware. Control PHICOMM, ORVIBO and DAIKIN devices and view sensor readings by opening the device IP address in a browser on your home network. Connect to MQTT or Home Assistant, or manage multiple devices remotely with IoTCloud.

**[Project home][home] · [Downloads][downloads] · [Demos][demos] · [Documentation][docs] · [Changelog][log] · [Community][community]**

## Choose your device

| Device | Model or hardware | Firmware and guides |
| --- | --- | --- |
| **TC1** power strip | A1 revision only | [Download][tc1-dl] · [Demo][tc1-demo] · [Install][tc1-flash] · [Guide][tc1] |
| **M1** air quality monitor | Original Wi-Fi module | [Download][m1-dl] · [Demo][m1-demo] · [Install][m1-flash] · [Guide][m1] |
| **A1** air purifier | Original Wi-Fi module | [Download][a1-dl] · [Demo][a1-demo] · [Install][a1-flash] · [Guide][a1] |
| **S30** smart plug | S30M-V1B | [Download][s30-dl] · [Demo][s30-demo] · [Install][s30-flash] · [Guide][s30] |
| **DAIKIN G2** air quality monitor | BRY88AB151K | [Download][daikin-dl] · [Demo][daikin-demo] · [Stock OTA][daikin-flash] · [Guide][daikin] |
| **DAIKIN G3** air quality monitor with display | BRY88BBA15G | [Download][daikin-g3-dl] · [Web][daikin-g3-demo] · [Install][daikin-g3-flash] · [Guide][daikin-g3] |

[G3 screen demo][screen] · [Platform demo][platform-demo] — Explore the LVGL screen and device dashboard with sample data.

- **TC1** supports hardware revision A1 only. The A2 revision is unsupported. The TC1 A1 power strip and A1 purifier require different firmware.
- **M1 and A1** installation guides cover original EMW3080B / MK3080B modules. The M1 Wi-Fi module and [sensor controller][mcu-guide] update separately. You can keep the stock controller for everyday use. We recommend the open-source controller for stock 11.x users and advise 17.x users to keep their stock firmware.

## Setup and updates

- **First installation** — Read [Before flashing][prep], follow the installation link for your device, then use [Quick start][quick] to set up Wi-Fi.
- **Already running OpenIoT Firmware** — Review past releases in the [changelog][log] and follow the [update guide][update] to choose the right file.
- **Device management** — [Local access][local] · [Connect to IoTCloud][cloud] · [Self-hosting][deploy]

## Community and support

[Join QQ group 1021750178][qq] · [Troubleshooting][troubleshooting] · [Report an issue][issues]

Include your model, firmware version, steps to reproduce and, for M1, the sensor controller version. Remove passwords and tokens before sharing logs.

## Contribute

| Project | Contents |
| --- | --- |
| [Device firmware][firmware] | TC1, M1, A1, S30 and DAIKIN G2 / G3 firmware, builds and user guides |
| [Developer documentation][protocols] | Bilingual HTTP / MQTT and controller protocols, configuration compatibility and test vectors |
| [Shared frontend][frontend] | Device WebUIs, IoTCloud and demos |
| [IoTCloud platform][platform] | MQTT access, accounts and deployment |
| [M1 sensor controller][mcu] | Sensors, display, button and buzzer; GPL-3.0 |
| [Public website][website] | Guides, downloads and release archives |

Start with the [contribution guide](https://github.com/phicomm-io/.github/blob/main/CONTRIBUTING.md) and [roadmap](https://github.com/phicomm-io/.github/blob/main/profile/ROADMAP.en.md). Each component documents its own license; third-party code retains its original license. This community project is independent of the manufacturers.

[home]: https://phicomm-io.github.io/en/
[downloads]: https://phicomm-io.github.io/en/downloads/
[docs]: https://phicomm-io.github.io/en/docs/
[log]: https://phicomm-io.github.io/guides/en/release-log.html
[community]: https://phicomm-io.github.io/en/community/
[tc1-dl]: https://phicomm-io.github.io/en/downloads/tc1/
[tc1-flash]: https://phicomm-io.github.io/guides/en/tc1-no-disassembly-ethernet-wifi-ap.html
[tc1]: https://phicomm-io.github.io/guides/en/tc1-guide.html
[m1-dl]: https://phicomm-io.github.io/en/downloads/m1/
[m1-flash]: https://phicomm-io.github.io/guides/en/m1-no-disassembly.html
[m1]: https://phicomm-io.github.io/guides/en/m1-guide.html
[a1-dl]: https://phicomm-io.github.io/en/downloads/a1/
[a1-flash]: https://phicomm-io.github.io/guides/en/a1-no-disassembly.html
[a1]: https://phicomm-io.github.io/guides/en/a1-guide.html
[s30-dl]: https://phicomm-io.github.io/en/downloads/s30/
[s30-flash]: https://phicomm-io.github.io/guides/en/s30-flash.html
[s30]: https://phicomm-io.github.io/guides/en/s30-guide.html
[daikin-dl]: https://phicomm-io.github.io/en/downloads/daikin/
[daikin-flash]: https://phicomm-io.github.io/guides/en/daikin-stock-ota.html
[daikin]: https://phicomm-io.github.io/guides/en/daikin-guide.html
[daikin-g3-dl]: https://phicomm-io.github.io/en/downloads/daikin-g3/
[daikin-g3-flash]: https://phicomm-io.github.io/guides/en/daikin-g3-flash.html
[daikin-g3]: https://phicomm-io.github.io/guides/en/daikin-g3-guide.html
[mcu-guide]: https://phicomm-io.github.io/guides/en/m1-mcu-firmware.html
[prep]: https://phicomm-io.github.io/guides/en/flash-prep.html
[quick]: https://phicomm-io.github.io/guides/en/quick-start.html
[update]: https://phicomm-io.github.io/guides/en/firmware-update.html
[local]: https://phicomm-io.github.io/local/
[cloud]: https://phicomm-io.github.io/guides/en/iotcloud-connect.html
[deploy]: https://phicomm-io.github.io/guides/en/iotcloud-deploy.html
[qq]: https://qm.qq.com/q/9L150V85kk?from=tim
[troubleshooting]: https://phicomm-io.github.io/guides/en/faq.html
[issues]: https://github.com/phicomm-io/.github/issues
[firmware]: https://github.com/phicomm-io/iotcloud-community-firmware
[protocols]: https://phicomm-io.github.io/iotcloud-community-protocols/en/
[frontend]: https://github.com/phicomm-io/iotcloud-community-frontend
[platform]: https://github.com/phicomm-io/iotcloud-community-mqtt
[mcu]: https://github.com/phicomm-io/phicomm_m1_mcu_atsamd20
[website]: https://github.com/phicomm-io/phicomm-io.github.io
[tc1-demo]: https://phicomm-io.github.io/demos/tc1/
[m1-demo]: https://phicomm-io.github.io/demos/m1/
[a1-demo]: https://phicomm-io.github.io/demos/a1/
[s30-demo]: https://phicomm-io.github.io/demos/s30-v1b/
[daikin-demo]: https://phicomm-io.github.io/demos/daikin/
[daikin-g3-demo]: https://phicomm-io.github.io/demos/daikin-g3/
[demos]: https://phicomm-io.github.io/en/demos/
[screen]: https://phicomm-io.github.io/dakin_lvgl/?lang=en
[platform-demo]: https://phicomm-io.github.io/demos/platform/
