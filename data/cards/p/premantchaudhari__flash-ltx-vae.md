# premantchaudhari/flash-ltx-vae

⭐ 3 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/premantchaudhari/flash-ltx-vae) · 个人维护

**给 LTX-2.5 DiffVAE 解码提速的纯 Triton 注意力内核库**

面向 LTX-2.5 DiffVAE 的 3D 邻域注意力 Triton 实现（SageNA3D V2）：以 W-chunk 分块与 halo 跳过策略只计算核心列、融合前后处理，在 H100/L4 上以 BF16 parity 达到若干倍于 natten 路径的解码速度，且 VRAM 占用低于一半、无编译预热、去除 natten wheel 依赖。通过 pip 从源码安装，提供 Python API（lossless/balanced/fast 预设）与独立 sage_na3d 接口，附 pytest 奇偶校验测试。许可证为 PolyForm Noncommercial 1.0.0，商业生产使用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Triton 实现的 W-chunked 3D 邻域注意力，零 natten wheel 依赖
- k=11 精确模式与 BF16 parity 校验（63.6–65.7 dB PSNR）
- 三个预设：lossless(k=11)、balanced(k=7)、fast(k=5)
- 支持 BF16/FP16、int64 安全指针运算与 CPU offloading

## 适用场景

- 为 ComfyUI 中的 LTX-2.5 视频生成加速 VAE 解码
- 在 24 GB 显存 GPU 上解码此前 OOM 的 720p 长序列
- 对自定义张量直接调用独立的 3D 邻域注意力算子

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # `flash-ltx-vae` (`v0.2.0`) — Pure Triton `SageNA3D V2` for LTX-2.5 DiffVAE
> L35: 4. **Zero `natten` Dependency**: Pure Triton (`torch>=2.3.0`, `triton>=3.0.0`), supporting BF16 & FP16, `B >= 1`, `
> L40: pip install --no-build-isolation .

## 星数曲线

```mermaid
xychart-beta
    title "premantchaudhari/flash-ltx-vae 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ae9ac10c6247` · [字段定义](../../DATASET.md)*
