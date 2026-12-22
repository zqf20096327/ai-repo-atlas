# Kodoque1/sm64-gba

⭐ 20 · C · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Kodoque1/sm64-gba) · 个人维护

**将 SM64 移动与碰撞代码逐位移植到 GBA 的开源项目**

把 Super Mario 64 的移动与碰撞代码移植到 Game Boy Advance，逐帧与未修改的 decomp 参考实现逐位比对验证，并附带一个软件渲染的可玩 demo（四关）。构建流程提供 Dockerfile 与 make 目标，CI 上持续运行 parity、等价性与属性测试；ROM 不分发，需本地构建。README 由 Claude Opus 5.5 撰写，项目定位为对 LLM 编程能力的基准测试。目前仅在模拟器（mGBA、NanoBoyAdvance）中验证，未在真机 GBA 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SM64 移动与碰撞代码逐位移植到 GBA 硬件，附可玩 demo（四关，软件 3D 渲染）
- 每帧与未修改 decomp 参考实现逐位比对，12M 次碰撞直接查询验证
- 提供 Dockerfile 与多个 make 目标（fetch/test/demo/bench-check/dirty-check 等）
- 项目代码与 README 由 Claude Opus 5.5 撰写，定位为 LLM 基准测试

## 适用场景

- 在 GBA 模拟器或烧录卡上运行逐位还原的 SM64 物理 demo
- 研究在 16.78 MHz 无 FPU 平台上的定点优化与逐位一致性验证方法
- 用 bench ROM 在烧录卡上测量不同平台的帧率与周期数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: **Built with Claude Opus 5.5.** The code, the test harness and the
> L26: possible to the original would be a fun benchmark for an LLM, because it
> L82: **Real hardware:** not tested on a GBA yet, only in emulators; see

## 星数曲线

```mermaid
xychart-beta
    title "Kodoque1/sm64-gba 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-30", "2026-12-22"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-23 18 → 2026-12-22 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `34cf05a288bd` · [字段定义](../../DATASET.md)*
