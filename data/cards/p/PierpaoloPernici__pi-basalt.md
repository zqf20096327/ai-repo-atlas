# PierpaoloPernici/pi-basalt

⭐ 10 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/PierpaoloPernici/pi-basalt) · [官网](https://basaltllm.com/) · 个人维护

**让 Pi 编码代理接入并管理 Basalt 服务器模型目录的扩展**

pi-basalt 是 Pi 编码代理的扩展包，将 Pi 连接到本地或远程 Basalt 服务器，自动发现其模型并免手动编辑 models.json 地暴露在 /model 命令中。提供 /basalt 系列命令：浏览各服务器模型加载状态、后台加载/唤醒模型并跟踪进度、查看 GPU 显存/温度/利用率、检查上下文长度与图像视频支持等能力，支持环境变量引用凭据、配置向导与 doctor 诊断。依赖 Node.js ≥22.18 与运行中的 Basalt 服务器，无外部运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型自动发现，免手动编辑 models.json
- 后台加载/切换/卸载模型并跟踪进度
- /basalt status 查看 GPU 显存、温度与利用率
- 凭据经环境变量或本地命令引用，配置文件权限 0600

## 适用场景

- 在 Pi 中用 /model 直接选用本地或远程 Basalt 服务器的模型
- 加载模型前先查看 GPU 显存余量
- 多台 Basalt 服务器统一浏览与切换模型
- 配置或发现问题用 /basalt doctor 诊断

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Connect Pi to local or remote Basalt servers. Pi discovers their models and makes them available in `/model` withou
> L22: You need Pi, Node.js **22.18 or later**, and a running Basalt server. The extension has no external runtime depende
> L27: pi install npm:pi-basalt

## 星数曲线

```mermaid
xychart-beta
    title "PierpaoloPernici/pi-basalt 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-28 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `22ae92e90135` · [字段定义](../../DATASET.md)*
