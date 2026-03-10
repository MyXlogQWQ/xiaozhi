# xiaozhi-esp32 服务端相关脚本说明

## 1. 项目概述
`scripts/` 目录包含构建辅助、资源处理和调试脚本。  
其中可直接作为“本地服务端”运行的核心脚本是：
- `audio_debug_server.py`：启动 UDP 接收服务，保存收到的 PCM 音频为 WAV 文件，用于设备端音频链路调试。

说明：完整业务后端（ASR/LLM/TTS）不在本仓库中，根 README 已提供第三方后端仓库链接。

## 2. 技术栈
- 前端
  - 无（命令行脚本）
- 后端
  - Python 标准库（`socket`、`wave`、`argparse`）
- 数据库
  - 无
- 开发工具
  - Python 解释器
  - ESP-IDF（配合固件调试时使用）

## 3. 项目架构
`audio_debug_server.py` 架构非常直接：
1. 创建 UDP Socket 并绑定 `0.0.0.0:8000`
2. 根据参数创建 WAV 文件（采样率、声道）
3. 循环接收 UDP 数据包并写入 WAV
4. 捕获 `KeyboardInterrupt`，关闭文件和 Socket

数据流：
- 设备端发送 PCM/调试音频 UDP 包 -> 本地 UDP Socket -> WAV 文件落盘

## 4. 目录结构
核心目录结构（仅列服务端相关与常用脚本）：

```text
scripts/
  README_SERVER_zh.md         # 本文档
  audio_debug_server.py        # UDP调试服务（可启动/停止）
  build_default_assets.py      # 默认资源构建
  gen_lang.py                  # 多语言头文件生成
  release.py                   # 发布流程辅助
  download_github_runs.py      # CI产物下载辅助
  acoustic_check/              # 声学检测工具集
  spiffs_assets/               # 资源打包脚本
  p3_tools/                    # P3音频转换与播放工具
  ogg_converter/               # OGG转换工具
  Image_Converter/             # 图像资源转换工具
```

## 5. 核心文件说明
### 5.1 入口文件和配置文件
- `scripts/audio_debug_server.py`
  - 入口 `main(samplerate, channels)`，通过命令行参数控制采样率和声道：
    - `--samplerate/-s`（默认 16000）
    - `--channels/-c`（默认 2）

### 5.2 核心业务逻辑实现
- `socket.socket(AF_INET, SOCK_DGRAM)` + `bind(('0.0.0.0', 8000))` 实现 UDP 服务监听。
- `wave.open(..., 'wb')` 创建 WAV 文件并持续写入帧数据。
- `recvfrom(8000)` 循环接收音频数据并记录来源地址/长度。

### 5.3 数据模型和 API 接口
- 无数据库模型。
- 输入接口：UDP 数据包（端口 `8000`）。
- 输出接口：本地 WAV 文件（命名格式 `<samplerate>_<channels>.wav`）。

### 5.4 关键组件和服务模块
- 网络模块：UDP socket
- 文件模块：WAV 写入
- 参数模块：argparse CLI

## 6. 操作说明
### 6.1 开启服务端
在项目根目录执行：

```bash
python scripts/audio_debug_server.py --samplerate 16000 --channels 2
```

或使用默认参数：

```bash
python scripts/audio_debug_server.py
```

### 6.2 关闭服务端
- 在终端按 `Ctrl+C`；
- 脚本会进入 `finally`，关闭 socket 和 wav 文件。

### 6.3 预期现象
- 启动后输出：
  - `Start saving audio from 0.0.0.0:8000 to <samplerate>_<channels>.wav...`
- 收到数据后持续输出：
  - `Received <N> bytes from (<ip>, <port>)`
- 停止后输出：
  - `Stopping recording...`
  - `WAV file '<file>.wav' saved successfully`

如果无数据打印，通常表示设备端未向 `IP:8000` 发送调试音频或网络不可达。
