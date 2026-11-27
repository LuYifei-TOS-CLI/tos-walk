# walk for TerraMaster TOS

使用 `walk` 在终端快速浏览本地文件和目录。上游开发者为 Anton Medvedev，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-walk/releases)

打开资料目录，用方向键浏览，按回车进入选中的目录。

```sh
walk /Volume1/资料
```

## 隐私与来源

命令以当前终端用户权限读取目录列表。主动使用删除或粘贴功能会改动本地文件。通过用户的 Shell 配置，可将退出时选中的目录用于下一条命令。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/antonmedv/walk) · [二进制发行](https://github.com/antonmedv/walk/releases/tag/v1.14.0)
