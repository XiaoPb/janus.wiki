# Janus 帮助

[English](https://github.com/XiaoPb/janus/wiki/Home-en)

从左侧按模块查阅操作步骤；点击主窗口顶栏的帮助图标，或从「设置 → 关于与更新 → 打开帮助」进入，无需联网。图示随当前界面更新，展示 Windows 实际窗口及操作；绘图例使用示例 CSV。

## 按任务查找

| 想做什么 | 从哪里开始 |
| --- | --- |
| 验证收发是否通 | [串口与 VT100](https://github.com/XiaoPb/janus/wiki/uart)、[BLE](https://github.com/XiaoPb/janus/wiki/ble)、[TCP](https://github.com/XiaoPb/janus/wiki/tcp)或 [MQTT](https://github.com/XiaoPb/janus/wiki/mqtt) |
| 让网络客户端操作串口参数 | [RFC 2217](https://github.com/XiaoPb/janus/wiki/rfc2217)。普通 TCP 只传输字节，不协商串口参数。 |
| 从收到的字节中提取数值 | [设备协议与记录](https://github.com/XiaoPb/janus/wiki/protocols)。先对照数据类型、行结束符、分隔符或二进制字节序。 |
| 打开文件或实时波形并做测量 | [绘图与 CSV](https://github.com/XiaoPb/janus/wiki/plot)。本地 CSV 图和实时协议图不需要反复切换页面。 |
| 复用测试步骤 | [自动化](https://github.com/XiaoPb/janus/wiki/automation) 与 [Lua 指南](https://github.com/XiaoPb/janus/wiki/lua-guide) |
| 核对设备固件或产测结果 | [固件升级](https://github.com/XiaoPb/janus/wiki/ota)与 [GH3220 离线产测](https://github.com/XiaoPb/janus/wiki/factory)；离线结果不代表真机通过。 |

本指南以当前 [Janus v0.5.1](https://github.com/XiaoPb/janus/releases/tag/v0.5.1) 为准；交流和安装请参阅[关于、更新与反馈](https://github.com/XiaoPb/janus/wiki/updates)。较早的安装包若没有顶栏帮助图标，仍可从「关于与更新」进入。本版本提供 Windows x64、macOS Apple Silicon 和 Ubuntu 24.04 x64 安装包。

本版本提供 Windows 和 Linux 安装包；macOS 因 GitHub 托管 Runner 资源未分配，本版未产包。

## 工作区

- [工作区与快捷键](https://github.com/XiaoPb/janus/wiki/workspace)

## 设备连接

- [串口与 VT100](https://github.com/XiaoPb/janus/wiki/uart)
- [蓝牙 BLE](https://github.com/XiaoPb/janus/wiki/ble)
- [TCP 客户端与服务端](https://github.com/XiaoPb/janus/wiki/tcp)
- [RTT](https://github.com/XiaoPb/janus/wiki/rtt)
- [RFC 2217](https://github.com/XiaoPb/janus/wiki/rfc2217)
- [MQTT 连接与消息](https://github.com/XiaoPb/janus/wiki/mqtt)

## 协议与绘图

- [设备协议与记录](https://github.com/XiaoPb/janus/wiki/protocols)
- [协议测试用例](https://github.com/XiaoPb/janus/wiki/protocol-tests)
- [绘图与 CSV](https://github.com/XiaoPb/janus/wiki/plot)

## 自动化

- [定时、序列与回复](https://github.com/XiaoPb/janus/wiki/automation)
- [Lua 使用指南](https://github.com/XiaoPb/janus/wiki/lua-guide)
- [Lua API 参考](https://github.com/XiaoPb/janus/wiki/lua-api)

## 工具与升级

- [工具箱](https://github.com/XiaoPb/janus/wiki/tools)
- [固件升级](https://github.com/XiaoPb/janus/wiki/ota)
- [GH3220 离线产测](https://github.com/XiaoPb/janus/wiki/factory)

## 设置与更新

- [设置与存储](https://github.com/XiaoPb/janus/wiki/settings)
- [Janus MCP 工具参考](https://github.com/XiaoPb/janus/wiki/mcp-tools)
- [关于、更新与反馈](https://github.com/XiaoPb/janus/wiki/updates)
