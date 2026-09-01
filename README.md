# ESP32 Demo 多工程仓库

本仓库统一管理多个 ESP32 系列（ESP32-C6、ESP32-S31）的示例工程，所有工程基于 ESP-IDF 开发。

> 当前通过 SSH 连接虚拟机进行开发，代码直接保存在虚拟机上的该仓库中。

## 目录结构

```text
esp32_demo/
├── README.md                          # 本文件（仓库说明）
├── docs/
│   └── git-workflow.md                # Git 分支与发布流程
├── esp32_c6_demo/                     # ESP32-C6 系列示例
│   ├── ble_adv/                       # BLE 广播示例
│   └── ws2812b/                       # WS2812B LED 灯带示例
└── esp32_s31_demo/                    # ESP32-S31 系列示例
    ├── display_lvgl/                  # 板级显示 + LVGL 基础示例
    ├── hello_world/                   # 最小工程（串口打印）
    ├── lvgl_init/                     # LVGL 初始化示例
    └── lvgl_ble_wifi/                 # LVGL 显示 + BLE/Wi-Fi 综合工程（当前重点）
```

## 示例工程说明

### ESP32-C6 系列（`esp32_c6_demo/`）

| 工程 | 说明 |
| ---- | ---- |
| `ble_adv` | BLE 广播示例，演示 NimBLE 广播配置与启动 |
| `ws2812b` | WS2812B LED 灯带控制示例（RMT 驱动） |

### ESP32-S31 系列（`esp32_s31_demo/`）

| 工程 | 说明 |
| ---- | ---- |
| `display_lvgl` | 基于 `esp_board_manager` 初始化 LCD，运行 LVGL 显示 |
| `hello_world` | 最小可编译工程，串口输出 Hello World |
| `lvgl_init` | LVGL 初始化流程示例 |
| `lvgl_ble_wifi` | 综合工程：LVGL 显示 UI + BLE/Wi-Fi 开发（当前重点） |

## 重点工程：`lvgl_ble_wifi`

该工程用于带屏 ESP32-S31 设备的 UI 与无线功能开发，目前 UI 部分已完成，BLE 业务正在开发中。

### 当前功能

- 基于 `esp_board_manager` 初始化 LCD 屏幕与触摸（GT1151）
- 基于 `esp_lvgl_adapter` 驱动 LVGL 渲染与输入
- UI 由 **EEZ Studio** 可视化设计工具生成，运行时调用 `ui_init()` 加载

### 目录说明

```text
lvgl_ble_wifi/
├── main/                              # 应用入口
│   ├── main.c                         # app_main 入口
│   ├── app_lvgl_runtime.c / .h       # 板级初始化 + LVGL 运行时启动
│   ├── CMakeLists.txt                 # 组件编译配置（含 user 目录源码）
│   └── idf_component.yml              # 组件依赖清单
├── user/                              # 用户自定义代码
│   ├── eez_lvgl_ui/                   # EEZ Studio 生成的 UI 代码
│   │   ├── inc/                       # ui.h / screens.h / styles.h 等头文件
│   │   └── src/                       # ui.c / screens.c / styles.c / images.c
│   └── ble/                           # BLE 开发目录（预留，正在开发中）
├── partitions.csv                     # 分区表
├── sdkconfig.defaults*                # 各芯片默认配置
└── pytest_board_manager_display_lvgl.py
```

> 说明：`main/CMakeLists.txt` 通过 `../user/eez_lvgl_ui/src/*.c` 将 UI 源码纳入编译，并将 `../user/eez_lvgl_ui/inc` 加入头文件搜索路径。后续 BLE 代码建议放入 `user/ble/`，并在 `main/CMakeLists.txt` 的 `SRCS` / `REQUIRES` 中同步注册。

## 环境要求

- ESP-IDF **6.2**（master 分支，已安装于 `~/.espressif/master/esp-idf`）
- 通过 `idfmaster` 命令激活 ESP-IDF 环境
- 目标芯片：ESP32-S31 / ESP32-C6
- 开发方式：VS Code + ESP-IDF 扩展，SSH 远程连接虚拟机

## 构建与烧录

每个工程都是独立的 ESP-IDF 项目，进入对应目录后：

```bash
# 1. 激活 ESP-IDF 环境
idfmaster

# 2. 构建
idf.py build

# 3. 烧录（替换为实际串口）
idf.py -p /dev/ttyUSB0 flash

# 4. 串口监视（退出按 Ctrl-]）
idf.py -p /dev/ttyUSB0 monitor
```

也可以直接在 VS Code 中打开对应工程，使用 ESP-IDF 扩展的构建 / 烧录命令。

## Git 工作流

- 以 `main` 作为稳定基线分支
- 从 `main` 创建短期特性分支，例如：
  - `feature/ble-scan-interval`
  - `feature/ws2812b-effects`
  - `feature/lvgl-ble-wifi-ui`
- 构建验证通过后合并回 `main`

详细的分支与发布规则见 `docs/git-workflow.md`。

## 提交规范

提交信息建议按“模块/工程”加前缀，便于检索历史：

- `ble_adv: 优化广播间隔`
- `ws2812b: 新增彩虹动画预设`
- `lvgl_ble_wifi: 接入 EEZ Studio UI`
- `repo: 更新 README 与工作流文档`
