# 小米（小米大模型 MiLM/MiMo）— 对比与换算

- 数据来源：[raw.md](raw.md)（agent 检索官方 + 第三方来源，2026-06-14；§8 补全 2026-06-19）
- 最后更新：2026-06-19

## 1. 基本信息

- 厂商：小米（小米集团）
- 主力模型：**MiMo V2.5 系列**（旗舰推理 1T 总/42B 激活、专为 Agent/Coding 设计的 MiMo-V2.5-Pro；全模态 V2-Omni；轻量 Flash）
- 计费模式：**Token 套餐**（按 Credit 计费，有明确月费）+ API 按需。新用户送 80 元。
- 定位：全模态 + 超长上下文（1M Token）+ 高度兼容 OpenAI/Anthropic 协议 + 开源。

## 2. 原始额度结构

### Token 套餐（按月，2026 年 4 月推出）

| 套餐档位 | 月费（¥）| 首购 88 折 | Credits 额度 |
|---------|-----------|-----------|-----------|
| Lite | 39 | 34.32 | **0.6 亿（60M）Credits** ≈ 120 任务 |
| Standard | 99 | 87.12 | **2 亿（200M）Credits** ≈ 400 任务 |
| Pro | 329 | 289.52 | **7 亿（700M）Credits** ≈ 1400 任务 |
| Max | 659 | 579.92 | **16 亿（1600M）Credits** ≈ 3200 任务 |

- **Credit 与 Token 换算**：**MiMo-V2-Omni 256k 1 Token = 1 Credit；MiMo-V2-Pro 256k 1 Token = 2 Credits**。取消 5 小时 token 使用限额，支持集中消耗。Token Plan 覆盖 V2/V2.5 共 9 款模型（含 asr/tts/voiceclone/voicedesign）。
- **年度套餐**：4 档位，连续包年 88 折。
- **特殊优惠**：夜间 0:00-8:00（UTC 16-24）0.8x 消耗系数、首购 88 折一次、连续包年 88 折、降价最高 99%（跟进 DeepSeek）。

来源：[raw.md](raw.md#计费套餐原始)。可靠度：高（官方文档）。

### API 按 Token

- 未在搜索结果中找到官方 API 定价详细表（如每百万 tokens 输入/输出价格）。
- Credit 与 Token 兑换率已明确：Omni 1:1、Pro 1:2（见 §2）。

## 3. 归一化月度上限

### 现已可归一化（换率已明确）

小米 Token 套餐 = **Credits 配额 × 模型换率**。换算规则：**MiMo-V2-Omni 256k 1 Token = 1 Credit；MiMo-V2-Pro 256k 1 Token = 2 Credits**。

| 套餐 | Credits | Omni 1:1 → Token | Pro 1:2 → Token | 约等于 |
|------|---------|------------------|-----------------|--------|
| Lite | 0.6 亿 | 6 亿 | 3 亿 | ≈ 120 任务 |
| Standard | 2 亿 | 20 亿 | 10 亿 | ≈ 400 任务 |
| Pro | 7 亿 | 70 亿 | 35 亿 | ≈ 1400 任务 |
| Max | 16 亿 | 160 亿 | **80 亿** | ≈ 3200 任务 |

- 夜间 0:00-8:00（UTC 16-24）0.8x 消耗系数，实际可用量再上浮 ~25%。
- 取消 5 小时 token 使用限额，支持集中消耗。

### 与 MiniMax 对比（Pro 模型 2x 口径，保守）

> 已知 MiniMax Plus ~6 亿 M3 token/月。小米按 Pro 模型 1:2 保守口径换算：

- 小米 Standard（10 亿）/ Pro（35 亿）/ Max（**80 亿**）均显著高于 MiniMax Plus（6 亿）。
- 即便用 Pro 模型最贵的 1 Token = 2 Credits 口径，小米 Max 仍达 80 亿 token，是 MiniMax Plus 的 ~13 倍。
- 若用 Omni 1:1 口径，小米 Max = 160 亿 token，差距更大。

来源：[Token Plan FAQ](https://mimo.mi.com/docs/zh-CN/quick-start/faq/token-plan)、[订阅说明](https://mimo.mi.com/docs/zh-CN/tokenplan/Token%20Plan/subscription)。可靠度：✅（官方文档，换率明确）。

### API 成本换算参考（仍缺失官方按量定价）

由于未找到官方 API 按 token 定价（如每百万 tokens 输入/输出价格），无法做 ¥/M token 换算；但订阅制下可用 Credits ÷ 月费估算单价（如 Max：16 亿 Credit / ¥659 ≈ 240 万 Credit/¥，Pro 模型即 120 万 token/¥）。

## 4. 多模态能力矩阵

| 能力 | 支持 | 备注 |
|------|------|------|
| 图像输入 | ✓ | |
| 视频输入 | ✓ | 支持超 10 小时长音频理解 |
| 音频输入 | ✓ | 环境声分类、多说话人分离 |
| 文本输入 | ✓ | |
| 图像生成 | ✓ | |
| 视频生成 | ✓ | |
| 语音/音频生成 | ✓ | 通过 MiMo-V2-TTS |
| 文档生成 | ✓ | Word/Excel/PDF/PPT |
| 跨模态生成 | ✓ | |

> MiMo-V2-Omni 原生全模态架构（非后期集成），256K 上下文。综合表现超越 Gemini 3 Pro（音频理解和多模态）。来源：官方发布 + 第三方评测。可靠度：✅（官方发布）。缺口：❓ 官方文档未详细说明技术实现细节（依赖第三方评测）。

## 5. 编程工具 / Agent

### 支持的开发工具

| 客户端 | 支持 | 来源 |
|--------|------|------|
| Claude Code | ✓ | [mimo.mi.com/docs/integration/opencode](https://mimo.mi.com/docs/integration/opencode)（官方文档） |
| Cline | ✓ | 推理支持 |
| Cursor | ✓ | Custom OpenAI Provider |
| OpenClaw | ✓ | |
| Kilo Code | ✓ | |
| Hermes Agent | ✓ | |
| CodeBuddy Code | ✓ | |

- **API 兼容端点**：
  - OpenAI 兼容：`https://api.xiaomimimo.com/v1`
  - Anthropic 兼容：支持 Claude Code 格式
  - 认证：`api-key` HTTP header

### 编程专用产品：MiMo Code

- 无限上下文支持
- 基于 OpenCode 构建（MIT 协议开源）
- 专门面向长程自动化编程任务
- 围绕"计算、记忆、进化"三个核心主题设计

来源：[mimo.mi.com/docs/integration/opencode](https://mimo.mi.com/docs/integration/opencode)。可靠度：高（官方文档）。

### 本地部署

- MIT 协议开源
- 个人开发可用 Ollama 一键部署
- 资源受限设备推荐 llama.cpp（CPU 优化）

来源：第三方分析（36Kr）。可靠度：⭐⭐⭐。缺口：❓ 官方未明确开源模型列表。

## 6. 长上下文

- **最大支持**：**1M Token**（MiMo V2.5 系列）
- 原生 32K 序列长度训练
- 无需额外处理技巧
- 取消长上下文阶梯定价（256K 与 1M 统一价格）
- 支持数千次工具调用而不失连贯性

> 适用于全代码库分析。来源：官方技术解析（超长上下文技术解析）。可靠度：✅（官方 + 第三方）。

## 7. 工具 / MCP

| 项目 | 支持 |
|------|------|
| 联网搜索 | ✓（MiMo-V2-Flash，2026-03-03 更新支持实时网络信息获取）|
| 代码执行 | ✓（支持反复工具调用，适合复杂 Agent 编程任务）|
| Function Calling | ✓（支持数千次工具调用，实测案例：4.3 小时完成 672 次调用）|

### MCP 支持

- ❓ **无明确 MCP 支持信息**：搜索结果未提及是否正式支持 MCP 协议
- ⚠️ 需要官方文档确认

### 小米生态集成

- 小爱同学 API（语音交互 / NLP）
- 硬件生态集成（汽车、手机、智能家居）
- Miclaw AI Agent（系统级 AI Agent，2026-03-06 内测）

> 豆豆搜索插件、知识库对接、Function Calling 已确认，但 MCP 未明确。代码执行确认（反复工具调用实测案例）。小米生态集成显著。来源：官方文档 + 第三方分析。可靠度：✅。

## 8. 模型规格

| 模型 | 架构 | 总参数 | 激活参数 | 发布 | 备注 |
|------|------|--------|----------|------|------|
| **MiMo-V2.5-Pro** | MoE | **1T** | **42B** | 2026-04 | 旗舰推理，专为 Agent/Coding 设计；Token Plan 1 Token = 2 Credits |
| MiMo-V2-Omni | 原生全模态 | 1T | 42B | 2026-04 | 全模态（文/图/音/视），综合超 Gemini 3 Pro；Token Plan 1 Token = 1 Credit |
| MiMo-V2.5-Flash | MoE | — | — | 2026-04 | 轻量快速版 |
| MiMo-V2-TTS | Dense（TTS） | — | — | 2026 | 语音生成专用 |

> MiMo-V2.5-Pro 数据来源：[小米官方 Token Plan FAQ](https://mimo.mi.com/docs/zh-CN/quick-start/faq/token-plan)、官方发布。可靠度：✅ 高（官方文档 + 发布会）。V2.5 系列共用 1T/42B 底座，差异在后训练与模态扩展。MIT 协议开源。