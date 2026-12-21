# Forge (AgentForge)

<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**开源的多智能体编排平台，内置成本意识、安全与治理。**

> 本文是英文 [README](README.md) 的翻译摘要，内容以英文版为准。最后同步：2026-12-21。欢迎母语使用者改进译文。

Beta 版 · Apache-2.0 · Python 3.11–3.13 · 最新版本：[![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/)

## 概述

Forge 让团队构建、运行、优化和治理多个协作的 AI 智能体：由主管智能体拆解目标，并行分派给工作智能体，同时跟踪成本、限制工具、记录可验证的审计轨迹。PyPI 包名为 `agentforge-oss`，导入名为 `forge`。开箱即用、无需 API 密钥：默认使用确定性的离线提供者。

本项目是 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 生态的一部分，可独立使用。Linux of AI 是独立的开源项目，与 Linux 基金会没有任何隶属、认可或赞助关系。

## 功能

- 多智能体编排（主管 + 并行工作者）与智能模型路由（`cost_optimized`、`quality_first`、`balanced`、`fixed`）
- 提供者：Anthropic、OpenAI、Amazon Bedrock、Ollama（显式启用）、OpenAI 兼容端点，以及离线确定性提供者
- 调用前预算检查与逐步预算上限；按运行、模型和智能体统计令牌与成本
- 工具沙箱（允许/拒绝列表、超时，危险工具默认拒绝）、RBAC、提示注入启发式检查、PII 脱敏
- SHA-256 哈希链防篡改审计日志（`forge audit`）与策略即代码治理
- 可移植记忆（`agent-memory.v1`）：导出、导入、隔离与审核
- MCP 工具连接器（`[mcp]` 扩展）：按定义哈希审批、防御 rug-pull、默认拒绝地对外提供工具、`forge tools inventory`

## 安装

```bash
pip install agentforge-oss
pip install "agentforge-oss[anthropic,openai]"
pip install "agentforge-oss[mcp]"
```

## 快速开始

```bash
forge run "Plan a product launch and calculate 15% of 3,400" --verbose
forge models
forge audit
forge memory export ./memory-export
forge mcp status
```

## 局限与边界

- 托管提供者（Anthropic、OpenAI、Bedrock、OpenAI 兼容）在 CI 中针对离线的提供者形态模拟实现（provider-shaped offline fakes）进行验证，而不是真实的供应商账户。
- Forge 提供应用层控制，不能替代执行不可信代码时的操作系统级隔离；请在容器或 microVM 中运行此类工具。
- 同一审计文件被多个进程共享时，写入协调由运维方负责。
- Beta 版：1.0 之前 API 仍可能变化。

## 安全

| 公告 | 受影响版本 | 修复版本 |
|---|---|---|
| [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): 凭据可能通过提供者错误和请求 URL 泄露到异常信息、回溯和日志中 | `<= 0.5.5` | `0.5.6` |

报告漏洞：请在 Security 标签页使用 **Report a vulnerability**（GitHub 私密漏洞报告），不要提交公开 issue。详见 [SECURITY.md](SECURITY.md)。

## 完整文档（英文）

命令、配置、API 和全部局限说明请见英文 [README](README.md)。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
