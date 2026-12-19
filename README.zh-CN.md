# KDXF_IMP_IMAGES

科大讯飞学习机（展讯平台）的原厂分区镜像备份。压缩包里是救砖、root 和制作 TWRP 设备树
需要的分区；不包含 `system`、`vendor`、`product` 和 `super`。

[English](README.md) | 简体中文

## 文件命名

`{ToB|ToC}_{机型}_{平台代号}_{注释}.zip`

- `ToB` 课堂/校园版，`ToC` 零售版。
- 注释可选：`nonboot` 表示不含 boot 分区；`RECs` 表示恢复相关镜像因原文件超过 100 MB
  会触发 Git LFS 警告，拆成两个包。

zip 使用 LZMA2（7-Zip-Zstandard）压缩。镜像必须放在压缩包根目录，不能套目录；推送后
由 GitHub Actions 自动修补镜像。

## 校验

`SHA256SUMS` 列出所有 zip 的 SHA-256：

```bash
sha256sum -c SHA256SUMS
```

## 用法

- **救砖**：用厂商的下载工具把镜像刷回去。刷完可能需要把分区名改回原样。
- **Root**：fork [TomKing062/action_big_resign_with_magisk](https://github.com/TomKing062/action_big_resign_with_magisk)，
  在 Actions 中运行工作流，URL 填
  `https://github.com/KawaiiSparkle/KDXF_IMP_IMAGES/raw/refs/heads/main/<文件名>.zip`，
  然后在生成的 `resign.zip` 里取 boot 分区刷入。
- **TWRP**：用原版 recovery 生成 TWRP 设备树，自行编译。

## 覆盖机型

零售版（ToC）：

- T310：Q10
- T710（ud710）：T10、T20、TX20（A10 / Q20 / C10 全系）、SA30（Q30、P30）、SA30Pro
  （S30、S30D）、CK10AIR（Lumie10）、X3Pro（CB30）、X2Pro、Z1
- T760（ums9620）：T30Lite（SE50）、T90Lite（DE30Pro）、S30Turbo（CA30PRO）、
  P30Turbo（CA30PRO）、Lumie10Pro（CK10）

课堂版（ToB），T710（ud710）：C6、C6Plus、C6S、C8Pro、C8Air、C8hPro、E8h。

## 问题反馈

需要下架文件或补充机型，请开 Issue。
