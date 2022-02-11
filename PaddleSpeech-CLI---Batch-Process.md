# PaddleSpeech CLI - Batch Process

## 需求
- 用户反馈 CLI 调用慢。如 [#1423](https://github.com/PaddlePaddle/PaddleSpeech/discussions/1423)
- 用户询问如果做批处理。如 [#1438](https://github.com/PaddlePaddle/PaddleSpeech/issues/1438)、[#1252](https://github.com/PaddlePaddle/PaddleSpeech/discussions/1252)

## 收益
- 从客户需求出发，支持批处理操作。  
- 相对原始单条处理设计去除重复加载模型时间，所以速度更快，改善用户体验。  
- 符合产品意识和客户意识。    