# 医疗问答微调数据集项目

本项目用于存放经过清洗、转换后的医疗对话数据，适配阿里云百炼平台的 SFT 微调格式。

## 数据来源
- 原始数据来自 GitHub：Toyhom/Chinese-medical-dialogue-data

## 数据格式
采用 JSONL 格式，结构如下：
{"messages": [{"role": "user", "content": "..."}, {"role": "assistant", "content": "..."}]}

## 使用说明
1. 下载 `medical_train.jsonl`。
2. 上传至阿里云百炼控制台-数据管理。
3. 选择 Qwen2.5 模型进行微调。
