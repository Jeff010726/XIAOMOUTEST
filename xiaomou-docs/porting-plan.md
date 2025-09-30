# Xiaomou Firmware Porting Plan

## 目标
- 在定制 Xiaomou 板上运行小智固件，保持语音、显示、网络能力。
- 打通 ES8311/NS4150 音频链路、3.5" ST7796S 屏幕和 OV2640 摄像头。
- 为后续量产和 OTA 升级提供独立的固件通道。

## 工作分解
1. **板级定义**
   - 新建 `main/boards/xiaomou/`，补齐 `config.h`、`config.json`、`xiaomou_board.cc`、`README.md`。
   - 在 `Kconfig.projbuild` 加入 `CONFIG_BOARD_TYPE_XIAOMOU`，`CMakeLists.txt` 里映射字体/资源。
2. **音频链路**
   - 初始化 I2C (`GPIO4/5`)，I2S (`GPIO6/14/12/13/11`)。
   - 以 `Es8311AudioCodec` 实现麦克风 + 扬声器路径，`GPIO9` 控制功放。
3. **显示驱动**
   - 复用 `esp_lcd_st7796`，配置 SPI 引脚 (`GPIO15/16/17/7/18/2`) 与背光 PWM。
   - 校准分辨率/方向，验证 LVGL UI。
4. **摄像头支持**
   - 使用 `Esp32Camera`，映射 8 位数据线与同步信号，设定 12 MHz XCLK。
   - 验证帧采集、镜像方向，确保与 UI 交互兼容。
5. **系统整合**
   - 处理 Boot 按键、指示灯及 Wi-Fi 配网逻辑。
   - 必要时扩展 MCP 控制（亮度、音量、摄像头开关等）。
6. **构建与验证**
   - `idf.py -DBOARD_NAME=xiaomou build`，调整 sdkconfig 直至通过编译。
   - 真机测试：上电、自检、音频、显示、摄像头、OTA。
   - 记录问题与解决方案，以备后续批量生产。

## 依赖与风险
- LCD/摄像头方向需结合结构件确认，避免 UI 颠倒。
- 摄像头仅 8 位数据，总线映射错误会导致花屏或崩溃。
- 电池电量检测若未接入 ADC，需在 UI 中屏蔽相关信息。
- 后续若加入触摸功能，需要硬件连接 CTP 引脚。

## 产出物
- `main/boards/xiaomou/` 板级源码。
- 更新后的 `Kconfig.projbuild`、`CMakeLists.txt`、`config.json`。
- `xiaomou-docs/` 中维护的硬件与移植文档。
- 编译测试记录与烧录指引（待硬件验证后补充）。
