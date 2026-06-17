# 能碳建筑评价 AI 预审服务

这是一个可直接联调的轻量级 AI 预审接口服务。平台提交项目后调用 `POST /api/v1/ai-review/tasks`，服务立即创建任务并在后台启动审核，审核结果可通过查询接口获取，也可按 `callback_url` 回调平台。

## 已实现的核心规则

1. 申报书中的信息必须与平台填报信息完全一致。
2. 平台要求的所有附件项必须都上传。
3. 建设审批材料压缩包必须包含以下文件类型名称：
   - 规划许可证
   - 立项批复文件
   - 土地使用证
   - 图纸审查合格证

本系统只核查材料是否存在、文件是否可读取、文件名/文本是否能匹配要求，不判断审批材料真实性、有效性或合规性。

## 启动

如果本机没有 Python，请使用 Codex 工作区随附的 Python 运行：

```powershell
& "C:\Users\WeiWZ\.cache\codex-runtimes\codex-primary-runtime\dependencies\python\python.exe" -m ai_review_service.server --host 127.0.0.1 --port 8000
```

## 接口

### 创建审核任务

`POST /api/v1/ai-review/tasks`

请求体与《能碳建筑评价AI初审接口对接需求说明.md》一致。服务返回 `task_id` 后会立刻在后台审核。

### 查询任务

`GET /api/v1/ai-review/tasks/{task_id}`

### 健康检查

`GET /health`

## 示例

生成一套本地可测的申报书、附件和请求 JSON：

```powershell
& "C:\Users\WeiWZ\.cache\codex-runtimes\codex-primary-runtime\dependencies\python\python.exe" .\scripts\create_demo_payload.py
```

```powershell
$body = Get-Content -Raw -Encoding UTF8 .\demo_files\task-request.json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/api/v1/ai-review/tasks -ContentType 'application/json; charset=utf-8' -Body $body
```

## 测试

```powershell
& "C:\Users\WeiWZ\.cache\codex-runtimes\codex-primary-runtime\dependencies\python\python.exe" -m unittest discover -s tests -v
```
