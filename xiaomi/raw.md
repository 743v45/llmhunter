# 小米（小米大模型 MiLM/MiMo）— 原始数据

- 来源：agent 检索 mimo.mi.com / mimo.xiaomi.com / xiaomi.com / zhihu 分析文章（36Kr/技术博客）官方与第三方来源
- 检索日期：2026-06-14
- 说明：主要信息来自 2026 年 3-4 月发布，部分来自第三方（36Kr）。可靠度沿用 agent 结论。

## 计费/套餐（原始）

### MiMo 开发者 API 平台（mimo.mi.com）

#### Token 套餐价格（2026 年 4 月推出）

| 套餐档位 | 月度价格（¥）| 首购 88 折 | Credits 额度 | 约等于 |
|---------|-------------|-----------|-----------|--------|
| Lite    | 39        | 34.32 | **0.6 亿（60M）Credits** | ≈ 120 个中等~复杂任务 |
| Standard | 99        | 87.12 | **2 亿（200M）Credits** | ≈ 400 任务 |
| Pro     | 329       | 289.52 | **7 亿（700M）Credits** | ≈ 1400 任务 |
| Max     | 659       | 579.92 | **16 亿（1600M）Credits** | ≈ 3200 任务 |

#### Credit 与 Token 换算机制

- **MiMo-V2-Omni 256k：1 Token = 1 Credit**
- **MiMo-V2-Pro 256k：1 Token = 2 Credits**
- 取消 5 小时 token 使用限额，支持集中消耗
- Token Plan 支持 MiMo V2 及 V2.5 共 **9 款模型**（含 asr / tts / voiceclone / voicedesign）

来源：[mimo.mi.com/docs/zh-CN/tokenplan/Token%20Plan/subscription](https://mimo.mi.com/docs/zh-CN/tokenplan/Token%20Plan/subscription)（MiMo Token 套餐订阅说明）、[mimo.mi.com/docs/zh-CN/quick-start/faq/token-plan](https://mimo.mi.com/docs/zh-CN/quick-start/faq/token-plan)（Token Plan FAQ）、[新浪报道](https://finance.sina.com.cn/tech/discovery/2026-04-03/doc-inhtfkwx3737704.shtml)。可靠度：高（官方文档 + 主流媒体）。

- 年度套餐（连续包年 88 折）：档位 1 $63.36/年（¥411.84）、档位 2 $168.96/年（¥1,045.44）、档位 3 $528.00/年（¥3,474.24）、档位 4 $1,056.00/年（¥6,959.04）。
- 特殊优惠：**夜间 0:00-8:00（UTC 16-24）0.8x 消耗系数**、首购 88 折（仅一次）、连续包年 88 折、降价幅度最高达 99%（跟进 DeepSeek 定价策略）。

### API 按 Token 定价

- 未在搜索结果中找到官方 API 按 token 定价的详细列表（例如每模型每百万 tokens 的价格）。
- Credit 与 Token 的兑换率已明确：**MiMo-V2-Omni 256k 1 Token = 1 Credit；MiMo-V2-Pro 256k 1 Token = 2 Credits**（见上方"Credit 与 Token 换算机制"）。

### C 端产品集成

- 小爱同学：语音交互 / NLP 能力，小米生态内产品集成（汽车、手机、智能家居）。
- 小爱开放平台（developers.xiaoai.mi.com）：面向开发者的 API 平台。

来源：[developers.xiaoai.mi.com](https://developers.xiaoai.mi.com)、[mimo.mi.com](https://mimo.mi.com/)。可靠度：高。

## 主力模型（原始）

### MiMo V2.5 系列（2026 年 3 月 19 日发布）

| 模型 | 定位 | 参数规模 | 核心特性 |
|-----|------|---------|---------|
| **MiMo-V2.5-Pro** | 旗舰推理模型 | 1T 总参数 / 42B 激活 | MoE 架构，专为 Agent/Coding 设计 |
| **MiMo-V2-Pro** | 文本基座模型 | - | 混合注意力架构 |
| **MiMo-V2-Omni** | 全模态基座模型 | - | 图像/视频/语音全模态 |
| **MiMo-V2-TTS** | 语音合成大模型 | - | 自研 Audio Tokenizer |
| **MiMo-V2-Flash** | 轻量任务模型 | - | 快速响应，优化推理场景 |

### 历史版本

- MiLM-6B：64 亿参数（早期版本）
- MiMo-7B：7B 参数（2025 年起步）

来源：[platform.xiaomimimo.com/docs/zh-CN/updates/model](https://platform.xiaomimimo.com/docs/zh-CN/updates/model)（MiMo V2.5-Pro 发布）、[mimo.mi.com/zh](https://mimo.mi.com/)（MiMo V2 系列）。可靠度：高（官方文档）。缺口：❗ 参数量仅 Pro 有明确（1T/42B），其他版本未明确。

## 多模态支持（原始）

### MiMo-V2-Omni 核心能力

**输入模态**：
- ✅ 图像理解
- ✅ 视频理解（支持超 10 小时长音频理解）
- ✅ 语音/音频理解（环境声分类、多说话人分离）
- ✅ 文本处理
- ✅ 音频-视觉联合推理

**生成模态**：
- ✅ 图像生成
- ✅ 视频生成
- ✅ 语音/音频生成（通过 MiMo-V2-TTS）
- ✅ 文档生成（Word/Excel/PDF/PPT）
- ✅ 跨模态生成

**技术特点**：
- 原生全模态架构（非后期集成）
- 256K 上下文长度
- 综合表现超越 Gemini 3 Pro（音频理解和多模态能力）

来源：[mimo.mi.com/zh](https://mimo.mi.com/)（MiMo V2-Omni 介绍）。可靠度：✅（官方发布，有第三方评测对比）。缺口：未在官方文档中找到详细技术实现细节（依赖第三方评测）。

## 编程工具 / Agent（原始）

### API 兼容性

- ✅ **OpenAI 兼容端点**：`https://api.xiaomimimo.com/v1`
- ✅ **Anthropic 兼容**：支持 Claude Code 格式
- 认证方式：`api-key` HTTP header
- ✅ 支持OpenAI SDK 标准

### 支持的开发工具

- ✅ **Claude Code**（官方文档明确支持）
- ✅ **Cline**
- ✅ **Cursor**（作为 Custom OpenAI Provider）
- ✅ **OpenClaw**
- ✅ **Kilo Code**
- ✅ **Hermes Agent**
- ✅ **CodeBuddy Code**

### 编程专用产品：MiMo Code

- **无上限上下文**支持
- 基于 OpenCode 构建（MIT 协议开源）
- 专门面向长程自动化编程任务
- 围绕"计算、记忆、进化"三个核心主题设计

来源：[mimo.mi.com/docs/integration/opencode](https://mimo.mi.com/docs/integration/opencode)（MiMo OpenCode 配置）。可靠度：高（官方文档）。

### 本地部署

- MIT 协议开源
- 个人开发可用 Ollama 一键部署
- 资源受限设备推荐 llama.cpp（CPU 优化）

来源：第三方技术分析（36Kr）。可靠度：⭐⭐⭐⭐（技术博客，实操性高）。缺口：❗ 未在官方文档中明确开源模型列表（但 agent 提及 MIT 协议开源）。

## 长上下文（原始）

### 上下文长度

- **最大支持**：**1,000,000 Token（1M Token）**
- 原生 32K 序列长度训练
- 无需额外处理技巧
- 取消长上下文阶梯定价（256K 与 1M 统一价格）

> 支持数千次工具调用而不失连贯性，适用于全代码库分析。

来源：[mimo.mi.com/docs/zh-CN/subscription](https://mimo.mi.com/docs/zh-CN/subscription)（超长上下文技术解析）、第三方分析。可靠度：✅（官方文档 + 技术分析）。

## 工具 / MCP（原始）

### 已支持的工具能力

- ✅ **联网搜索**：MiMo-V2-Flash（2026 年 3 月 3 日更新）支持实时网络信息获取
- ✅ **代码执行**：支持反复工具调用，适合复杂 Agent 编程任务
- ✅ **Function Calling**：支持数千次工具调用（实测案例：4.3 小时完成 672 次工具调用）

### MCP 支持

- ❓ **无明确 MCP 支持信息**：搜索结果未提及小米是否正式支持 MCP 协议
- ⚠️ 需要官方文档确认

### 小米生态集成

- ✅ 小爱同学 API（语音交互 / NLP）
- ✅ 软件生态集成（汽车、手机、智能家居）
- ✅ Miclaw AI Agent（系统级 AI Agent，2026 年 3 月 6 日内测）

来源：[mimo.mi.com/docs](https://mimo.mi.com/docs)（联网搜索文档）、[zhuanlan.zhihu.com/p/2035345784682624227](https://zhuanlan.zhihu.com/p/2035345784682624227)（超长上下文技术解析）。可靠度：✅（官方文档 + 技术分析）。缺口：❗ MCP 协议支持未明确。

## 未找到（明确缺口）

- ❓ API 按 token 定价的详细价格表（Doubao-Seed-2.0 那种明确定价每百万 tokens 输入/输出，小米未找到）
- ✅ Credit 与 Token 的兑换率（已确认：Omni 1:1、Pro 1:2）
- ❓ MCP 协议支持（未明确）
- ❓ 实际性能基准数据（vs Claude/DeepSeek，需实测）
- ❓ 区域限制（需确认中国大陆外访问政策）
- ❓ 企业 SLA

来源：综合官方文档与第三方分析。可靠度：✅（定价/官方文档）、⭐⭐⭐⭐（技术分析）、❓（实测/SLA 等）。