# 转盘工坊 · Wheel Studio

**把一次抽签变成一段可以回头改写的故事。**

[**下载 Windows 版**](https://github.com/TrLover1029/WheelStudio/releases/latest) · [图文安装与安全提示](#windows-安装指南) · [国内镜像](https://www.modelscope.cn/studios/xuzijun0987/zhuanpan-studio?mode=full&v=200p) · [公网版](https://zhuanpan-studio.velvetclover32.chatgpt.site/?v=200p) · [双结局示例](examples/lighthouse.json) · [版本记录](CHANGELOG.md)

暴风雨前，你在灯塔捡到了半张海图。雾里传来三声短笛，你会点亮塔灯，还是驾船出海？

在转盘工坊里，每一轮都能自己写选项、设权重，也可以让 AI 接着出题。想看看另一个选择会怎样，回到那一轮开出新分支就行。两条路线的结果和结局都能保留。

![守灯人路线的第三轮转盘，指针停在失踪的姐姐](assets/main.png)

**第一次玩？** 首次打开会自动进入三步新手教程。跟着高亮提示试转、确认结果，再选下一题。点「跳过教程」或按 Esc 随时退出。已有存档时直接恢复进度。

打开顶部问号「帮助」，在「新手互动教程」里点「开始教程」，可以练习调整权重并转出第一轮、创建新分支或准备导出视频。练习不会修改正式存档、调用 AI 或生成视频。

## 多套 API 与免费 AI 协作

打开「API 配置」保存多个接口和模型，也可以复制现有方案后改模型。从主页的出题方式切换方案。每套密钥都可以单独选择是否记住，共用设备请勿勾选。Windows 使用当前账户加密，网页和手机端使用本地加密存储。同一站点的脚本可在此浏览器使用已保存的密钥。密钥不会随 JSON 存档导出。

不想使用 API 时，在「新建主题」选择「免费 AI 网页协作」。复制提示词到自己选择的 AI 网站或应用，再粘贴回复，预览后使用。发送前检查故事内容，服务额度由所选平台决定。

**Android 体验版 2** 已支持资源版本 3。进入「我的 → 版本更新」检查更新，保存进度后重启。在「世界树」中点「多选」可框选、对齐和局部整理，点「编辑」再点卡片可打开快捷菜单。选择「查询世界线和结局」即可重命名或生成所选世界线的视频。

## 试一试《雾海灯塔的最后一夜》

1. 在浏览器打开上面的任一入口，或从本仓库 **Releases** 下载 Windows 版。体验示例无需配置 API。
2. 打开[示例文件](examples/lighthouse.json)，点击 **Download raw file** 下载。Windows 版也可直接选程序目录里的 `灯塔示例.json`。
3. 打开「我的存档」→「导入存档」，选中 JSON。点击「查看结局与视频」，读完「守灯人」的结局。
4. 打开「分支树」，点击末尾的「追雾者」，再点「完成」。回到主界面，看看另一条路线上的人去了哪里。

![两条路线共用第一轮，第二轮从点亮塔灯和驾船出海分开](assets/branches.png)

### 写出第三个结局

在分支树里点击第二轮转盘，选择另一个结果，例如「敲响铜钟」，再创建新分支。在桌面上还可以右键点击卡片，重命名路线、重转或插入一轮。直接修改已完结路线会清除该路线的旧结局，想保留原作可以先导出 JSON。

![大图查看历史转盘，可在前后插入一轮、编辑盘面或重新转动](assets/wheel.png)

## Windows 安装指南

适用于 Windows 10 / 11（64 位）。想先试用？打开[国内镜像](https://www.modelscope.cn/studios/xuzijun0987/zhuanpan-studio?mode=full&v=200p)即可，无需安装。

### 1. 选一个 Windows 下载包

打开 [2.0.0 发布页](https://github.com/TrLover1029/WheelStudio/releases/tag/v2.0.0-profiles)，展开 **Assets**。需要桌面快捷方式就选 **setup.exe**，免安装选 **portable.zip**，二选一即可。下图最下面的两项 **Source code** 仅包含展示仓库资料，不能用来安装。

![GitHub 发布页的 Assets 列表，第三项是便携版，第四项是安装版](assets/release-downloads.png)

| 文件 | 用途 |
| --- | --- |
| [WheelStudio-2.0.0-win-x64-setup.exe](https://github.com/TrLover1029/WheelStudio/releases/download/v2.0.0-profiles/WheelStudio-2.0.0-win-x64-setup.exe) | Windows 10 / 11 64 位安装包，安装前先关闭桌面程序 |
| [WheelStudio-2.0.0-win-x64-portable.zip](https://github.com/TrLover1029/WheelStudio/releases/download/v2.0.0-profiles/WheelStudio-2.0.0-win-x64-portable.zip) | 完整解压后运行「转盘工坊.exe」 |
| [WheelStudio-2.0.0-demo.mp4](https://github.com/TrLover1029/WheelStudio/releases/download/v2.0.0-profiles/WheelStudio-2.0.0-demo.mp4) | 约 29 秒的分支操作演示，带中文字幕 |
| [SHA256SUMS.txt](https://github.com/TrLover1029/WheelStudio/releases/download/v2.0.0-profiles/SHA256SUMS.txt) | 上述三个文件的 SHA-256 校验值 |

### 2. 运行前先看安全提示

> [!IMPORTANT]
> **2.0.0 的 Windows 安装包未做数字签名。** Windows 可能显示「未知发布者」或「Windows 已保护你的电脑」。这类提示本身无法判断文件是否安全。请确认下载页属于 **TrLover1029/WheelStudio**，再按下方步骤核对文件。
>
> 如果来源不明、校验值不一致，或安全软件明确报告病毒、木马等威胁，**请停止运行**。不要关闭防护或添加排除项。公司、学校设备如受策略限制，请联系管理员。

<details>
<summary><strong>如何核对 SHA-256？</strong> 点开查看 PowerShell 步骤</summary>

1. 在文件资源管理器中打开下载文件所在的文件夹。在地址栏输入 `powershell` 并按回车。
2. 根据下载的文件运行其中一行。便携版请在解压前校验 ZIP。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\WheelStudio-2.0.0-win-x64-setup.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\WheelStudio-2.0.0-win-x64-portable.zip"
```

3. 在[本版校验清单](https://github.com/TrLover1029/WheelStudio/releases/download/v2.0.0-profiles/SHA256SUMS.txt)中找到同名文件，逐位比较输出的 `Hash` 和清单里的 64 位值，字母大小写不影响结果。若下载时文件被重命名，请在命令中填写实际文件名。

校验一致表明文件内容与发布清单相符。它不能验证发布者身份，也不能保证软件没有风险。

</details>

### 3. 按下载的文件启动

**安装版（推荐）**

1. 升级前，在「我的存档」里导出重要存档，再退出正在运行的转盘工坊。
2. 双击下载的 `WheelStudio-2.0.0-win-x64-setup.exe`。如果仅出现 SmartScreen 的未识别应用提示，可点「更多信息」查看文件名。只有在确认来源、校验一致且信任该程序后，才选择「仍要运行」。不确定时请取消，改用[网页版](https://zhuanpan-studio.velvetclover32.chatgpt.site/?v=200p)。
3. 在下图的安装向导中点击右下角的「安装」。安装完成后点击「完成」，从桌面或开始菜单打开「转盘工坊」。

![转盘工坊安装向导，底部有安装和取消两个按钮](assets/install-welcome.png)

**便携版（免安装）**

右键点击下载的 `portable.zip` 压缩包，选择「全部解压」或「全部提取」。打开解压后的「便携版」文件夹，双击「转盘工坊.exe」。请保留同目录的文件和子文件夹。请勿在压缩包内直接运行，也不要只复制单个 EXE。

完成或跳过新手教程，就可以开始自己的故事了。想体验分支剧情，可按[双结局示例教程](#试一试雾海灯塔的最后一夜)导入程序目录中的「灯塔示例.json」。

## 视频导出与存档

- **做成视频**　GitHub Windows 版默认使用系统自带的媒体功能，无需另装 FFmpeg。选择一条路线，在结局窗口导出横屏、竖屏或两种比例的 MP4。结局文字可另存为文本。
- **换设备**　网页和桌面存档各自独立。用 JSON 带走所有分支。Windows 存档和成片放在 `%USERPROFILE%\转盘工坊数据`，便携版也一样。
- **可选 AI 与语音**　手填题目和本地题库无需 API。调用云端服务会把相关内容发给所选服务商，可能产生费用。顶部「计费」可查看用量及估算金额，实际费用以服务商账单为准。

## 反馈与许可

[提交反馈](https://github.com/TrLover1029/WheelStudio/issues/new)时请附版本、系统或浏览器、复现步骤和预期结果。请先遮盖密钥、个人信息和私人剧情。

这里提供产品成品、说明与示例。转盘工坊自有代码暂未开源。第三方组件沿用各自的许可，相关声明随 Windows 版提供。请参阅程序目录中的 `licenses/NOTICE.txt` 和 `LICENSES.chromium.html`。Electron 所用的 FFmpeg 动态库对应源码和构建补丁也在 `licenses` 目录。安装包未做数字签名，请从本仓库的 Releases 获取并核对 SHA-256。
