# Fabian-Galvez/DensePack

⭐ 45 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Fabian-Galvez/DensePack) · [官网](https://fabian-galvez.github.io/DensePack/) · 个人维护

**给 Claude Code/Cowork 用户的会话省钱插件：把文本打包成小图省 token**

以 Claude Code 插件形式提供，将 agent 读取的文件与 Bash 输出渲染为图片（用 FreeType 绘制），利用图像按 28×28 像素计费的机制降低 token 消耗；README 给出的基准显示整会话花费下降 45.0%–52.8%（Opus 5.5），搭配 Sonnet 子代理时为 58.9%–70.8%。原文文本副本保留在本地 .claude/densepack-vault，对短读取、随机 ID 等误读风险提供多道防护，并阻止不匹配的 Edit。限制：超过 1,000,000 字节的文件保持文本，中日韩字符占比高时也保持文本，Haiku 始终收到文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将文件与 Bash 输出打包为图片，整会话成本下降 45.0%–70.8%（README 基准数据）
- 误读防护：精确文本副本本地保存、Edit 前置校验、≤20 行读取返回文本
- 提供 /densepack、/maxpack、/densetext 等一组斜杠命令控制打包与回退
- bench/ 目录附带脚本，可在本机复跑基准

## 适用场景

- 长会话反复读代码文件时降低 Claude Code 花费
- 在 Pro/Max 订阅额度内用同样预算跑更多会话
- 让 Opus 主代理把读取工作交给 Sonnet 子代理进一步省费用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The DensePack plugin works in Claude Code and in Cowork. The plugin and the right-click tool render their images wi
> L78: DensePack saves by packing what the agent reads and the output of its commands into images. The files that the agen

## 星数曲线

```mermaid
xychart-beta
    title "Fabian-Galvez/DensePack 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-09", "2026-12-21"]
    y-axis "stars" 42 --> 46
    line [43, 44, 45, 45]
```

2026-11-22 43 → 2026-12-21 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f7a6e30963e1` · [字段定义](../../DATASET.md)*
