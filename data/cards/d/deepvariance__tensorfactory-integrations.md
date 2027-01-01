# deepvariance/tensorfactory-integrations

⭐ 15 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/deepvariance/tensorfactory-integrations) · [官网](https://tensorfactory.ai/docs/) · 组织维护

**将 TensorFactory 模型端点一键配置到编码工具的 CLI 安装器**

TensorFactory 通过 OpenAI 兼容端点提供 DeepSeek、Qwen、Kimi、GLM 等开放模型；本仓库的 tf CLI（npm 包）负责把该端点接入用户已有的编码工具：安装脚本自动发现本机工具、登录、写入配置并备份文件，支持 doctor 检查与 uninstall 回滚。另提供云端微虚拟机沙箱（内置 OpenCode，默认仅可访问指定主机、不放入 API key，按运行时长计费）。支持 Windows/macOS/Linux，提供安装脚本校验与 SDK/指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令发现并配置本机编码工具，改动前自动备份
- doctor/uninstall/remove 子命令支持检查与回滚
- microVM 云沙箱内置 OpenCode，默认仅允许访问白名单主机
- install.sh 可校验 SHA256 后再执行

## 适用场景

- 给多个编码代理统一配置 TensorFactory 模型端点
- 在云端隔离沙箱中运行编码代理处理任务
- 配置出错时检查并还原工具的原有设置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Use TensorFactory models in your coding tools. One command sets them up.
> L5:  TensorFactory serves open models such as DeepSeek, Qwen, Kimi and GLM behind an OpenAI-compatible
> L11:  The setup command finds the coding tools on a computer, signs in, sets each one up, then shows their status

## 星数曲线

```mermaid
xychart-beta
    title "deepvariance/tensorfactory-integrations 星数(近 2 点)"
    x-axis ["2026-12-17", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-17 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e74b5579cea0` · [字段定义](../../DATASET.md)*
