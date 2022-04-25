# PaddleSpeech Server WebSocket API

WebSocket Sever for Streaming ASR and/or TTS

## 1. 服务使用说明
下述定义了几种语音任务的服务接口，包括语音识别服务，语音合成服务等。
### 1.1 请求方式
如无特殊声明，统一使用`HTTP POST方法`和 `application/json`格式；除附带请求字段说明，所有的请求字段均必有。

### 1.2 返回格式

正常情况下都会返回`HTTP 200`状态码，结果同样是`application/json`格式。

|字段 | 必选 | 类型 | 说明 |  
|---|---|---|---|  
|success | 是 | bool | 表示请求成功与否 |  
|code | 是 | int | 错误码。success=true 的时候，code 必然为 0。success=false 的时候，code 为具体的错误码。 |  
|message | 是 | json | 用来描述错误信息 |  
|requestId | 是 | string | 一次请求的唯一标识，作trace用 |  
|result | 是 | json | 具体的返回内容，在每个接口会详细阐述 |

```json
{
    "success": true,
    "code": 0,
    "message": {"description": "everything is ok"},
    "requestId": "0543d7a8-87f2-451f-91b1-2b8d240170d6",
    "result": XXX // 具体返回内容，在每个接口会详细阐述。
}
```

## 1. 流式语音识别接口


