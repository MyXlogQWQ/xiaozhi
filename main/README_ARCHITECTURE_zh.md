# xiaozhi-esp32 固件核心说明

## 1. 项目概述
本目录是设备端固件核心实现，运行在 ESP32 系列芯片上。核心能力包括：
- 设备启动与主事件循环（状态机驱动）
- 音频采集、唤醒词检测、Opus 编解码、播放
- 与云端通过 WebSocket 或 MQTT+UDP 建立语音会话
- OTA 版本检查、激活与升级
- 设备端 MCP Server（工具发现与调用）
- 多开发板适配（Wi-Fi、4G、双网络）

## 2. 技术栈
按功能分类如下（不含版本号）：

- 前端/UI
  - LVGL（LCD 图形界面）
  - OLED/LCD 抽象显示层
  - 字体与图标资源（内置 assets）
- 后端/通信
  - WebSocket（双向文本+二进制音频）
  - MQTT（控制面）+ UDP（音频面）
  - JSON（cJSON）与 JSON-RPC 2.0（MCP）
  - HTTP（OTA/激活/资源下载）
- 音频与算法
  - Opus 编解码
  - ESP-SR（唤醒词/语音前端能力）
  - AEC/VAD（设备侧或服务侧协同）
- 数据与配置
  - NVS（设备本地配置、凭据、UUID）
  - 分区表与 OTA 分区管理
- 开发与构建工具
  - ESP-IDF + CMake
  - Kconfig（板型、语言、功能开关）
  - Python 脚本（语言文件、默认 assets 生成）

## 3. 项目架构
整体为“事件驱动 + 分层组件”：

1. 入口层
   - `main.cc` 初始化 NVS 后进入 `Application::Initialize()` 与 `Application::Run()`。
2. 应用编排层
   - `application.cc` 作为中枢：状态切换、网络事件处理、协议初始化、音频收发调度、OTA 激活流程。
3. 能力层
   - `audio/` 负责采集/处理/编码/解码/播放。
   - `protocols/` 负责网络通道与消息格式。
   - `ota.cc` 负责版本检查、配置下发、固件升级。
   - `mcp_server.cc` 负责设备工具注册与 JSON-RPC 调用。
4. 板级抽象层
   - `boards/common/board.*` 定义统一硬件/网络接口；
   - `wifi_board.cc`、`ml307_board.cc`、`dual_network_board.cc` 实现网络侧差异。

关键数据流：
- 上行音频：Mic -> AudioService -> Opus -> Protocol -> 云端
- 下行音频：云端 -> Protocol -> Opus 解码 -> AudioService -> Speaker
- 控制消息：云端 JSON -> Protocol -> Application/McpServer -> 本地动作
- 配置/激活：OTA HTTP 响应 -> NVS 配置（mqtt/websocket）-> Protocol 选型

## 4. 目录结构
仅列核心业务目录与关键文件：

```text
main/
  main.cc                      # 固件入口
  application.cc/.h            # 主事件循环、状态机调度、协议与OTA编排
  ota.cc/.h                    # OTA检查、激活、升级
  settings.cc/.h               # NVS读写封装
  mcp_server.cc/.h             # 设备端MCP Server与工具系统
  device_state*.{cc,h}         # 设备状态定义与状态机
  protocols/
    protocol.cc/.h             # 协议抽象接口与通用消息发送
    websocket_protocol.cc/.h   # WebSocket实现
    mqtt_protocol.cc/.h        # MQTT+UDP实现（含AES-CTR音频加密）
  audio/
    audio_service.cc/.h        # 音频总线与任务编排
    audio_codec.cc/.h          # 编解码器抽象层
    processors/                # AEC/VAD处理器实现
    wake_words/                # 唤醒词实现
  boards/
    common/
      board.cc/.h              # 统一板级接口
      wifi_board.cc            # Wi-Fi网络板
      ml307_board.cc           # 4G网络板
      dual_network_board.cc    # Wi-Fi/4G双网络切换
    <board-name>/              # 具体开发板实现（大量）
  display/                     # OLED/LCD/LVGL显示实现
  led/                         # LED抽象与实现
  assets/                      # 语言/音频/表情等内置资源
  Kconfig.projbuild            # 功能开关、板型、语言与配置项
  CMakeLists.txt               # 源文件组织、板型选择、资源嵌入
```

## 5. 核心文件说明
### 5.1 入口文件和配置文件
- `main/main.cc`
  - 启动入口，完成 NVS 初始化并进入应用主循环。
- `main/Kconfig.projbuild`
  - 定义 OTA URL、板型选择、语言、音频/功能开关。
- `main/CMakeLists.txt`
  - 根据 `BOARD_TYPE` 选择板级源码；注册 `audio/protocols/mcp/ota` 等组件；嵌入语言音频资源。
- 根目录 `sdkconfig.defaults`
  - 默认构建配置（分区表、编译选项、LVGL裁剪等）。

### 5.2 核心业务逻辑实现
- `main/application.cc`
  - 统一处理网络连接、激活、协议生命周期、设备状态和事件分发。
- `main/audio/audio_service.cc`
  - 三任务模型（输入/输出/编解码），负责实时音频流水线。
- `main/ota.cc`
  - 从 OTA 接口拉取配置与固件信息，处理激活和升级落盘。

### 5.3 数据模型和 API 接口
- `main/protocols/protocol.h`
  - `AudioStreamPacket`、`BinaryProtocol2/3` 数据结构；
  - `Protocol` 抽象接口（`OpenAudioChannel`、`SendAudio`、`SendMcpMessage` 等）。
- `main/mcp_server.h`
  - `McpTool`、`Property`、`PropertyList` 工具参数与返回模型；
  - JSON-RPC 2.0 请求/响应处理入口。

### 5.4 关键组件和服务模块
- `main/protocols/websocket_protocol.cc`
  - WebSocket hello 握手、二进制音频收发、文本 JSON 消息分发。
- `main/protocols/mqtt_protocol.cc`
  - MQTT 控制通道 + UDP 音频通道，含 AES-CTR 加解密与序列号校验。
- `main/boards/common/wifi_board.cc` / `ml307_board.cc`
  - Wi-Fi 与 4G 网络接入、事件上报、状态信息输出。

## 6. 操作说明
本目录对应的是“设备端固件”，不是独立 PC 服务进程。运行方式如下：

1. 开启固件（设备端）
   - 在项目根目录执行：
   - `idf.py set-target <esp32s3|esp32c3|esp32p4>`
   - `idf.py menuconfig`（选择板型和语言）
   - `idf.py flash monitor`
2. 关闭固件
   - `Ctrl+C` 退出串口监视；
   - 设备断电或复位即停止当前运行态。
3. 预期现象
   - 串口日志出现 `main`、`Application`、`AudioService`、`WS` 或 `MQTT` 标签；
   - 首次联网后会执行激活/版本检查；
   - 空闲状态可见待机 UI，唤醒后进入监听/说话状态切换。

补充：本仓库的“服务端操作”请见 `scripts/README_SERVER_zh.md`（调试服务脚本）与根目录 README 中列出的第三方后端仓库。
