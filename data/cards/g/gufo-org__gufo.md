# gufo-org/gufo

⭐ 1,741 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/gufo-org/gufo) · [官网](https://gufo.blog) · 组织维护

**AMD Ryzen AI 硬件的统一推理引擎：多模态模型单二进制部署**

面向带统一内存的 AMD Ryzen AI 机器（Strix Halo、Gorgon Halo、Strix Point、Gorgon Point，32–192 GiB）的推理引擎，以单个二进制提供文本、嵌入、重排、语音识别、语音合成、图像、视频和音乐模型服务，经 OpenAI 兼容 API 输出，内核针对 RDNA 3.5 调优。按模型类别与槽位管理（每类最多两个模型），内置面向 coding agent 的长对话缓存，支持扩展安装额外模型，跨双机经 USB4 运行大模型。运行于 Linux 与 Windows，提供容器化 quickstart 及 Debian/Arch 包、Nix 与源码构建。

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

- 单二进制服务文本/嵌入/语音/图像/视频/音乐模型，OpenAI 兼容 API
- 针对 AMD 统一内存 APU 与 RDNA 3.5 编写并调优内核
- 面向 coding agent 重发长对话场景的缓存设计
- 扩展注册表安装模型扩展，支持 Loom 包

## 适用场景

- 在 Strix Halo 等本地 APU 机器上部署本地 LLM 服务
- 为 coding agent 提供带缓存的 OpenAI 兼容推理后端
- 本地运行图像/语音等多模态模型服务

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L14: Gufo is an open-source inference engine for AMD Ryzen AI machines with
> L17: recognition, speech synthesis, image, video and music models over
> L114: Any OpenAI client works with the base URL `http://localhost:8080/v1`: Open

## 星数曲线

```mermaid
xychart-beta
    title "gufo-org/gufo 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1211 --> 1789
    line [1259, 1278, 1287, 1295, 1303, 1313, 1325, 1339, 1351, 1376, 1400, 1426, 1450, 1497, 1517, 1536, 1552, 1562, 1577, 1589, 1616, 1642, 1655, 1681, 1709, 1728, 1741]
```

2026-11-25 1,259 → 2026-12-24 1,741（+482）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5b64df0c9a8c` · [字段定义](../../DATASET.md)*
