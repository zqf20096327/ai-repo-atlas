# MSkill1/zynkbot

⭐ 10 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/MSkill1/zynkbot) · [官网](containai.ai) · 个人维护

**本地优先的个人 AI 助手：记忆存在自己设备上**

用 Rust 编写的私人 AI 助手，同一后端运行于 Android 与桌面（Windows/Linux）。核心是本地结构化记忆系统：对话被处理为事实、偏好与关系并存储在本机数据库，支持混合实体+语义检索、矛盾检测与可编辑记忆。默认运行自带 4B 本地模型 Sophro，完全离线；也可通过自备 API key 接入云端模型。支持设备间加密同步、RAG 知识库、唤醒词语音、多种安全模式。预编译二进制无需编译，桌面预编译版本地模型仅 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地结构化记忆图：语义检索、矛盾检测、关系可视化
- 自带 4B 模型 Sophro，首次运行下载、完全离线；云模型经自有 API key 可选接入
- 纯 Rust ML：嵌入、NER、安全分类基于 Candle，无 Python 运行时
- ZynkSync 跨设备加密同步与本地加密备份

## 适用场景

- 在手机和电脑上保存私人对话记忆并跨设备同步
- 离线环境下使用 AI 助手而数据不离开设备
- 上传文档做本地 RAG 知识库问答
- 记录饮食、购物等日常偏好并获得基于记忆的建议

## 场景标签

`AI 助手` `文档问答` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L9: Zynkbot is a private AI assistant for your phone and computer, built in Rust. The same Rust backend — memory system,
> L11: It runs on its own local model: Sophro, Zynkbot's own 4B model, is downloaded at first run on phones and computers 
> L23: The memory system is the core. Every conversation is processed into structured memories — facts, preferences, conte

## 星数曲线

```mermaid
xychart-beta
    title "MSkill1/zynkbot 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7a3910a2e12d` · [字段定义](../../DATASET.md)*
