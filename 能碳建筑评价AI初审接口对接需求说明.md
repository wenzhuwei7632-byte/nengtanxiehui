# 能碳建筑评价 AI 初审接口对接需求说明

## 1. 文档目的

本文档用于明确协会测评平台与我方 AI 初审服务的接口对接方式、数据传输内容、审核结果回传结构及平台需确认事项。平台在填报单位点击“提交”后，将项目基础信息、附件清单和文件下载地址传给我方；我方下载并解析申报书等附件，完成项目基本信息一致性、申报书识别和附件名称匹配核查后返回审核结论和问题清单。

## 2. 审核范围

AI 初审至少覆盖以下内容：

1. 核查平台填报的项目基本信息与上传申报书附件中的基本信息表是否一致。
2. 核查申报书是否上传、是否可解析、内容是否与项目对应。
3. 核查平台要求上传的附件名称与实际上传附件名称是否匹配。

本期不核查图纸及图纸相关材料，不核查建设审批材料完整性。

后续可扩展功能暂不纳入一期对接范围，可在一期 AI 初审稳定运行后再行评估。

## 3. 对接角色

| 角色 | 职责 |
|---|---|
| 测评平台 | 触发 AI 初审；提供项目基础信息、附件清单、附件下载地址；接收审核结果；更新项目状态 |
| 我方 AI 初审服务 | 接收审核任务；下载并解析申报书等附件；执行项目基本信息一致性、申报书识别和附件名称匹配核查；返回审核结果 |

## 4. 推荐流程

推荐使用异步流程，避免文件下载、OCR 或大模型处理导致平台提交接口超时。

1. 填报单位在平台点击“提交”。
2. 平台调用我方 `POST /api/v1/ai-review/tasks` 创建 AI 初审任务。
3. 我方接口立即返回 `task_id` 和 `status=queued`。
4. 平台将项目状态更新为“AI预审中”。
5. 我方后台下载附件并审核。
6. 审核完成后，我方调用平台提供的“审核结果回传接口”，或由平台调用我方“状态查询接口”获取结果。
7. 平台根据结果更新为“预审通过”“预审退回”或“需人工复核”。

## 5. 通用约定

### 5.1 协议

| 项目 | 说明 |
|---|---|
| 协议 | HTTPS |
| 数据格式 | JSON |
| 字符编码 | UTF-8 |
| 请求头 | `Content-Type: application/json` |
| 鉴权 | 推荐使用 `Authorization: Bearer <token>` |
| 时间格式 | ISO 8601，例如 `2026-06-05T15:30:00+08:00` |
| 文件下载 | 平台提供临时 `file_url`，我方通过 HTTP GET 下载 |

### 5.2 幂等要求

平台每次提交 AI 初审任务时应提供唯一 `request_id`。我方按 `request_id` 做幂等处理：

- 同一个 `request_id` 重复提交，返回同一个 `task_id`。
- 若同一项目重新提交，应生成新的 `request_id`，同时递增或更新 `submit_version`。

### 5.3 文件要求

| 文件类型 | 支持情况 |
|---|---|
| Word | `.docx` |
| PDF | 文字版 PDF 优先支持 |
| 图片扫描 PDF | 需 OCR，建议平台标注 `need_ocr=true` 或允许我方自动识别 |
| 压缩包 | 本期仅核查压缩包附件名称是否匹配；不解压核查图纸或审批材料内容 |

文件下载地址建议有效期不少于 2 小时。若附件较大，建议平台提供文件大小、文件哈希和文件类型，便于校验。

## 6. AI 初审任务创建接口

### 6.1 接口说明

平台提交项目数据和附件清单，触发我方 AI 初审。

### 6.2 请求

`POST /api/v1/ai-review/tasks`

### 6.3 请求头

```http
Authorization: Bearer <token>
Content-Type: application/json
```

### 6.4 请求体

```json
{
  "request_id": "REQ-20260605-000001",
  "project_id": "P202606050001",
  "submit_version": 1,
  "review_stage": "design",
  "callback_url": "https://platform.example.com/api/ai-review/callback",
  "project_info": {
    "project_name": "中核雄安科技园项目-产业地块项目-2#会展中心",
    "city": "河北省保定市雄安新区",
    "building_type": "办公建筑",
    "declaration_type": "近零能耗建筑",
    "building_area": 10201.20,
    "heating_cooling_area": 7778.51,
    "floors": "地上3层",
    "start_date": "2025-04"
  },
  "attachments": [
    {
      "attachment_id": "A001",
      "required_item_code": "application_form",
      "required_item_name": "项目申报书",
      "file_name": "近零能耗建筑申报书（设计阶段）-项目.docx",
      "file_type": "docx",
      "file_size": 8955556,
      "file_hash": "sha256:xxxxxxxx",
      "file_url": "https://platform.example.com/files/temp/A001",
      "uploaded_at": "2026-06-05T15:30:00+08:00"
    }
  ],
  "required_attachment_items": [
    {
      "code": "application_form",
      "name": "项目申报书",
      "required": true
    },
    {
      "code": "energy_calculation_report",
      "name": "能效计算报告",
      "required": false
    }
  ]
}
```

### 6.5 字段说明

| 字段 | 类型 | 必填 | 说明 |
|---|---:|---:|---|
| `request_id` | string | 是 | 平台本次请求唯一编号，用于幂等 |
| `project_id` | string | 是 | 平台项目 ID |
| `submit_version` | integer | 是 | 项目提交版本 |
| `review_stage` | string | 是 | `design` 设计阶段；`completion` 竣工阶段 |
| `callback_url` | string | 否 | 平台接收 AI 审核结果的回调地址 |
| `project_info` | object | 是 | 平台界面填报的项目基本信息 |
| `attachments` | array | 是 | 平台实际上传附件清单 |
| `required_attachment_items` | array | 是 | 平台要求上传的附件项清单 |
| `extra_fields` | object | 否 | 预留扩展字段，本期不作为必核字段 |

> 请平台方提供项目填报表单的实际字段编码、字段名称、字段类型、是否必填、枚举值及示例值。我方将根据平台真实字段完成 AI 初审字段映射，本文档中的字段仅为建议示例。

### 6.6 主要枚举

`review_stage`：

| 值 | 说明 |
|---|---|
| `design` | 设计阶段 |
| `completion` | 竣工阶段 |

`required_item_code` 建议值：

| 值 | 说明 |
|---|---|
| `application_form` | 项目申报书 |
| `energy_calculation_report` | 能效计算报告 |
| `other` | 其他平台要求上传的非图纸类附件 |

### 6.7 响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "task_id": "AITASK-20260605-000001",
    "project_id": "P202606050001",
    "request_id": "REQ-20260605-000001",
    "status": "queued",
    "submitted_at": "2026-06-05T15:32:00+08:00",
    "estimated_seconds": 300
  }
}
```

## 7. AI 初审状态查询接口

### 7.1 接口说明

平台主动查询 AI 初审任务状态和结果。即使使用回调，也建议保留该接口用于补偿查询。

### 7.2 请求

`GET /api/v1/ai-review/tasks/{task_id}`

### 7.3 响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "task_id": "AITASK-20260605-000001",
    "project_id": "P202606050001",
    "request_id": "REQ-20260605-000001",
    "status": "completed",
    "progress": 100,
    "started_at": "2026-06-05T15:33:00+08:00",
    "finished_at": "2026-06-05T15:36:20+08:00",
    "result": {
      "conclusion": "return",
      "score": 72,
      "summary": "发现1项项目基本信息不一致。",
      "issues": []
    }
  }
}
```

`result.issues` 结构见第 9 节。

### 7.4 状态枚举

| 状态 | 说明 |
|---|---|
| `queued` | 已接收，等待处理 |
| `processing` | AI 预审中 |
| `completed` | 审核完成 |
| `failed` | 审核失败 |
| `cancelled` | 已取消 |

## 8. AI 初审结果回调接口

### 8.1 接口说明

该接口由平台提供，我方 AI 初审完成后调用。若平台暂不提供回调接口，可改为平台轮询第 7 节查询接口。

### 8.2 请求

`POST {callback_url}`

### 8.3 请求体

```json
{
  "task_id": "AITASK-20260605-000001",
  "request_id": "REQ-20260605-000001",
  "project_id": "P202606050001",
  "submit_version": 1,
  "status": "completed",
  "review_stage": "design",
  "started_at": "2026-06-05T15:33:00+08:00",
  "finished_at": "2026-06-05T15:36:20+08:00",
  "result": {
    "conclusion": "return",
    "recommended_project_status": "pre_review_returned",
    "score": 72,
    "summary": "平台填报信息与申报书存在不一致，附件名称与平台要求项匹配。",
    "checks": {
      "basic_info_consistency": "failed",
      "application_form_check": "passed",
      "attachment_name_match": "passed"
    },
    "issues": [
      {
        "issue_id": "ISSUE-001",
        "category": "basic_info_consistency",
        "severity": "major",
        "field_code": "building_area",
        "field_name": "建筑面积",
        "platform_value": "10201.20",
        "document_value": "10210.20",
        "expected_value": null,
        "actual_value": null,
        "source_attachment_id": "A001",
        "source_file_name": "近零能耗建筑申报书（设计阶段）-项目.docx",
        "evidence": "申报书基本信息表中建筑面积为 10210.20 m2",
        "suggestion": "请核对平台建筑面积或重新上传正确申报书。"
      }
    ],
    "extracted_document_info": {
      "project_name": "中核雄安科技园项目-产业地块项目-2#会展中心",
      "city": "河北省保定市雄安新区",
      "building_type": "办公建筑",
      "building_area": "10210.20",
      "heating_cooling_area": "7778.51",
      "building_comprehensive_energy_saving_rate": "62.62",
      "building_body_energy_saving_rate": "42.70",
      "renewable_energy_utilization_rate": "51.28"
    },
    "attachment_review": [
      {
        "required_item_code": "application_form",
        "required_item_name": "项目申报书",
        "status": "matched",
        "matched_attachment_ids": ["A001"],
        "confidence": 0.98,
        "remark": "文件名称和内容均匹配申报书。"
      },
      {
        "required_item_code": "energy_calculation_report",
        "required_item_name": "能效计算报告",
        "status": "missing",
        "matched_attachment_ids": [],
        "confidence": 0.86,
        "remark": "平台要求项为非必填，本次未上传不影响结论。"
      }
    ]
  }
}
```

### 8.4 平台响应

```json
{
  "code": 0,
  "message": "received"
}
```

## 9. 审核结果结构

### 9.1 结论枚举

`result.conclusion`：

| 值 | 说明 | 建议平台状态 |
|---|---|---|
| `pass` | AI 预审通过，未发现明显问题 | `pre_review_passed` |
| `return` | AI 预审退回，存在明确缺失或不一致 | `pre_review_returned` |
| `manual_review` | 需人工复核，AI 无法可靠判断 | `manual_review_required` |

### 9.2 问题分类

`issue.category`：

| 值 | 说明 |
|---|---|
| `basic_info_consistency` | 平台填报信息与申报书基本信息不一致 |
| `application_form_check` | 申报书缺失、无法解析或内容与项目不对应 |
| `attachment_name_match` | 上传附件名称与平台要求附件名称不匹配 |
| `file_download` | 文件无法下载或下载校验失败 |
| `file_parse` | 文件无法解析、加密、损坏或扫描件无法识别 |
| `ai_uncertain` | AI 置信度不足，建议人工复核 |

### 9.3 严重程度

`issue.severity`：

| 值 | 说明 |
|---|---|
| `critical` | 申报书缺失、申报书与项目明显不对应或核心字段明显不一致，建议退回 |
| `major` | 重要字段不一致或附件内容疑似不匹配 |
| `minor` | 轻微差异，例如格式、简称、单位写法差异 |
| `warning` | AI 无法完全确认，需要人工关注 |

### 9.4 单项检查状态

`result.checks.*`：

| 值 | 说明 |
|---|---|
| `passed` | 通过 |
| `failed` | 不通过 |
| `partial` | 部分通过 |
| `manual_review` | 需人工复核 |
| `not_applicable` | 不适用 |

## 10. 项目状态更新机制

项目状态原则上建议由平台系统自行更新。我方 AI 初审服务仅在审核结果中返回 `recommended_project_status` 作为建议状态，平台根据自身业务规则更新项目状态。

如平台确需由我方直接调用接口更新项目状态，可额外提供以下接口。

### 10.1 请求

`POST /api/projects/{project_id}/ai-review-status`

### 10.2 请求体

```json
{
  "task_id": "AITASK-20260605-000001",
  "request_id": "REQ-20260605-000001",
  "status": "pre_review_returned",
  "reason": "AI 初审发现平台填报信息与申报书不一致。",
  "updated_at": "2026-06-05T15:36:30+08:00"
}
```

### 10.3 状态枚举

| 状态 | 说明 |
|---|---|
| `ai_pre_reviewing` | AI预审中 |
| `pre_review_passed` | 预审通过 |
| `pre_review_returned` | 预审退回 |
| `manual_review_required` | 需人工复核 |
| `ai_review_failed` | AI审核失败 |

## 11. 文件下载接口要求

平台提供的 `file_url` 应支持我方下载附件。

### 11.1 请求

`GET {file_url}`

### 11.2 要求

1. 下载地址应带临时授权，或允许请求头携带平台分配的访问 token。
2. 下载地址有效期建议不少于 2 小时。
3. 响应头建议包含：
   - `Content-Type`
   - `Content-Length`
   - `Content-Disposition`
   - `X-File-Hash`
4. 文件名应与附件清单中的 `file_name` 保持一致。
5. 若文件为压缩包，应允许我方下载完整原始文件。

## 12. 审核字段建议

### 12.1 平台基本信息与申报书一致性

建议至少核查以下字段：

| 字段编码 | 字段名称 |
|---|---|
| `project_name` | 项目名称 |
| `city` | 所在城市 |
| `building_type` | 建筑类型 |
| `declaration_type` | 申报建筑类型 |
| `building_area` | 建筑面积 |
| `heating_cooling_area` | 供暖/空调面积 |
| `floors` | 建筑层数 |
| `start_date` | 开工日期 |

### 12.2 申报书核查

| 字段编码 | 字段名称 |
|---|---|
| `application_form_uploaded` | 是否上传申报书 |
| `application_form_parseable` | 申报书是否可解析 |
| `application_form_project_match` | 申报书内容是否与当前项目对应 |
| `application_form_stage_match` | 申报书阶段是否与 `review_stage` 一致 |

### 12.3 附件名称匹配

本期只核查平台要求上传的附件名称与实际上传附件名称是否匹配，不核查图纸、建设审批材料或压缩包内部文件内容。

| 字段编码 | 字段名称 |
|---|---|
| `required_item_code` | 平台要求附件项编码 |
| `required_item_name` | 平台要求附件项名称 |
| `file_name` | 实际上传文件名 |
| `file_type` | 实际上传文件类型 |
| `matched_attachment_ids` | 匹配到的附件 ID 列表 |

## 13. 比对规则建议

1. 文本类字段先做标准化再比对，例如去除前后空格、全角半角差异、括号差异。
2. 项目名称允许简称、楼栋号、阶段描述存在轻微差异，但关键主体和单体名称必须一致。
3. 数值类字段允许平台配置容差，默认建议：
   - 面积类：绝对误差小于等于 `0.01` 可视为一致。
4. 单位不一致但数值等价时，应标为 `minor` 或通过，依据平台规则配置。
5. 附件名称不完全一致时，可结合文件名关键词和申报书内容判断，不应仅因名称存在前后缀或项目名差异直接判失败。
6. 本期不解压核查图纸或建设审批材料；压缩包仅作为一个附件进行名称匹配。
7. 文件无法下载、损坏、加密或无法解析时，应返回 `manual_review` 或 `return`，由平台规则决定。

## 15. 错误码

| code | HTTP 状态 | 说明 |
|---:|---:|---|
| 0 | 200 | 成功 |
| 40001 | 400 | 请求参数错误 |
| 40002 | 400 | 缺少必填字段 |
| 40101 | 401 | 未鉴权或 token 缺失 |
| 40301 | 403 | 无接口访问权限 |
| 40401 | 404 | 任务不存在 |
| 40901 | 409 | 重复请求或版本冲突 |
| 41301 | 413 | 附件过大 |
| 41501 | 415 | 文件类型不支持 |
| 42901 | 429 | 请求频率超限 |
| 50001 | 500 | 服务内部错误 |
| 50201 | 502 | 模型服务或上游服务异常 |
| 50401 | 504 | 审核超时 |

错误响应示例：

```json
{
  "code": 40002,
  "message": "missing required field: project_id",
  "data": null
}
```

## 16. 平台需确认事项

对接前建议平台确认以下问题：

1. 项目提交后是否允许先进入“AI预审中”状态。
2. 平台是否支持异步回调；若不支持，是否接受轮询查询。
3. 平台是否能提供每个附件的临时下载地址 `file_url`。
4. 附件下载地址的有效期、鉴权方式、最大文件大小限制。
5. 平台界面项目基本信息字段的准确字段编码、字段名称、字段类型、是否必填、枚举值及示例值。
6. 项目名称、建筑面积等字段允许的差异规则和数值误差范围。
7. 附件名称匹配规则是否允许简称、前后缀、阶段字样差异。
8. AI 审核失败时，平台状态应置为“需人工复核”还是“AI审核失败”。
9. 后续是否需要扩展智能问数接口，以及是否允许基于历史审核结果缓存回答。

## 17. 最小对接方案

若一期需要快速落地，建议先实现以下接口：

1. 平台调用我方：`POST /api/v1/ai-review/tasks`
2. 平台提供我方下载：`GET {file_url}`
3. 我方回调平台：`POST {callback_url}`
4. 平台补偿查询：`GET /api/v1/ai-review/tasks/{task_id}`

一期审核范围建议先固定为：

1. 项目基本信息一致性。
2. 申报书是否上传、可解析且内容与项目匹配。
3. 附件名称与平台要求上传项是否匹配。

## 附录 A. 后续扩展：智能问数接口（暂不纳入一期）

### A.1 接口说明

智能问数属于后续可扩展能力，暂不纳入一期接口对接范围。平台可在一期 AI 初审稳定运行后，再评估是否接入该功能。

平台传入项目 ID 和问题，我方基于已解析的项目资料返回答案。若项目尚未完成 AI 初审，可返回不可用或触发后台解析。

### A.2 请求

`POST /api/v1/ai-review/ask`

### A.3 请求体

```json
{
  "request_id": "ASK-20260605-000001",
  "project_id": "P202606050001",
  "question": "该项目建筑综合节能率是多少？",
  "top_k": 5
}
```

### A.4 响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "answer": "申报书中公共建筑能效指标显示，建筑综合节能率为 62.62%。",
    "confidence": 0.96,
    "sources": [
      {
        "attachment_id": "A001",
        "file_name": "近零能耗建筑申报书（设计阶段）-项目.docx",
        "section": "关键技术指标-能效指标（公共建筑）",
        "excerpt": "建筑综合节能率（%） 设计值 62.62"
      }
    ]
  }
}
```
