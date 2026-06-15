# 腾讯混元 Hunyuan（腾讯）— 对比与换算

- 数据来源：[raw.md](raw.md)（agent 检索 + tvly 补全官方文档，2026-06-14）
- 最后更新：2026-06-14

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
