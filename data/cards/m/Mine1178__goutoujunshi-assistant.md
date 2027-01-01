# Mine1178/goutoujunshi-assistant

⭐ 4 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Mine1178/goutoujunshi-assistant) · [官网](https://github.com/Mine1178/goutoujunshi-assistant/releases/latest) · 个人维护 · 中文 README

**给微信聊天用户的 Windows 恋爱回复生成助手**

面向聊天沟通场景的 Windows 桌面工具：用户粘贴或导入聊天记录（txt/log/文件夹增量同步），按对象建立档案（关系背景、说话风格），由配置的 OpenAI 兼容模型接口生成可发送的回复文案。机制上采用本地优先设计，数据写在本机 data/ 目录；不读取微信数据库、不 hook 进程、只粘贴不代发；支持热键唤起、话术库存储、无 API Key 时复制完整提示词到其他模型使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 热键 Ctrl+Alt+M 唤起，剪贴板聊天直接生成回复
- 对象档案与话术库：按人存储关系背景与回复效果
- 本地优先：数据留在本机 data/，只粘贴不自动发送
- 支持任意 OpenAI 兼容接口，默认 DeepSeek

## 适用场景

- 微信聊天中生成回复文案
- 按对象管理沟通背景与话术素材
- 无 API Key 时拼装提示词到其他模型生成

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L3: **把聊天记录，变成一条能直接发出去的话。**
> L46: |**⌨️ 热键唤起**|`Ctrl+Alt+M` 随时叫出窗口；剪贴板里是聊天时直接生成|
> L62: 2. **打开设置**：填入任意 OpenAI 兼容接口的 `Base URL`、`API Key`、模型名（默认 DeepSeek）。

## 星数曲线

```mermaid
xychart-beta
    title "Mine1178/goutoujunshi-assistant 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8e895cd71bd6` · [字段定义](../../DATASET.md)*
