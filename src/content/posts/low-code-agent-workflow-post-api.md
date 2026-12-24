---
title: '简单看了一下基于低代码平台开发智能体与工作流以及通过POST请求调用'
published: 2026-12-24T19:12:02+08:00
description: '跳过低代码那一章，看了第 4 章的 API 调用：Dify 工作流与 API 密钥的绑定关系、POST 请求结构和 streaming 与 blocking 两种返回方式。'
tags: ['Dify', 'Coze', '工作流', 'API 调用']
category: 'AI'
draft: false
---

用 Coze 或 Dify 照着教程做案例，确实很容易有一种“学了一堆平台按钮的位置，但没学到真正能带走的能力”的空虚感。

像 ai-agents-from-zero 这类“从零速成”指南，在 Coze/Dify 这一章主要是照顾零基础用户或想快速交差做原型的人。它的卖点是“几天内搭出个能演示的东西”，而不是帮你理解底层工程实现。

第 3 章节我就跳过了，我看看第 4 章的 API 调用。

有趣的是，Dify 的工作流可以和 API 密钥进行绑定，工作流和密钥是一对一的关系，而密钥和工作流可以多对一。这个工作流也可以本地部署，通过 `POST` 请求来启动工作流。

应该用的是和访问大语言模型 API 类似的常见结构：URL、请求 `Authorization: Bearer` 身份认证部分放 `api_key`、`Content-Type` 设置请求体的格式、请求体中的 `response_mode` 有 `streaming`（流式）和 `blocking`（阻断式），分别代表基于 `SSE` 的边执行边返回和一次性返回工作流执行完的结果。后面的案例就跳过了。
