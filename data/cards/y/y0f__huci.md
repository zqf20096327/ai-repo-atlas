# y0f/huci

⭐ 7 · C# · MPL-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/y0f/huci) · [官网](https://hu.ci) · 个人维护

**在 VRChat 与浏览器中运行的着色器 LLM 会话猫**

一只黑色的猫角色，底层是 135M 参数的 SmolLM2-135M-Instruct 微调模型，推理完全在 GPU 片段着色器中完成：权重与激活存入纹理，每层拆为六次绘制，token 采样也在 GPU 上进行，无任何后端服务器。浏览器版经 WebGL2 运行（python http.server 启动），VRChat 版为 Unity 2022.3 世界项目，同房间玩家共享同一只猫、各自 GPU 上运行模型副本。支持微调训练其他角色（需 CUDA GPU），模型常出错、仅支持英文、上下文 512 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 135M 参数 LLM 完全运行于 GPU 片段着色器（权重存纹理、六次绘制/层）
- VRChat 世界内共享会话：提问者的 GPU 采样，其他玩家各自副本复现
- 提供微调流程（7,500 条角色对话微调）与导出器，兼容 SmolLM2 系列其他规格
- 内置着色器正确性自检：与 PyTorch 参考分数偏差小于 0.0001

## 适用场景

- 在 VRChat 世界里放置一只可对话的猫与玩家互动
- 在浏览器中体验无服务器的本地 LLM 3D 场景
- 按自己的角色设定微调并导出新的着色器模型

## 场景标签

`聊天机器人` `微调` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3:  A dumb talking cat for VRChat and the browser.
> L13: runs on your own GPU, so there is no server behind it.

## 星数曲线

```mermaid
xychart-beta
    title "y0f/huci 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-30 7 → 2027-01-01 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `bb503560b3bd` · [字段定义](../../DATASET.md)*
