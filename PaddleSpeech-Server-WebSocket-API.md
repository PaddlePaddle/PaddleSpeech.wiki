# PaddleSpeech Server WebSocket API

WebSocket Sever for Streaming ASR and/or TTS

## 1. 流式语音识别接口

### 1.1 开始信号
* client 信息
通过开始信号传入流式识别音频信息，以及解码参数
|字段 |必选|类型 |说明 |
|-----|----|----|---|
|name | 是 | string | 传入的音频名称|
|signal | 是 | string | 流式识别中命令类型 |
|nbest | 是 | int | 识别nbest参数，默认是1|

* 请求示例
```
{
"name": "test.wav",
"signal": "start",
"nbest": 1
},
```

* server 信息

### 1.1 开始信号
