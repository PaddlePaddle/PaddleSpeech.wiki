1. 为什么需要saved model 统一配置文件
   方便打包发版
   依赖vocab, phone_id_map, tone_id_map等
   下游模块使用 CLI/Server/SpeechX
2. ASR 保存模型用的 config 的字段和描述，如何实现
3. TTS 保存模型用的 config 的字段和描述，如何实现
4. 结果如何