# Campus Care

[English](#english) · [中文](#中文) · [Presentation (PDF)](presentation.pdf)

## English

Campus Care is a campus-support chatbot prototype built by a COMP 4431 project team. Physical mode organizes common health questions, sources, and visit-preparation notes. Mental mode supports reflective conversations about everyday stress. The interface supports English, Simplified Chinese, and Traditional Chinese, with text, audio, and image interaction.

This directory contains the presentation version of the code, an anonymized slide deck, and selected retrieval excerpts with source and licence information. From this directory, run the command below with Python 3.10 or later and open the local address. The interface loads without an API key. Cloud models, speech, and web lookups require local configuration. Use fictional examples when trying cloud-powered features.

    python3 -m app.studio --port 8767

<http://127.0.0.1:8767>

[Source catalogue and licence information](knowledge/sources.json)

## 中文

Campus Care 是 COMP 4431 小组开发的校园支持聊天原型。Physical 模式组织常见健康问题、来源和就诊准备笔记，Mental 模式支持围绕日常压力的反思式对话。界面支持英文、简体中文和繁体中文，并提供文字、语音和图片交互。

本目录收录演示版本代码、去除姓名的展示文稿，以及附来源和许可说明的检索语料摘录。使用 Python 3.10 或更新版本，在本目录执行[英文版](#english)开头的启动命令，然后打开浏览器中的本地地址。无 API 密钥时也可打开界面。云模型、语音以及联网查询需要自行配置，试用请用虚构场景。
