# 介绍

此仓库用来存放科大讯飞学习机展讯机型（无论课堂版还是零售版）利用下载模式或者CVE提取出除system,vendor以外的重要分区

为的是方便用户自行对平板进行维修（救砖）

欢迎各位玩机佬的PR以及各位fork成私有仓库

侵权请开issue联系我(删除|下架)本(项目|部分文件)

# 文件命名方式

ToB:课堂/校园版

ToC:零售版

`{ToB|ToC}_机型名称_{平台代号|无}_注释.zip`
注释目前有：
nonboot:无boot分区
RECs:目前只适用于>=13的展讯设备，因为原文件>100MB会触发Git LFS警告，故拆分成两部分以规避。

# 文件制作方式

全选你要上传的分区镜像（不允许把镜像放入嵌套目录，否则会导致GitHub Action无法修补）,使用7-Zip-Zstandard以zip拓展名、LZMA2算法压缩得到zip文件,并按照"文件命名方式"所述格式进行重命名

# 使用方式

- 拿去救砖（注：可能需要先签名一遍才能刷进去，当然你改分区名称强刷也行，但一定刷完得改回来）
- 拿去root机器
  - fork [Tomking062大佬的这个项目](https://github.com/TomKing062/action_big_resign_with_magisk)到自己Github账号下,进入你fork后的项目,Actions->resign\_v3->Run Workflow,URL填`https://github.com/KawaiiSparkle/KDXF_IMP_IMAGES/raw/refs/heads/main/`<文件名.zip> 并Run Workflow即可,然后能在Releases中找到修补产物`resign.zip`打开取boot分区刷入即可
- 拿原版REC生成TWRP设备树，然后编译一个自己的TWRP

# 收集机型进度

- 所有有条件能收集到的展讯KDXF机型

## 零售版|学习机(按芯片类型分类)

### T310

- [x] Q10

### T710(ud710)

- [x] T10:ctg2.0 
- [x] T20:ctg3air
- [x] TX20板型:A10/Q20/C10全系(C10/C10Pro/C10S) TX20可通用内核 
- [x] SA30板型:Q30/P30
- [x] SA30Pro板型:S30/S30D
- [x] CK10AIR板型:Lumie10
- [x] X3Pro:CB30
- [x] X2Pro
- [x] Z1

### T760(ums9620)

- [x] T30Lite:SE50
- [x] T90Lite:DE30Pro
- [x] S30Turbo:CA30PRO
- [x] P30Turbo:CA30PRO
- [x] Lumie10Pro:CK10

## 校园版|学生机(按芯片类型分类)

### T710(ud710)

- [x] C6
- [x] C6Plus
- [x] C6S
- [x] C8Pro
- [x] C8Air
- [x] C8hPro
- [x] E8h

# 捐赠

如果我们的项目帮到了您，欢迎通过以下方式支持我们：

发送 Deepseek / Kimi / Kimi-Code / MiMO / GLM / Claude 等模型的 API-Key 及 API 地址至 qwq0d000721@proton.me

您捐赠的这些资源将被用于：

- 完善本项目文档与教程
- 推动科大 AI 学习机玩机公益教程 iflytek-leaking/KDXF-LEAKiNG-Project 的建设
- 探索新的固件破解与备份思路
- 研究更牛逼的东西并在将来有人做出来其中一部分的完整功能并开源到Github时全量公开

# 分区镜像哈希与取证对照 (SHA256SUMS)

`SHA256SUMS` 列出全部 zip 的 SHA-256。

其中两个包包含本 GPL 合规取证案例（报告 FDL-GPL-2026-001）所分析的引导分区，哈希逐字节吻合：

| OTA 包 | 设备 | 包内分区 | SHA-256（与分析样本一致） |
|---|---|---|---|
| ToC_Q20_TX20.zip | Q20 (T710/ud710) | u-boot-spl-16k.bin | 104bf328607df2a7c990176aeecb97d708658b64215e3f59e23570709aefa46f |
| ToC_Q20_TX20.zip | Q20 (T710/ud710) | u-boot.bin | 6cdf16b113d0bba2f9827ddd9fc253acdfa2a6df7bf474a5557d64ba18a9e2e0 |
| ToC_T90Lite_DE30Pro.zip | T90Lite (T760/ums9620) | splloader | 2cd4be42d999e02c46feff460dc00f3637378d4058d523d970d3bfe35e20ff3a |
| ToC_T90Lite_DE30Pro.zip | T90Lite (T760/ums9620) | uboot_a | 58decfc7cb76fb5ce29c52ee3b35e542d2ea33bafd731225a3af235f712d4731 |

即：官方 OTA 包 -> 内含分区镜像 -> 与取证报告中的分析对象为同一文件。
