# Wandfield

Wandfield 是一款支持 Windows PC 和 SteamVR 的单人第一人称魔法游戏。瞄准岩石念「悬浮咒」，等它升到空中，再朝远处念「瓦迪瓦西」把它投出去。你也可以把树炸成树桩，再对着原处念「修复如初」。

**[下载 P36 正式版（Windows 64 位，约 317 MiB）](https://github.com/bloodycloud/Wandfield/releases/download/v1.0.36/Wandfield-P36.zip)** · [查看所有版本与文件校验值](https://github.com/bloodycloud/Wandfield/releases)

## 开始游玩

完整解压 `Wandfield-P36.zip`，保留游戏目录里的所有文件和文件夹。语音模型已随包提供。旧版本可以保留，P36 的设置单独保存。

| 平台 | 启动方式 | 第一次施法 |
| --- | --- | --- |
| Windows PC | 双击 `Wandfield.exe` | 用鼠标瞄准后念咒。没有麦克风时，按 Tab 选咒，单击左键施放。 |
| PCVR | 安装 Steam 和 SteamVR，连接头显与手柄，双击 `WandfieldVR.exe`。它会自动启动 SteamVR。 | 用右手魔杖瞄准后念咒。按下右摇杆可快捷施放悬浮咒，按右扳机放下物体。 |

在**训练场**练习施法、开宝箱，或翻开「咒语大全」查看 43 个魔咒的中文念法。进入**禁林**后，念「和平模式」可以清场探索暗屋，念「生存模式」可以恢复怪物刷新。

语音识别在本机运行。进入关卡后先瞄准再开口，暂停时麦克风会停止监听。若没有反应，请在「设置 → 声音设置」中选择麦克风并检查 Windows 麦克风权限。完整操作、手柄映射和常见问题见压缩包内的 `试玩说明.md`。

## 开源致谢

Wandfield 的语音施法模块 MagicVoice 使用以下开源项目。感谢各位作者和贡献者。

| 项目 | 在游戏中的用途 | 许可证 |
| --- | --- | --- |
| [X-ASR](https://github.com/Gilgamesh-J/X-ASR) · [X-ASR-zh-en 模型](https://huggingface.co/GilgameshWind/X-ASR-zh-en) | 流式语音识别 | Apache-2.0 |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | 在本机运行识别模型并处理咒语热词 | Apache-2.0 |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | 模型推理 | MIT |
| [NAudio](https://github.com/naudio/NAudio) | 麦克风音频采集 | MIT |
| [ToolGood.Words.Pinyin](https://github.com/toolgood/ToolGood.Words.Pinyin) | 将识别结果转换成拼音，匹配咒语念法 | MIT |
| [.NET](https://github.com/dotnet/runtime) 和 [Windows Forms](https://github.com/dotnet/winforms) | 运行语音程序和设备设置窗口 | MIT |

各组件的版本、版权声明和许可原文见 P36 压缩包中的 `THIRD_PARTY_NOTICES.txt` 和 `Licenses/` 目录。上述许可证仅适用于各自的第三方组件。
