# cfv for TerraMaster TOS

运行 cfv，在执行 NAS 任务前检查 JSON、YAML、TOML 等配置文件的语法。上游开发者为 The Boeing Company and contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-config-file-validator/releases)

```sh
cfv check ./config
```

把 config 换成要检查的目录或文件。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/Boeing/config-file-validator/releases/tag/v3.0.0) · [对应版本源码](https://github.com/Boeing/config-file-validator/tree/v3.0.0)
