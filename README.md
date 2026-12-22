# 步骤自动展开

简体中文 · [English](https://github.com/iBobby-DSH-Plugins/dsh-auto-work-details/blob/main/README.en.md)

自动展开正在执行的工作步骤，结束时收起，方便跟踪实时进度。

已验证 DSH 0.3.0-rc.4 的源码、自动化检查及隔离 Web 加载，尚未在该版 Desktop 实测。

## 安装与使用

在 DSH Desktop 的「插件 → 添加插件 → Git 仓库」中粘贴以下地址，安装后完全退出并重新打开 DSH。

```text
https://github.com/iBobby-DSH-Plugins/dsh-auto-work-details.git
```

选择「标准」或「紧凑」工作步骤展示，发送一条需要调用工具的消息。无需额外设置。

例如，读取文件时展开过程组，读取结束后自动收起。执行中手动折叠，同一段不会反复打开。

详细和完整展示没有可切换的过程组标题。原生焦点保护或收起动画可能阻止自动折叠。

## 来源与许可

iBobby 的原创代码和文档采用 [MITNC-1.0](LICENSE)。
