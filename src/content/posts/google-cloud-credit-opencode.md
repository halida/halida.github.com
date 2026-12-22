---
title: "用Google Cloud迎新赠金接入opencode"
slug: "google-cloud-credit-opencode"
pubDatetime: "2026-12-22T12:00:00+08:00"
description: "目标：把Google Cloud迎新赠金花在opencode里调Gemini"
tags: ["ji-zhu"]
---

注：本文由AI生成，人工整理。

Google Cloud送300美金啦，快来抢，可以用在Google的大模型上面。

目标：通过Vertex AI把迎新赠金（90天有效）接入本地opencode，调Gemini写代码。

核心：迎新赠金不能抵扣Google AI Studio的Gemini API Key，必须走Vertex AI，并且用本机OAuth凭据（ADC），不能用API Key。

## 准备工作

- 结算：控制台确认项目关联的结算账号有迎新赠金，账号升级为付费账号后赠金依然有效，产生费用时优先抵扣。顺手设个预算提醒
- API：在Vertex AI里启用aiplatform.googleapis.com，记下项目ID
- 授权：本机装了gcloud后执行

```bash
gcloud auth application-default login
gcloud auth application-default set-quota-project YOUR_PROJECT_ID
```

终端提示Credentials saved to file就成功了，可以用`gcloud auth list`和`gcloud config list`复核。

## 配置opencode

`~/.config/opencode/opencode.json`里加上google-vertex配置，不要写apiKey字段：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "google-vertex": {
      "settings": {
        "project": "YOUR_PROJECT_ID",
        "location": "us-central1"
      }
    }
  }
}
```

- 版本：opencode V2用`providers`，V1改成`provider`
- 地区：部分新模型在Vertex AI上要设成`global`，`us-central1`找不到模型就换
- 冲突：报`Google Vertex Messages does not support API keys`，检查`env | grep -i -E "vertex|google"`有没有多余的API Key，之前用`/connect`绑过Vertex API Key的先移除

重启opencode，`/models`里选`google-vertex`下的Gemini模型。

模型按用途分工：

- Hydrogen：主力，最快最便宜，日常写代码，改小bug，跑常规agent任务
- Neon：均衡，复杂多文件重构，全栈开发，架构调整
- Carbon：旗舰深度思考，最稳最贵，疑难架构，安全审计，Neon搞不定的顽固bug
- Argon：已弃用，重定向到Carbon，直接忽略

输出单价包含thinking tokens，平时用Hydrogen，复杂任务再切Neon或者Carbon，赠金更耐用。

## 验证和避坑

- 验证：发几条测试指令，等几小时到一天，到Billing的Reports里看费用在Vertex AI服务下，并且被Credits自动抵扣，实付为0
- Claude：Vertex AI也有Claude，但受地区政策约束，还要在Model Garden额外申请，不考虑，直接用Gemini
- 到期：赠金90天有效，付费账号用完或者到期不会自动停机，继续调就扣绑定的支付方式，预算提醒要提前设好
- 到期后：用Google AI Pro每月送的开发者赠金，在opencode里`/connect`选Google的Gemini API Key切过去
