# 腾讯混元 Hunyuan（腾讯）— 对比与换算

- 数据来源：[raw.md](raw.md)（agent 检索 + tvly 补全官方文档，2026-06-14；§8 tvly 补全 2026-06-19）
- 最后更新：2026-06-19

## 1. 基本信息

- 厂商：腾讯
- 主力模型：**Hunyuan-Turbos**（MoE，389B/52B）、Hunyuan-T1、TokenHub 聚合（MiniMax/Kimi/GLM）
- 计费模式：**订阅制（TokenHub Coding Plan + Hy3 Token Plan ¥28/月起）**
- 定位：MoE 架构，复杂逻辑推理、多轮对话；TokenHub 聚合多家模型

> 历史修正：原"计费：未找到"已由 tvly 补全为订阅制（TokenHub Coding Plan + Hy3 ¥28/月起）。

## 2. 原始额度结构

### TokenHub Coding Plan（聚合平台，按调用次数计）

| 档位 | 5h | 周 | 月 |
|------|-----|-----|-----|
| 低档 | ~1,200 次 | ~9,000 次 | ~18,000 次 |
| 高档 | ~6,000 次 | ~45,000 次 | ~90,000 次 |

### Token Plan 个人版

- 通用 Token Plan + Hy Token Plan
- **Hy3 preview 个人版最低 ¥28/月**（Coding / 智能体场景）

来源：[raw.md](raw.md#计费套餐原始)

## 3. 归一化月度上限

### ⚠️ 按调用次数，非按 token

混元 TokenHub Coding Plan 以**调用次数**为限额（非 token），无法直接与其他厂商按 token 的额度横向归一化。

- 低档：~18,000 次/月
- 高档：~90,000 次/月

> `[推断·中可靠度 — 单次调用的 token 量未公开，无法换算为月 token 上限；Hy3 ¥28/月 为明确订阅价]`

## 4. 多模态能力矩阵

| 能力 | 支持 | 备注 |
|------|------|------|
| 图像输入 | ✓ | |
| 文本生成 | ✓ | |
| 图像生成 | ✗ | 未详述 |
| 视频生成 | ✗ | 未详述 |

> 主要为输入理解，原生生成能力官方文档未详述，可靠度：中。

## 5. 编程工具 / Agent

| 客户端 | 支持 |
|--------|------|
| Claude Code | ✓（**Anthropic 协议端点**） |
| Cursor / Cline / Roo Code | ✓（OpenAI 协议端点） |
| OpenAI SDK | ✓（官方兼容） |

- **Anthropic 协议端点**：`https://api.lkeap.cloud.tencent.com/coding/anthropic`
- **OpenAI 协议端点**：`https://api.lkeap.cloud.tencent.com/coding/v3`
- 双端点原生兼容，无需自定义适配。

## 6. 长上下文

- Hunyuan-Turbos：**256K**（上下文，输出上限未明确）

## 7. 工具 / MCP

> 混元原生工具 / MCP 支持官方文档未详述，需进一步确认。

> TokenHub 聚合平台亦提供 MiniMax-M2.5 / Kimi-K2.5 / GLM-5 等模型，编程可跨厂商切换。

## 8. 模型规格

| 模型 | 架构 | 总参数 | 激活参数 | 发布 | 备注 |
|------|------|--------|----------|------|------|
| **Hunyuan 2.0 Think / Instruct** | — | 未公开 | 未公开 | 2025-11 | 当前官方旗舰（TurboS 升级为混元 2.0）；256K 上下文，复杂指令/长文/代码/Agent 全面增强 |
| Hunyuan-TurboS | MoE | 未公开 | 未公开 | 2025 | 文本快思考基座；INDEX 旧表「389B/52B」实为 Hunyuan-Large 数据，TurboS 官方未公开 |
| Hunyuan-Large | MoE | **389B** | **52B** | 2024-11 | 业界已开源最大 Transformer MoE；腾讯云仍提供，角色/通用任务 |

> ⚠️ **INDEX.md 历史勘误**：旧版横评表标「Hunyuan-Turbos（389B/52B）」系张冠李戴——389B/52B 是开源的 **Hunyuan-Large**（2024-11）；闭源 **TurboS** 及新一代 **Hunyuan 2.0** 的参数官方均未公开。当前套餐主力应为 **Hunyuan 2.0**（2025-11）。
>
> 数据来源：[腾讯云混元产品概述](https://cloud.tencent.com)、[IT之家 Hunyuan-Large 2024-11](https://www.ithome.com)。可靠度：Large 389B/52B ✅ 官方开源；TurboS/2.0 ❗ 未公开。
