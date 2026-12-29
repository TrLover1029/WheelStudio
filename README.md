# 转盘工坊 · Wheel Studio

**把一次抽签变成一段可以回头改写的故事。**

[**下载 Windows 版**](https://github.com/TrLover1029/WheelStudio/releases/latest) · [国内镜像](https://www.modelscope.cn/studios/xuzijun0987/zhuanpan-studio?mode=full&v=200) · [公网版](https://zhuanpan-studio.velvetclover32.chatgpt.site/?v=200) · [双结局示例](examples/lighthouse.json) · [版本记录](CHANGELOG.md)

暴风雨前，你在灯塔捡到了半张海图。雾里传来三声短笛，你会点亮塔灯，还是驾船出海？

在转盘工坊里，每一轮都能自己写选项、设权重，也可以让 AI 接着出题。想看看另一个选择会怎样，回到那一轮开出新分支就行。两条路线的结果和结局都能保留。

![守灯人路线的第三轮转盘，指针停在失踪的姐姐](assets/main.png)

## 试一试《雾海灯塔的最后一夜》

1. 在浏览器打开上面的任一入口，或从本仓库 **Releases** 下载 Windows 版。体验示例无需配置 API。
2. 打开[示例文件](examples/lighthouse.json)，点击 **Download raw file** 下载。Windows 版也可直接选程序目录里的 `灯塔示例.json`。
3. 打开「我的存档」→「导入存档」，选中 JSON。点击「查看结局与视频」，读完「守灯人」的结局。
4. 打开「分支树」，点击末尾的「追雾者」，再点「完成」。回到主界面，看看另一条路线上的人去了哪里。

![两条路线共用第一轮，第二轮从点亮塔灯和驾船出海分开](assets/branches.png)

### 写出第三个结局

在分支树里点击第二轮转盘，选择另一个结果，例如「敲响铜钟」，再创建新分支。在桌面上还可以右键点击卡片，重命名路线、重转或插入一轮。直接修改已完结路线会清除该路线的旧结局，想保留原作可以先导出 JSON。

![大图查看历史转盘，可在前后插入一轮、编辑盘面或重新转动](assets/wheel.png)

## 下载与导出

在 **Releases → v2.0.0 → Assets** 里选择需要的文件。

| 文件 | 用途 |
| --- | --- |
| [WheelStudio-2.0.0-win-x64-setup.exe](https://github.com/TrLover1029/WheelStudio/releases/download/v2.0.0/WheelStudio-2.0.0-win-x64-setup.exe) | Windows 10 / 11 64 位安装包，安装前先关闭桌面程序 |
| [WheelStudio-2.0.0-win-x64-portable.zip](https://github.com/TrLover1029/WheelStudio/releases/download/v2.0.0/WheelStudio-2.0.0-win-x64-portable.zip) | 完整解压后运行「转盘工坊.exe」 |
| [WheelStudio-2.0.0-demo.mp4](https://github.com/TrLover1029/WheelStudio/releases/download/v2.0.0/WheelStudio-2.0.0-demo.mp4) | 约 29 秒的分支操作演示，带中文字幕 |
| [SHA256SUMS.txt](https://github.com/TrLover1029/WheelStudio/releases/download/v2.0.0/SHA256SUMS.txt) | 上述三个文件的 SHA-256 校验值 |

- **做成视频**　GitHub Windows 版默认使用系统自带的媒体功能，无需另装 FFmpeg。选择一条路线，在结局窗口导出横屏、竖屏或两种比例的 MP4。结局文字可另存为文本。
- **换设备**　网页和桌面存档各自独立。用 JSON 带走所有分支。Windows 存档和成片放在 `%USERPROFILE%\转盘工坊数据`，便携版也一样。
- **可选 AI 与语音**　手填题目和本地题库无需 API。调用云端服务会把相关内容发给所选服务商，可能产生费用。顶部「计费」可查看用量及估算金额，实际费用以服务商账单为准。

## 反馈与许可

[提交反馈](https://github.com/TrLover1029/WheelStudio/issues/new)时请附版本、系统或浏览器、复现步骤和预期结果。请先遮盖密钥、个人信息和私人剧情。

这里提供产品成品、说明与示例。转盘工坊自有代码暂未开源。第三方组件沿用各自的许可，相关声明随 Windows 版提供。请参阅程序目录中的 `licenses/NOTICE.txt` 和 `LICENSES.chromium.html`。Electron 所用的 FFmpeg 动态库对应源码和构建补丁也在 `licenses` 目录。安装包未做数字签名，请从本仓库的 Releases 获取并核对 SHA-256。
