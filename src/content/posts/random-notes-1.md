---
title: '随便的笔记（一）'
published: 2026-12-27T00:17:03+08:00
description: '单片机、热切模型、多 AI 锁机制、Tensor Core、Moonlight 串流，以及几条各家模型的长处和随手的想法。'
tags: ['笔记', '单片机', 'AI', 'Moonlight']
category: '随手记'
draft: false
---

1. **单片机是什么**：单片机是把 CPU、存储器和 I/O 集成在一块芯片上的微型计算机，常用于嵌入式控制。
2. **哪些主流 AI 应用支持热切模型**：ChatGPT、豆包、Cursor 和 OpenRouter 等通过 Auto 模式或模型选择器支持运行时切换模型。
3. **多 AI 锁机制**：锁用悲观锁管任务认领、乐观锁管文件编辑，并加 TTL 和心跳防死锁。
4. **Tensor Core 是什么**：Tensor Core 是 NVIDIA GPU 中专做矩阵乘累加的专用计算单元，用混合精度换取深度学习算力。
5. **“看开源、用 WSL、千问4训练双工 Skydive”啥意思**：意思是只看开源硬核项目、用 WSL 配合 AI 深度开发，还看到有博主用 Qwen4 基座训练全双工（全双工是指通信双方可以同时发送和接收数据、无需轮流切换的通信方式，典型例子是电话通话。）桌面操控模型来对标 Skydive。
6. Anthropic 长程工程/漏洞审计，OpenAI 综合能力上限，Google 高频低成本 Agent，DeepSeek 长程电脑操作端到端快，Qwen 小激活专业任务，Kimi 开源长程 Agent，GLM 开源端到端软件工程，Mistral 研究级物理推理。
7. **开源仓库**：仓库符合开源与交接的标准。
8. **Moonlight 串流方案**：主机端用 Sunshine 捕获并硬件编码游戏画面，客户端用 Moonlight 低延迟解码显示并回传操作，从而把高性能 PC 游戏投到任意设备上玩。
9. **有趣的事**：不会的就给 ai 全权，让它自己蹬；额度太多开几个 ai 让他们聊天；“为什么这个内存这么强给我讲讲”式提问
