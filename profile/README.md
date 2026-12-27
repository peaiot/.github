<p align="center"><img src="https://senselab.peaiot.com/stack.svg" alt="SenseLab 架构" width="440"></p>

# peaiot

工业物联网与边缘计算的开源实践。

[![release](https://img.shields.io/github/v/release/peaiot/SenseLab?label=release&sort=semver)](https://github.com/peaiot/SenseLab/releases)
[![license](https://img.shields.io/github/license/peaiot/SenseLab?label=license)](https://github.com/peaiot/SenseLab/blob/main/LICENSE)
[![stars](https://img.shields.io/github/stars/peaiot/SenseLab?label=stars)](https://github.com/peaiot/SenseLab/stargazers)

## SenseLab

工业 RS485 设备客户端：用一条命令复核 Modbus RTU 应答、连接 SenseLab 设备、检查采样计划。
CLI 内置 10 个技能，支持离线查阅仪表资料、保存现场笔记，并通过 MCP 为 AI 助手提供只读工具；需要嵌入自有应用时，可直接使用 C17 SDK。

Industrial RS485 device client: verify Modbus RTU responses, connect to SenseLab devices, and inspect sampling plans from a single command. The CLI ships 10 built-in skills — an offline meter knowledge base, field notes, and read-only MCP tools for AI assistants — plus a C17 SDK for embedding it into your own application.

```sh
curl -fsSL https://github.com/peaiot/SenseLab/releases/latest/download/install.sh -o install-senselab.sh &&
  sh install-senselab.sh
senselab doctor
```

- 官网 / Website: https://senselab.peaiot.com/
- 客户端与文档 / Client & docs: https://github.com/peaiot/SenseLab
- 正式版本 / Releases: https://github.com/peaiot/SenseLab/releases
- 问题反馈 / Issues: https://github.com/peaiot/SenseLab/issues

## 其他公开项目 / Other repositories

- [peaedge](https://github.com/peaiot/peaedge) — 豌豆物联边缘节点
- [modbus-server](https://github.com/peaiot/modbus-server) — Modbus Server, Support TCP and RTU
