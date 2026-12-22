---
title: "用Google Cloud迎新赠金接入opencode"
slug: "google-cloud-credit-opencode"
pubDatetime: "2026-12-22T12:00:00+08:00"
description: "踩坑：Google Cloud迎新赠金不能用在Google的大模型上面，Vertex AI方案跑不通"
tags: ["ji-zhu"]
---

注：本文由AI生成，人工整理。

更新（2026-12-23）：送的300美元赠金不能用在Google的大模型上面，原来写的有误，坑了。查了Google Cloud官方文档，从2026年11月16日起新注册或升级的账号，$300赠金已经被排除在Gemini之外，不是配置问题，下面方案只能当记录，跑不通。

- 条款：2026年11月16日或之后注册免费试用，或者升级付费账号，$300赠金不能支付Gemini platform（原Vertex AI）服务
- AI Studio：Gemini API费用从2026年3月起就被排除，改走Vertex AI也没用
- 范围：第三方托管模型（比如Vertex AI上的Claude）同样不能用，赠金只能用在Compute Engine、Cloud Storage、BigQuery这类普通云服务
- 分界：2026年11月16日前已经升级付费账号的按旧规则，新账号全部受影响
- 替代：Gemini API的Free tier，或者Prepay billing plan，或者用Google AI Pro每月送的开发者赠金走Gemini API

Google Cloud送300美金啦，快来抢，原以为可以用在Google的大模型上面，实际不行，坑了。

目标：通过Vertex AI把迎新赠金（90天有效）接入本地opencode，调Gemini写代码，已作废。

核心：迎新赠金不能抵扣Google AI Studio的Gemini API Key，必须走Vertex AI，并且用本机OAuth凭据（ADC），不能用API Key。但2026年11月16日之后注册或升级的账号，赠金同样不能抵扣Vertex AI，此路不通。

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

- 验证：发几条测试指令，等几小时到一天，到Billing的Reports里看费用在Vertex AI服务下，实际并没有被Credits抵扣，赠金用不上，方案作废
- Claude：Vertex AI也有Claude，但第三方托管模型同样不能用赠金，还要在Model Garden额外申请，不考虑
- 到期：赠金90天有效，付费账号用完或者到期不会自动停机，继续调就扣绑定的支付方式，预算提醒要提前设好
- 替代：用Google AI Pro每月送的开发者赠金，在opencode里`/connect`选Google的Gemini API Key切过去，或者改用Gemini API的Prepay billing plan
