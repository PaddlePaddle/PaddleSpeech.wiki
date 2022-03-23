# TTS Text Frontend Benchmark

## CER

### G2P
我们使用[WER(词错率)](https://zhuanlan.zhihu.com/p/114414797) 指标评估中文 G2P 系统。

### TN
我们使用[CER(字错率)](https://zhuanlan.zhihu.com/p/114414797) 指标评估中文 TN 系统。

```
CER = (S + D + I) / N

S（substitution） 表示替换的字符数目
D（deletion）表示删除的字符数目
I（insertion）表示插入的字符数目
N 表示参考序列中字符总数

CER值的范围是[0, 无穷大)
```

## 测试数据

### [G2P](https://github.com/PaddlePaddle/PaddleSpeech/blob/develop/examples/other/g2p/README.md)  

测试集使用 BZNSYP。

### [TN](https://github.com/PaddlePaddle/PaddleSpeech/blob/develop/examples/other/tn/README.md) 

使用我们收集的 [case](https://github.com/PaddlePaddle/PaddleSpeech/blob/develop/examples/other/tn/data/textnorm_test_cases.txt) 作为测试集。

## 测试结果

### G2P

The `WER` is: 0.026014352515701198

```text
     ,--------------------------------------------------------------------.
     |        | # Snt    # Wrd  | Corr    Sub    Del    Ins    Err  S.Err |
     |--------+-----------------+-----------------------------------------|
     | Sum/Avg|  9996   299181  | 97.3    2.7    0.0    0.0    2.7   52.2 |
     `--------------------------------------------------------------------'
```

> 测试脚本[在此](https://github.com/PaddlePaddle/PaddleSpeech/blob/develop/examples/other/g2p/README.md)


### TN

The `CER` is: 0.00730093543235227
```text
      ,-----------------------------------------------------------------.
      |        | # Snt  # Wrd | Corr    Sub    Del    Ins    Err  S.Err |
      |--------+--------------+-----------------------------------------|
      | Sum/Avg|  125    2254 | 99.4    0.1    0.5    0.2    0.8    4.8 |
      `-----------------------------------------------------------------'
```

> 测试脚本[在此](https://github.com/PaddlePaddle/PaddleSpeech/blob/develop/examples/other/tn/README.md)



