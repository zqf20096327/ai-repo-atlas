# asterisk-labs/rumi

⭐ 63 · C · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/asterisk-labs/rumi) · [官网](http://asterisk.coop/rumi/) · 组织维护

**面向 AI4EO 的无状态栅格存储格式与多语言读写库**

Rumi（克丘亚语'石头'）将影像或数据立方切分为独立压缩的 GeoZL 帧，索引保存在外部小头文件中，读取时仅取所需帧。GDAL 栅格模型扩展了时间维度，支持 einops 记法的模式重排、单次调用并发批量读取、多线程解码，以及通过 DLPack 向 PyTorch/JAX/CuPy 的零拷贝数组和 NVIDIA/AMD/Intel/Apple GPU 直读。提供 Python、R、Julia、JavaScript 绑定和 C API，格式在 1.0 前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Image (B,Y,X) 与 Cube (T,B,Y,X) 带仿射变换、CRS 与日期的存储
- read_many 一次调用并发读取多文件窗口，适配训练数据加载器
- NVIDIA/AMD/Intel/Apple GPU 直读 PyTorch 张量，NumPy/PyTorch/JAX/TF 零拷贝
- Karu 后端支持本地、HTTP、S3、GCS、Azure、Hugging Face 等来源

## 适用场景

- 为 AI4EO 训练构建多文件并发读取的数据加载器
- 按时间与波段组织带 CRS 的遥感数据立方
- 在浏览器中通过 MapLibre playground 查看栅格帧

## 场景标签

 · 领域:AI4EO/地理空间数据基础设施

## 证据(README 行号)

> L14: Rumi is stateless raster storage for AI4EO. It cuts an Image or a Cube into
> L28: - **Minibatches in one call**, with `read_many` fetching windows from many files
> L32: - **Direct GPU reads** into a PyTorch tensor on NVIDIA, AMD, Intel and Apple GPUs. On

## 星数曲线

```mermaid
xychart-beta
    title "asterisk-labs/rumi 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 55 --> 64
    line [56, 57, 60, 61, 62, 63, 63]
```

2026-12-02 56 → 2027-01-01 63（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `bf340e0e6489` · [字段定义](../../DATASET.md)*
