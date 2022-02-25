# Goal
1. compliance with kaldi and librosa     
1. sox effect to process audio    
1. backend with libsndfile, sox, kaldi    
1. Fbank, MFCC, Pitch can be frozen in graph
1. High Performance 
1. more DSP tools


# Layout of Source File

```
|-- backends  # sox/libsndfile and so on backend
|   |-- __init__.py
|   |-- soundfile_backend.py
|   `-- sox_backend.py
|-- datasets  # dataset
|   |-- __init__.py
|   |-- dataset.py
|   |-- esc50.py
|   |-- gtzan.py
|   |-- tess.py
|   `-- urban_sound.py
|-- features  # librosa feature
|   |-- __init__.py
|   `-- librosa.py
|-- functional # function of DSP and so on
|   |-- __init__.py
|   |-- functional.py
|   `-- window.py
|-- io         # audio io 
|   |-- __init__.py
|   `-- audio.py
|-- kaldi      # kaldio, kaldi feature, and so on
|   `-- __init__.py
|-- sox_effects # sox effect
|   `-- __init__.py
`-- utils       # misc
    |-- __init__.py
    |-- download.py
    |-- env.py
    |-- error.py
    |-- log.py
    `-- time.py
```