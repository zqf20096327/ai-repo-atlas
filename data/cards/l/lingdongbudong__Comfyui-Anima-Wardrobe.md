# lingdongbudong/Comfyui-Anima-Wardrobe

⭐ 33 · Python · NOASSERTION · 推送 2026-11-24 · [GitHub](https://github.com/lingdongbudong/Comfyui-Anima-Wardrobe) · [官网](https://registry.comfy.org/nodes/comfyui-anima-wardrobe) · 个人维护 · 中文 README

**ComfyUI 角色造型与提示词槽位仲裁插件，防止标签互相覆盖**

ComfyUI 自定义节点包，包含角色造型台（服装/姿势/表情/场景槽位）、从 5981 个女性角色库按热度加权的随机抽卡节点、NSFW 五级判定节点与跨插件标签仲裁器。核心机制是「槽位契约 + 声明序号」：服装等 sticky 槽先写锁定，角色特征等 replaceable 槽后写覆盖，仲裁器放在链路末端可保护上游插件标签。零第三方 Python 依赖，预设数据随插件分发，界面中英双语。采用 PolyForm Strict 许可，禁止商用与二次分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 槽位契约 + 声明序号机制，sticky 槽先写锁定、replaceable 槽后写覆盖
- 5981 个女性角色库热度加权抽卡，自动补 trigger 与特征标签
- 表情随姿势/服装动作语义自动匹配，抽取等级按 NSFW 五级标度控制
- 零第三方依赖，自带 73 项自检脚本与工作流校验工具

## 适用场景

- 在 ComfyUI 工作流中统一管理多插件写入的提示词标签
- 一键随机生成互相合理的服装/姿势/表情/场景组合
- 排查工作流中某个标签为什么没被保护或被覆盖

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L18: Anima **角色造型台**（服装 / 姿势 / 场景）+ **跨插件标签仲裁器**。
> L23: 在 ComfyUI 里，多个插件都能往同一条提示词里写标签，而 `STRING` 连线不带任何元数据 ——
> L47: |`AnimaTagArbiter` **Anima 标签仲裁器**|最多汇总 4 路来源（本插件声明 / 任意插件的裸文本），按契约裁决。**放在链路末端即可保护上游所有插件。**|

## 星数曲线

```mermaid
xychart-beta
    title "lingdongbudong/Comfyui-Anima-Wardrobe 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-08"]
    y-axis "stars" 22 --> 34
    line [23, 24, 25, 26, 28, 29, 30, 31, 32, 33, 33]
```

2026-11-08 23 → 2026-12-08 33（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `158c82cc8f6c` · [字段定义](../../DATASET.md)*
