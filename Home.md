![PaddleSpeechLogo](https://github.com/PaddlePaddle/PaddleSpeech/blob/develop/docs/images/PaddleSpeech_logo.png)

# Contributing

* [Contributing and Code Style](https://github.com/PaddlePaddle/PaddleSpeech/wiki/Contributing-and-Code-Style)

# Architecture

## Layout of Source File

<p align="center">
<img src="https://github.com/PaddlePaddle/PaddleSpeech/blob/develop/docs/images/arch/paddlespeech_high_layout.jpg" alt="ppspeech_layout" />
</p>

- dataset    
download dataset and generate meta info in jsonline format.  
- examples  
recipe for reproduce experiment.  
- demos  
speech application for industry and/or demo for how to apply model's features.  
- docs  
docs, topic and tutorials of speech task.  
- tests  
unit test, benchmark.
- tools  
dependent toolkits and download scripts, install makefile.
- utils   
script and/or bins used by `examples`.  
- paddleaudio  
please see [here](#paddleaudio).
- paddlespeech  
please see [here](#paddlespeech).
- speechx  
please see [here](#speechx).

## PaddleAudio
* [PaddleAudio Architecture](https://github.com/PaddlePaddle/PaddleSpeech/wiki/PaddleSpeech-Architecture)
* [PaddleAudio Benchmark](https://github.com/PaddlePaddle/PaddleSpeech/wiki/PaddleAudio-Benchmark)

## PaddleSpeech
* [PaddleSpeech Architecture](https://github.com/PaddlePaddle/PaddleSpeech/wiki/PaddleSpeech-Architecture)
* [PaddleSpeech CLI Architecture](https://github.com/PaddlePaddle/PaddleSpeech/wiki/PaddleSpeech-CLI-Architecture)
* [PaddleSpeech Server Architecture](https://github.com/PaddlePaddle/PaddleSpeech/wiki/PaddleSpeech-Server-Architecture)
* [PaddleSpeech Server RESTful API](https://github.com/PaddlePaddle/PaddleSpeech/wiki/PaddleSpeech-Server-RESTful-API)
* [PaddleSpeech Server RESTful Performance](https://github.com/PaddlePaddle/PaddleSpeech/wiki/PaddleSpeech-Server-Performance)

## SpeechX - Unified High Performance Speech Deployment toolkit
* [SpeechX Architecture](https://github.com/PaddlePaddle/PaddleSpeech/wiki/SpeechX-Architecture)
* [SpeechX Performance](https://github.com/PaddlePaddle/PaddleSpeech/wiki/SpeechX-Performance)

# Others
* [Productivity Tool](https://github.com/PaddlePaddle/PaddleSpeech/wiki/Productivity-Tool)