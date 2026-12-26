# SeannyQuest/tonemaker

⭐ 10 · Python · MIT · 推送 2026-08-24 · [GitHub](https://github.com/SeannyQuest/tonemaker) · [官网](https://seannyquest.github.io/tonemaker/) · 个人维护

**让 LLM 按文字描述生成与校验 Line 6 POD Go 吉他音色预设**

将 POD Go 的 .pgp 预设文件（可编辑 JSON）作为数据处理的命令行工具与浏览器应用：读取、编辑、构建并校验预设，附带一份交给 LLM 的知识包（cheat sheet/context），用户向 Claude/ChatGPT/本地模型描述想要的音色后，LLM 返回音色 spec，工具据此确定性构建 .pgp 并验证模型 id 可被设备导入。浏览器版无需安装、本地运行不上传；另提供 Claude Project 的 drop-in 配置。仅支持未加密的个人导出，检测并拒绝 DRM 商业包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取/编辑/构建 .pgp 预设并预先校验模型 id，防止设备拒载
- 知识包+工作流：任意 LLM 输出音色 spec，CLI 确定性构建
- 浏览器版本地运行，无需安装注册
- harvest 命令从真实导出扩充模型库

## 适用场景

- 用自然语言让 LLM 帮我调出想要的 POD Go 音色
- 检查已有 .pgp 预设的信号链和参数
- 批量编辑或备份自己的 POD Go 预设

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Edit Line 6 **POD Go** guitar tones as data — and design them by describing what you want to
> L5: interface, but its preset files (`.pgp`) are editable JSON, so this tool reads, edits, builds, and
> L54: 2. The LLM replies with a tone spec (JSON) or a set of `tonemaker` commands.

## 星数曲线

```mermaid
xychart-beta
    title "SeannyQuest/tonemaker 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `bab238a2559a` · [字段定义](../../DATASET.md)*
