<div align="center">

中文 ・ [日本語](README.ja.md) ・ [English](README.en.md)

<img src="images/banner.jpg" alt="MangaTL：生肉进，熟肉出">

**日文漫画的翻译、去字、嵌字，用一个 Windows 软件做完**

[介绍页（可以拖动试效果）](https://www.manga-re.com/apps/mangatl) ・ [使用指南](docs/使用指南.md) ・ [提问和建议](https://github.com/zzhuxiaojun-glitch/MangaTL-assets/issues)

</div>

> [!NOTE]
> **新版还没有开放下载。** 安装包已经做到 4.14.1，正在做发布前的检查，好了会放在 [Releases](https://github.com/zzhuxiaojun-glitch/MangaTL-assets/releases)。

## 效果

<img src="images/before.jpg" alt="同一格漫画的三个阶段：日文原稿、去字、中文版">

## 六步做完一话

<img src="images/steps.jpg" alt="导入、识别、翻译、去字、嵌字、审校导出">

每一步都可以停下来自己改。详细步骤和截图见[使用指南](docs/使用指南.md)。

## 界面

**审校**：左边看图，右边改译文。

<img src="images/review.jpg" alt="审校页，左边是中文版漫画，右边是逐句译文">

**对照**：原稿和成品并排，一起放大、一起移动。漏擦、漏翻当场标下来，改完打勾。

<img src="images/compare.jpg" alt="对照视图，正在给一个气泡标问题">

**嵌字编辑器**：点一下气泡就能改字体、字号、描边、角度。

<img src="images/editor.jpg" alt="嵌字编辑器，选中气泡后弹出样式面板">

## 特点

| | |
|---|---|
| **擦得干净** | 按字的形状擦，尽量保住气泡边线、网点和人物；没擦好的地方用画笔修 |
| **排版像汉化组** | 竖排标点、直角引号、换列自动处理；对白、怒吼、心声用不同字体 |
| **称呼前后一致** | 术语表记人名和招式，人物档案记自称和口头禅，整部作品通用 |
| **能接 AI 助手** | 在设置里打开后，电脑上的 AI 编程助手可以看图翻译、写回译文、重新嵌字 |
| **能多人接力** | 一话导出成交接包，对方导入后接着做 |
| **中日英三语** | 界面有中文、日文、英文；成品可以出中文版和英文版 |

界面外观可以换，默认是「鼠鼠书窝」的白天版：

<img src="images/themes.jpg" alt="六种外观的审校页截图">

## 安装前看一眼

| 项目 | 要求 |
|---|---|
| 系统 | Windows 10 或 11，64 位 |
| 显卡 | 不需要独立显卡 |
| 联网 | 第一次使用要下载文字识别模型，约 450 MB，之后不用再下。连不上 Hugging Face 时会自动换国内地址 |
| 费用 | 软件免费。机器初翻要填你自己的翻译 Key，费用按那家服务的规定；不填 Key，其他功能照常用 |

**隐私**：没有账号。识别、去字、嵌字都在你的电脑上完成，漫画、译稿和 Key 也存在本机。只有两种情况会把内容发出去：用机器初翻时，识别出的文字会发给你选的翻译服务；用 AI 助手时，它能看到你让它处理的页面。

## 常见问题

<details>
<summary><b>机器翻完能直接看吗？</b></summary>

看个大概可以。谁在说话、是不是反话、双关怎么翻，机器经常判断错，想要好读还是要审校一遍。
</details>

<details>
<summary><b>Windows 提示「未知发布者」？</b></summary>

安装包没有购买代码签名，所以会有这个提示。请只从本仓库的 Releases 下载；不放心就先不要安装。
</details>

<details>
<summary><b>第一次处理漫画很慢，或者报错？</b></summary>

第一次要下载约 450 MB 的文字识别模型，首页会显示进度。没下成功就点「重试」，会从断开的地方接着下。
</details>

<details>
<summary><b>译好的漫画在手机上怎么看？</b></summary>

导出 EPUB，用同一作者做的安卓阅读器 [LightReader](https://github.com/zzhuxiaojun-glitch/LightReader-Android) 打开。
</details>

## 关于这个仓库

- 这里放软件介绍、指南、安装包，以及软件运行时要下载的文件，不放 MangaTL 主程序的源码。
- Releases 里的 `assets-v1` 是给软件用的，不需要手动下载。
- MangaTL 不提供漫画内容。请只处理你有权使用的作品，发布译稿前先确认授权。
- 页面上的角色和示例漫画是 MangaTL 的原创内容。

**用到的开源项目**：文字检测来自 [comic-text-detector](https://github.com/dmMaze/comic-text-detector)（GPL-3.0），做成单独的程序随新版安装包附带，源码在它目录里的 `source.zip`；日文识别用 [manga-ocr](https://github.com/kha-white/manga-ocr)（Apache-2.0）。感谢这些项目的作者。
