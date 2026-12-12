# OpenIoT 固件

[English](https://github.com/phicomm-io/.github/blob/main/profile/README.en.md)

OpenIoT 是由社区维护的开放 IoT 固件，支持斐讯、欧瑞博和大金设备。配网后，用浏览器打开设备 IP 就能在家里控制设备、查看读数。也可以接入 MQTT、Home Assistant，或用 IoTCloud 远程管理多台设备。

**[项目首页][home] · [固件下载][downloads] · [在线演示][demos] · [文档中心][docs] · [更新动态][log] · [社群与反馈][community]**

## 按设备选择固件

| 设备 | 型号或硬件版本 | 固件与指南 |
| --- | --- | --- |
| **TC1** 智能排插 | 仅 A1 硬件版 | [下载][tc1-dl] · [演示][tc1-demo] · [免拆安装][tc1-flash] · [使用][tc1] |
| **M1** 空气检测仪 | 原装 Wi-Fi 模组 | [下载][m1-dl] · [演示][m1-demo] · [免拆安装][m1-flash] · [使用][m1] |
| **A1** 空气净化器 | 原装 Wi-Fi 模组 | [下载][a1-dl] · [演示][a1-demo] · [免拆安装][a1-flash] · [使用][a1] |
| **S30** 智能插座 | S30M-V1B | [下载][s30-dl] · [演示][s30-demo] · [安装][s30-flash] · [使用][s30] |
| **大金 G2** 空气检测仪 | BRY88AB151K | [下载][daikin-dl] · [演示][daikin-demo] · [原厂 OTA][daikin-flash] · [使用][daikin] |
| **大金 G3** 带屏空气检测仪 | BRY88BBA15G | [下载][daikin-g3-dl] · [网页演示][daikin-g3-demo] · [安装][daikin-g3-flash] · [使用][daikin-g3] |

[大金 G3 屏幕演示][screen] · [管理平台演示][platform-demo]　使用示例数据体验 LVGL 屏幕和多设备管理。

- **TC1** 请先核对硬件版本。A2 暂不支持，A1 版排插与 A1 空气净化器的固件不能混用。
- **M1 和 A1** 的安装指南适用于原装 EMW3080B / MK3080B 模组。M1 的 Wi-Fi 固件与[传感器主控][mcu-guide]独立升级，日常使用可保留原厂主控。开源主控推荐原厂 11.x 用户使用，17.x 暂不建议迁移。

## 安装与使用

- **首次安装**　阅读[刷机前准备][prep]，按上表对应的安装指南操作，再按[快速开始][quick]配网。
- **已安装 OpenIoT 固件**　在[更新动态][log]查看历史版本和变化，按[升级指南][update]选择对应文件。
- **管理设备**　[本地直连][local] · [接入 IoTCloud][cloud] · [自行部署][deploy]

## 交流与反馈

[加入 QQ 群 1021750178][qq] · [常见问题][troubleshooting] · [提交问题][issues]

反馈时请附上型号、固件版本和复现步骤。M1 请同时注明主控版本。分享日志前请移除密码和令牌。

## 参与开发

| 项目 | 内容 |
| --- | --- |
| [设备固件][firmware] | TC1、M1、A1、S30 与大金 G2 / G3 固件、构建和使用指南 |
| [开发文档][protocols] | HTTP / MQTT、主控协议、配置兼容性与测试向量，中英文集中维护 |
| [统一前端][frontend] | 设备 WebUI、IoTCloud 与在线演示 |
| [IoTCloud 平台][platform] | MQTT 接入、账户管理与部署 |
| [M1 传感器主控][mcu] | 传感器、屏幕、按键与蜂鸣器，GPL-3.0 |
| [公开网站][website] | 安装使用文档、下载与版本归档 |

从[贡献指南](https://github.com/phicomm-io/.github/blob/main/CONTRIBUTING.md)和[路线图](https://github.com/phicomm-io/.github/blob/main/profile/ROADMAP.md)开始。各组件许可见对应仓库，第三方代码保留原许可。项目由社区维护，与原厂无隶属关系。

[home]: https://phicomm-io.github.io/
[downloads]: https://phicomm-io.github.io/downloads/
[docs]: https://phicomm-io.github.io/docs/
[log]: https://phicomm-io.github.io/guides/release-log.html
[community]: https://phicomm-io.github.io/community/
[tc1-dl]: https://phicomm-io.github.io/downloads/tc1/
[tc1-flash]: https://phicomm-io.github.io/guides/tc1-no-disassembly-ethernet-wifi-ap.html
[tc1]: https://phicomm-io.github.io/guides/tc1-guide.html
[m1-dl]: https://phicomm-io.github.io/downloads/m1/
[m1-flash]: https://phicomm-io.github.io/guides/m1-no-disassembly.html
[m1]: https://phicomm-io.github.io/guides/m1-guide.html
[a1-dl]: https://phicomm-io.github.io/downloads/a1/
[a1-flash]: https://phicomm-io.github.io/guides/a1-no-disassembly.html
[a1]: https://phicomm-io.github.io/guides/a1-guide.html
[s30-dl]: https://phicomm-io.github.io/downloads/s30/
[s30-flash]: https://phicomm-io.github.io/guides/s30-flash.html
[s30]: https://phicomm-io.github.io/guides/s30-guide.html
[daikin-dl]: https://phicomm-io.github.io/downloads/daikin/
[daikin-flash]: https://phicomm-io.github.io/guides/daikin-stock-ota.html
[daikin]: https://phicomm-io.github.io/guides/daikin-guide.html
[daikin-g3-dl]: https://phicomm-io.github.io/downloads/daikin-g3/
[daikin-g3-flash]: https://phicomm-io.github.io/guides/daikin-g3-flash.html
[daikin-g3]: https://phicomm-io.github.io/guides/daikin-g3-guide.html
[mcu-guide]: https://phicomm-io.github.io/guides/m1-mcu-firmware.html
[prep]: https://phicomm-io.github.io/guides/flash-prep.html
[quick]: https://phicomm-io.github.io/guides/quick-start.html
[update]: https://phicomm-io.github.io/guides/firmware-update.html
[local]: https://phicomm-io.github.io/local/
[cloud]: https://phicomm-io.github.io/guides/iotcloud-connect.html
[deploy]: https://phicomm-io.github.io/guides/iotcloud-deploy.html
[qq]: https://qm.qq.com/q/9L150V85kk?from=tim
[troubleshooting]: https://phicomm-io.github.io/guides/faq.html
[issues]: https://github.com/phicomm-io/.github/issues
[firmware]: https://github.com/phicomm-io/iotcloud-community-firmware
[protocols]: https://phicomm-io.github.io/iotcloud-community-protocols/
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
[demos]: https://phicomm-io.github.io/demos/
[screen]: https://phicomm-io.github.io/dakin_lvgl/
[platform-demo]: https://phicomm-io.github.io/demos/platform/
