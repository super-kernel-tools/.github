<p align="right">
  <strong>English</strong> | <a href="README.zh-CN.md">中文文档</a>
</p>

# SuperKernel Tools

The tools of [SuperKernel](https://github.com/super-kernel), a component-oriented PHP framework for long-running Swoole applications. The framework's components and the developer documentation are in the [super-kernel](https://github.com/super-kernel) organization.

## Repositories

| Repository | Description |
| --- | --- |
| [skernel](https://github.com/super-kernel-tools/skernel) | Command-line project tool for SuperKernel applications: it creates, runs, builds, and packages a project. Published as a standalone binary through [GitHub Releases](https://github.com/super-kernel-tools/skernel/releases) for Linux and macOS, with `.deb` and `.rpm` packages for Linux; it needs no PHP. |
| [homebrew-tap](https://github.com/super-kernel-tools/homebrew-tap) | The Homebrew tap of SKERNEL, for macOS and Linux: `brew install super-kernel-tools/tap/skernel`. Each SKERNEL release updates its formula. |
| [parts](https://github.com/super-kernel-tools/parts) | Prebuilt parts of PHP that SKERNEL links into a managed PHP instead of building PHP on your machine, published through [GitHub Releases](https://github.com/super-kernel-tools/parts/releases) for Linux and macOS. |
| [runtimes](https://github.com/super-kernel-tools/runtimes) | Archived. Prebuilt PHP runtimes for Linux and macOS, whose [GitHub Releases](https://github.com/super-kernel-tools/runtimes/releases) still serve SKERNEL 1.0.0-rc.18 and earlier; SKERNEL 1.0.0-rc.19 and later link PHP from parts instead. |

## Documentation

The [getting-started guide](https://github.com/super-kernel/.github/blob/main/docs/en/guides/getting-started.md) installs SKERNEL and creates, runs, builds, and packages a project with it.

## License

Every tool is released under the [MIT License](https://github.com/super-kernel-tools/.github/blob/main/LICENSE).
