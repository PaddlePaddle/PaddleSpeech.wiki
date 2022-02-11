# PaddleSpeech Directory design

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