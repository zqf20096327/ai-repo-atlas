# yannsouetre/cof

⭐ 11 · HTML · MIT · 推送 2026-12-20 · [GitHub](https://github.com/yannsouetre/cof) · [官网](https://yannsouetre.github.io/cof/) · 个人维护

**把 AI 角色的形象、语音、记忆、心理与权利打包为单一 .cof 开放文件格式**

COF 是一个开放文件格式规范及配套工具集：.cof 为 ZIP 容器，内含 manifest.json 与 8 类元素（人格卡、外貌、LoRA、3D、语音、动作、记忆、心理图谱）及权利/同意记录。提供浏览器版 builder/player/explorer、ComfyUI 节点和 Python CLI（cof-cli），支持校验、导入 Character.AI 导出、以及由编码型 AI agent 按 skill+CLI 流程自动构建文件。角色对话经用户自带的 AI provider key 进行；1.0/1.1 文件对 1.x 工具保持可读。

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

- .cof 单文件打包人格、外貌、语音、3D、记忆、心理与权利/同意记录
- 纯浏览器运行的 builder/player/explorer，无服务器中转
- cof-cli 校验年龄、权利、哈希与脚本；cof validate 为 agent 构建回环
- ComfyUI 节点加载预设的图像、提示词、LoRA、语音与动作并强制权利规则

## 适用场景

- 把 Character.AI 角色导出为可携带的 .cof 备份
- 让编码 agent 按规范自动生成并校验角色文件
- 在聊天应用、生成器或 Blender 中打开同一份角色文件
- 给角色记录同意与用途许可并随文件传递

## 场景标签

 · 领域:AI 角色/开放文件格式

## 证据(README 行号)

> L23: COF is an open file format (`.cof`, a ZIP container) that bundles everything that defines an AI character: personal
> L83: **Player** (1.2.4) — talk with the character of a `.cof` through your own AI provider and key, or the offline Demo.
> L103: **Let an AI agent write it** — COF is designed to be authored by agents: give yours the `cof-author` skill (or poi

## 星数曲线

```mermaid
xychart-beta
    title "yannsouetre/cof 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 12
    line [4, 10, 11, 11]
```

2026-11-10 4 → 2026-12-26 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `544db8fc3332` · [字段定义](../../DATASET.md)*
