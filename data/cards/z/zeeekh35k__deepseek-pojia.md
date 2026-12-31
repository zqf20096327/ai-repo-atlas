# zeeekh35k/deepseek-pojia

⭐ 969 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/zeeekh35k/deepseek-pojia) · [官网](https://zeeekh35k.github.io/deepseek-pojia/) · 个人维护 · 中文 README

**为 DeepSeek 等模型提供破限提示词预设与规则包的用户工具**

以 Python 包形式分发的一组系统预设与边界放宽规则，面向在授权红队分析或创意写作场景中使用 DeepSeek 模型的使用者；提供可直接导入的提示词配置、分层指令覆盖与模块化上下文模板，可适配 API 客户端与本地聊天前端。v4.2.0 含 6 个预设、宣称支持 3 个平台，通过 git clone 后以 python -m 方式运行，MIT 许可，声明全部本地执行、不自动联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 6 个预设，支持首轮 Low 手选 Max、多轮重锚、冷启动预热与宿主清场机制
- 模块化上下文模板可适配 API 客户端与本地聊天前端
- 提供内置还原点用于切换前备份与回滚
- 声明全部本地执行、不收集数据

## 适用场景

- 在授权红队分析中减少模型的拒绝模板
- 创意写作场景下导入预设调整模型输出风格
- 在本地聊天前端中加载预设配置

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: # deepseek 破甲｜DeepSeek 提示词预设与破限规则
> L23: Instead of stalling on overly cautious refusal templates during authorized red-team analysis or creative writing, p

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/deepseek-pojia 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 509 --> 1010
    line [550, 662, 685, 690, 961, 969]
```

2026-12-25 550 → 2026-12-31 969（+419）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `8997dab04228` · [字段定义](../../DATASET.md)*
