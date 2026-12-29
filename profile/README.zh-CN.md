<p align="right">
  <a href="README.md">English</a> | <strong>中文文档</strong>
</p>

# SuperKernel Tools

这里是 [SuperKernel](https://github.com/super-kernel) 的工具。SuperKernel 是面向长驻 Swoole 应用的组件化 PHP 框架，它的组件和开发者文档在 [super-kernel](https://github.com/super-kernel) 组织。

## 仓库

| 仓库 | 说明 |
| --- | --- |
| [skernel](https://github.com/super-kernel-tools/skernel) | SuperKernel 应用的命令行项目工具，用于创建、运行、构建和打包项目。以独立的二进制文件通过 [GitHub Releases](https://github.com/super-kernel-tools/skernel/releases) 发布，支持 Linux 和 macOS，并为 Linux 提供 `.deb` 和 `.rpm` 安装包，不需要 PHP。 |
| [homebrew-tap](https://github.com/super-kernel-tools/homebrew-tap) | SKERNEL 的 Homebrew tap，适用于 macOS 和 Linux：`brew install super-kernel-tools/tap/skernel`。每个 SKERNEL 发布都会更新其中的 formula。 |
| [parts](https://github.com/super-kernel-tools/parts) | 预构建的 PHP 零件，SKERNEL 用它们链接出托管 PHP，有了它们就不必在你的机器上构建 PHP。通过 [GitHub Releases](https://github.com/super-kernel-tools/parts/releases) 发布，支持 Linux 和 macOS。 |
| [runtimes](https://github.com/super-kernel-tools/runtimes) | 已归档。面向 Linux 和 macOS 的预构建 PHP 运行时，它的 [GitHub Releases](https://github.com/super-kernel-tools/runtimes/releases) 仍供 SKERNEL 1.0.0-rc.18 及更早版本下载；SKERNEL 1.0.0-rc.19 及更高版本改用 parts 中的零件链接 PHP。 |

## 文档

[入门指南](https://github.com/super-kernel/.github/blob/main/docs/zh-CN/guides/getting-started.md)讲解如何安装 SKERNEL，并用它创建、运行、构建和打包项目。

## 许可证

所有工具都以 [MIT 许可证](https://github.com/super-kernel-tools/.github/blob/main/LICENSE) 发布。
