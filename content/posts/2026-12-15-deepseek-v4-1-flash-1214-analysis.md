---
title: "DeepSeek V4.1-Flash-1214 发布：速度、Computer Use 与开源权重，社区在争什么"
date: 2026-12-15T09:30:00+08:00
draft: false
tags: ["DeepSeek", "V4.1-Flash-1214", "开源模型", "Agent", "Computer Use", "昇腾"]
---

12 月 14 日晚，DeepSeek 把 V4.1 Flash 更新为 **V4.1-Flash-1214**。网页、App 和 API 同步换新；调用名还是 `deepseek-flash`，价格不变；权重继续开源，Hugging Face 页面显示约 763B 参数、MIT 许可。

这是一次「日期号」更新，不是新版本号。但官方给出的重点很清楚：不是再卷一次智商，而是让模型把活干得**更快**，并且学会**自己操作电脑**。

<!--more-->

## 一、官方发布：三条主线

**1. 端到端更快。** 官方说，在总输出长度相近的前提下，新模型通过**并行工具调用**，减少等待工具返回的次数与时间。第三方转引的官方图里：DeepSWE v1.1 的 Low 档不到 15 分钟冲过 80% 解决率，接近 1017 的 Max 档跑近 50 分钟的水平；Terminal-Bench 4.1 Low 档约 40 分钟，已经甩开 1017 Max 的近 1.5 小时。

**2. Computer Use 接管长程任务。** 获得权限和明确指令后，模型可以在后台读屏、操作电脑。接入框架包括 Codex、Claude Code、OpenCode 和 DeepSeek Harness（0.3.0-rc2），兼容 DSH CUA、Trycua、Codex CUA 后端。官方演示包括：在 Codex 里比价并把商品加进购物车、按简历去招聘网站投递、在 Blender 建模后用 Photoshop 做海报、给 PPT 换主题加动效。

**3. 自我训练能力。** 官方新增两个内部评测：Internal-RSI-Infra-Bench 解决率 28.8% → 41.5% → 48.1%（V4-Pro → 1017 → 1214）；Internal-Ascend-Kernel-Bench 6.7% → 50.0% → 65.3%，昇腾算子效率是 1017 的 3.57 倍。背后是 **NVIDIA GPU 与昇腾 950DT 联合训练**。

另外，V4.1-Flash-1214 权重已在 Hugging Face / ModelScope 开放（约 763B，MIT）。官方公告：API 调用方式和价格都保持不变。

## 二、官方成绩单：coding 涨得猛，数学仍是短板

| Benchmark | 1214 | 1017 | GPT 6.2 Sol | Claude Opus 5.5 |
|---|---:|---:|---:|---:|
| Terminal-Bench 4.1 | 61.1 | 38.9 | 61.5 | 66.4 |
| Terminal-Bench Science 0.1 | 46.5 | 11.3 | 67.1 | 63.3 |
| SWE-sweep | 13.1 | 4.9 | 11.6 | 10.1 |
| OSWorld V2.1 | 83.3 | 74.9 | 75.5 | 87.2 |
| THU-ResearchMath | 65.7 | 42.7 | 86.2 | 81.3 |

SWE-sweep 在官方表里拿了第一（13.1，上一代 4.9）；但 Terminal-Bench 4.1 仍落后 Kimi K3.1 Pro（68.2）和 Opus 5.5（66.4），THU-ResearchMath 落后 GPT 6.2 Sol 20 多分。

**口径要记住：** coding agent 分数是在 Claude Code 框架里测的；THU-ResearchMath 是清华 65 道研究级数学私有题；所有数字都是官方自测，还没有大规模独立复测。

## 三、社区第一波评论：开源加便宜赢麻，benchmark 被追问

截至 12 月 15 日 00:05 CST，HN 主帖（872 分 / 436 评论）和 Reddit（r/LocalLLaMA 1,015 赞；r/singularity 216 分）已经把两派拉满。

> "Amazing! This is Dario's nightmare coming to fruition." — HN，abybaddi009
>
> "A near Opus 5.5 open source model!!!! Assuming this isn't benchmaxxed..." — Reddit，Lo_Ti_Lurker

**被反复点赞的：** 权重当天上线；API 同价；本地社区对「同尺寸同参数量、可替换 Maya 引擎」很兴奋；X 上 UnslothAI 马上表态要做 GGUF。HN 有人说，昨晚用 1017 给旧库写个 TUI 只花了「一个 nickel」。

**被反复质疑的：**

- **benchmark 是否被针对性优化**：HN 高赞评论 NitpickLawyer 指出，某些基准涨了 30 多个百分点，但换上一套较新的基准，上代 Flash 并不在榜首。也有人回怼：模型才发布 1 小时 10 分钟，「结论下太快」。
- **写作体验**：一位 HN 高赞评论说 DeepSeek 能力很强，但总结、commit message 写得「像一大堵读不下去的墙」。
- **本地部署门槛**：763B 参数、未量化 510GB。有用户在 Threadripper 3960X + 256GB 内存 + Radeon R9700 上跑的是高度量化的 1017，解码约 30 tps；「云上便宜」不等于「本地便宜」。
- **成本陷阱**：有 HN 用户提醒，Claude Code 的断点缓存与 DeepSeek 的前缀缓存不匹配，而 DeepSeek 缓存命中价格是未命中的 1/50；用 Pi / DSH 的命中率可能高得多（>99%）。

**X 上最有信息量的一条实测**来自 Kai L.：他在「无聊队列」里跑了修测试、小重构、过期文档，5 分钟拿到三个 diff，但 review 还是花了 34 分钟，还抓到一个隐蔽 bug。他的结论是：「生成越来越便宜，最贵的始终是读 diff 的那个人。」

## 四、商业与投资视角

1. **国产算力的自证**：NVIDIA + 昇腾 950DT 联合训练，内部 Ascend-Kernel-Bench 65.3%、算子效率 3.57×。模型开始替国产卡写算子、搭训练基建，这是「模型—芯片」闭环的又一步。
2. **价格战的下一步**：能力涨、价格不动，最大压力给到闭源旗舰的定价权，以及靠「大小模型组合」讲故事的产品。就在同一天，MiniMax 把 DeepSeek V4.1 Flash 接入 M Plan（复杂任务 M4、基础执行 Flash）；1214 一出，尴尬就写在标题里。
3. **本地推理生态**：763B 的开源权重会先带火 GGUF / 量化的话题；能否从「服务器上可跑」变成「个人可跑」，还要看 UnslothAI 的 GGUF 进展和社区量化。

## 五、结论

这版的卖点不是「智商越级」，而是**同样的价格，把 Agent 任务的端到端时间压了下去，还多了 CUA 这样的新活**。社区对开源、性价比买账；但 benchmark 的独立性、写作体验和部署门槛，都还没被回答。

接下来值得盯：独立复测（不再是官方自测）、CUA 的长程可靠性、价格与缓存的真实账单，以及 GGUF / 量化社区能不能把 763B 跑进更多机器。

---

**数据来源**：[DeepSeek 官方公众号](https://mp.weixin.qq.com/s/kp59x8zx02tD3MjdFRezfw)、[API Changelog](https://api-docs.deepseek.com/updates/)、[Hugging Face 模型页](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)；[Hacker News 主帖](https://news.ycombinator.com/item?id=50889013)（872 分 / 436 评论）、[Reddit r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/comments/1ykl0uz/deepseekv41flash1214_have_been_released/) 与 [r/singularity](https://www.reddit.com/r/singularity/comments/1ykl6mq/deepseekv41flash1214_update/)、[X @deepseek_ai 5 连推](https://x.com/deepseek_ai/status/2132452693746864478)。完整评论原文、中文意译与链接见单页 HTML：<https://dahuir81.github.io/deepseek-v4-1-flash-1214.html>
