# OfferMate for macOS

[下载最新版本](https://github.com/Rofds/offermate-releases/releases/latest) · [自动更新清单](https://github.com/Rofds/offermate-releases/releases/latest/download/latest.json)

适用于搭载 Apple 芯片的 Mac，系统要求为 macOS 13 或更高版本。

## 安装和升级

1. 在最新版本的 Assets 中下载以 `arm64.dmg` 结尾的安装包。
2. 退出正在运行的 OfferMate，打开 DMG，将 OfferMate 拖入“应用程序”。从 0.2.0 预览版升级时，请先手动替换一次。
3. 从“应用程序”启动。0.2.1 起，应用会自动检查这里的新版本。点击侧栏“更新”即可下载、校验并重启。

当前版本使用本地签名，未经 Apple 公证。每次发布均附有 SHA-256 校验文件和 `latest.json`。校验时，将安装包和同名的 `.sha256` 文件保存在同一目录，在该目录运行以下命令，将文件名改为对应版本。

```sh
shasum -a 256 -c OfferMate-0.2.1-arm64.dmg.sha256
```
