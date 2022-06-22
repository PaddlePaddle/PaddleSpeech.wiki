# PaddleSpeech CLI Model List

## ASR 
| Task | Model| Dataset | Lang |
| ---  | --- | --- | --- |
| ASR  | DeepSpeech 2| Aishel | zh |
| ASR  | DeepSpeech 2| Librispeech | en |


## TTS 
| Task | Model| Dataset | Lang | Speaker |
| ---  | :---: | :---: | :---: | :---: | 
| AM  | FastSpeech2| CSMSC | zh | single, female |
| AM  | FastSpeech2| AISHELL3 | zh | multi-speaker |
| AM  | FastSpeech2| LJSpeech | en | single, female |
| AM  | FastSpeech2| VCTK | en | multi-speaker |
| AM  | SpeedySpeech| CSMSC | zh | single, female |
| AM  | Tacotron2| CSMSC | zh | single, female |
| AM  | Tacotron2| LJSpeech | en | single, female |
| VOC  | Parallel WaveGAN| CSMSC | zh | single, female |
| VOC  | Parallel WaveGAN| AISHELL3 | zh | multi-speaker |
| VOC  | Parallel WaveGAN| LJSpeech | en | single, female |
| VOC  | Parallel WaveGAN| VCTK | en | multi-speaker |
| VOC  | Multi Band MelGAN| CSMSC | zh | single, female |
| VOC  | Style MelGAN| CSMSC | zh | single, female |
| VOC  | HiFiGAN| CSMSC | zh | single, female |
| VOC  | WaveRNN| CSMSC | zh | single, female |



## CLS
| Task | Model| Dataset | Sample Rate|
| ---  | --- | --- | --- |
| CLS | panns_cnn6 | Audioset | 32k |
| CLS | panns_cnn10 | Audioset | 32k |
| CLS | panns_cnn14 | Audioset | 32k |


## Speaker Verification
| Task | Model| Dataset | Sample Rate|
| ---  | --- | --- | --- |
|Speaker Verification | ECAPA-TDNN |VoxCeleb | 16k |


## ST
| Task | Model| Dataset | 
| ---  | --- | --- | 
| en_to_zh | fat_st_ted | Ted-En-Zh |


## Text
| Task | Model| Dataset |  Lang |
| ---  | --- | --- | --- |
| punc | ernie_linear_p7_wudao | IWSLT2012-Zh | zh |
| punc | ernie_linear_p3_wudao| IWSLT2012-Zh | zh |


## KWS
| Task | Model| Dataset |  Lang |
| ---  | --- | --- | --- |
| KWS | MDTC | HeySnips | en |