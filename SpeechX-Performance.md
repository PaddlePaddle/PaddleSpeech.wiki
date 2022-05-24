<div data-slate-node="element" class="mp-table-container" style="box-sizing: border-box; -webkit-tap-highlight-color: rgba(0, 0, 0, 0); margin: 1px 0px; overflow: auto hidden; padding-bottom: 8px; padding-top: 32px; position: relative; padding-left: 0px;">

RTF统计实验 | 基于Aishell testset 7176utt上实验，单线程单条顺序测试总的音频时长：36108.9 s模型为 ds2 linear feature， cer 7.8% https://paddlespeech.bj.bcebos.com/s2t/aishell/asr0/asr0_deepspeech2_online_aishell_ckpt_0.2.0.model.tar.gz脚本为：develop r1.0a 版本cpu：cpu MHz : 2599.998 （机器 10.21.226.177） | RTF | 注意：2，3，4的统计中feature是算好后，然后流式解码，而流式解码过程中，是一段段喂如，可以理解feature计算和解码时并行的，可以对比 5，4 可以看出。5的直接输入原始语音，进行流式解码。
-- | -- | -- | --
1 | python export test.sh 约 6.5h | 0.648 |  
2 | ctc beam without lm = 20811.8 | 0.576 |  
3 | ctc beam with lm = 20622.6 | 0.571 |  
4 | TLG decoder = 30824.3 | 0.854 |  
5 | recognizer(wfst) = 30813.7 | 0.853 | 整体流式解码(音频，decode流式进行)

</div><div class="mp-table-serialize-flag" style="box-sizing: border-box; -webkit-tap-highlight-color: rgba(0, 0, 0, 0);"><br style="box-sizing: border-box; -webkit-tap-highlight-color: rgba(0, 0, 0, 0); color: rgb(51, 51, 51); font-family: &quot;PingFang SC&quot;, &quot;Helvetica Neue&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, Arial, SimSun, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">