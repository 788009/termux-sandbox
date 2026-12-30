# Termux Sandbox

Termux Sandbox 为 Termux 提供具备**原生性能的 Linux 环境**。它在性能上彻底超越了 Proot，同时将传统 Chroot 繁琐的配置过程（网络、挂载与权限）实现了完全自动化。

无论是追求极致性能的软件编译，还是需要纯净隔离的 Termux 或 Ubuntu 环境（亦可能兼容其他发行版），本项目都能提供“**开箱即用**”的沙盒体验。

> [!CAUTION] 
> 本工具提供的是**环境**隔离。虽然默认模式下限制了对宿主文件的访问，但它**并非安全虚拟机**，请勿用于分析复杂的恶意软件。

![example-enter.jpg](images/example-enter.jpg?raw=true)

<details>
<summary>更多图片（以 Termux in Termux 为例）</summary>

![example-create.jpg](images/example-create.jpg?raw=true)

![example-use.jpg](images/example-use.jpg?raw=true)

</details>

## 核心特色

1. **Chroot 带来的原生性能**：使用 Chroot 而非 Proot 创建隔离环境，实现以原生效率在沙盒内执行操作，但也因此要求 Root 环境。
2. **自动化环境管理**：自动处理原生 Chroot 环境、网络配置、挂载点以及权限设置。
3. **类似 Docker 的导出与导入**：支持像 Docker 一样轻松备份、分享或迁移你的整个沙盒环境。

## 支持的环境

请根据需求选择对应的沙盒环境：

- [**Termux** in Termux](termux/README_zh.md)
- [**Ubuntu** in Termux](ubuntu/README_zh.md) (亦可能兼容其他发行版)
- [**Arch Linux ARM** in Termux](arch/README_zh.md) (亦可能兼容其他发行版)

## 致谢

* 静态 BusyBox 二进制文件由 [EXALAB/BusyBox-static](https://github.com/EXALAB/Busybox-static/blob/main/busybox_arm64) 提供。
* Termux bootstrap 包来自 [Termux 官方项目](https://github.com/termux/termux-packages)。
* Ubuntu Base 包来自 [Ubuntu 官方项目](https://cdimage.ubuntu.com/ubuntu-base)。
* Arch Linux ARM 包来自 [Arch Linux ARM 官方项目](http://os.archlinuxarm.org/os/)。

## 鼓励与支持

如果觉得不错，欢迎点个 Star 支持一下。

## 许可证

MIT License
