# 通义千问 Qwen（阿里巴巴）— 对比与换算

- 数据来源：agent 搜索 bailian.console.aliyun.com / qwen.ai 官方文档 + tvly 补全（2026-06-19）
- 检索日期：2026-06-19
- 说明：文档撰写中，使用 agent 搜索结果（检索回来后补全）+ 官方文档直连补充

## 8. 模型规格

| 模型 | 架构 | 总参数 | 激活参数 | 发布 | 备注 |
|------|------|--------|----------|------|------|
| **Qwen3-Max** | MoE | **>1T** | 未公开 | 2025-09-24 | 通义规模最大旗舰；36T 预训练 tokens；256K 上下文（编程可扩 1M）；global-batch load balancing |
| Qwen3-Max-Thinking | MoE | >1T | 未公开 | 2026 | Max 的推理增强版，对标 GPT-5.2 / Gemini 3 Pro |
| Qwen3-Coder-480B | MoE | 480B | 35B | 2025-11 | 开源编程旗舰（Qwen3-Coder-480B-A35B），256K→1M 上下文 |
| Qwen3-Coder-30B (Flash) | MoE | 30B | 3B | 2025-11 | Coder 轻量版 |
| Qwen3-Next | MoE（高稀疏） | 80B | ~3B | 2025 | 训练成本降 9 成 |
| Qwen3-Omni | 原生全模态 | — | — | 2025-09 | 多模态旗舰 |

> **⚠️ INDEX.md 历史勘误**：旧版横评表将 Qwen3-Max 标为「480B」实为误标——480B/A35B 是 **Qwen3-Coder-480B**（编程模型，2025-11 开源），**Qwen3-Max** 为 >1T MoE 旗舰（2025-09-24 云栖大会发布）。本节已修正。
>
> 数据来源：[IT之家 2025-09-24](https://www.ithome.com)（Max >1T）、[阿里云官方模型列表](https://www.alibabacloud.com)、[Unsloth 模型卡](https://unsloth.ai)（Coder 480B/A35B）。可靠度：✅ 高（官方 + 模型卡）。Max 激活参数官方未公开。