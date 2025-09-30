# Xiaomou Board – Hardware Overview

## MCU & Power
- **模块**: ESP32-S3-WROOM-1-N16R8（16 MB Flash / 8 MB PSRAM）。
- **供电链路**:
  - +3V3 由 ME6211C33 LDO 输出。
  - VCC_5V 由 AMS1117-3.3（UP2）从 VSYS 升压/稳压。
  - VSYS 来源于 TP4056 充电管理与 RY3715 升压电路。
  - VBAT 通过 L5 与 NTC2 实现电池监测与温度保护。
- **按键/管理**:
  - BOOT 轻触按键：GPIO0。
  - 侧边按键 EN_A 暴露在排针 H2（默认未接入 MCU）。
  - 状态指示灯：GPIO36 (LED 网)。

## Audio Path
- **编解码器**: ES8311（I2C 控制，I2S 全双工）。
- **I2S 引脚**: GPIO6 (MCLK), GPIO14 (BCLK), GPIO12 (LRCK), GPIO11 (DIN), GPIO13 (DOUT)。
- **功放**: NS4150B 接至 FPC1 扬声器座，GPIO9 控制 CTRL 以启用/静音。
- **麦克风**: 板载 MEMS（MIC1）并行外接座 MIC2，共享 ES8311 模拟输入。

## 显示（ST7796S SPI LCD，FPC2 20P）
- **供电/背光**: LEDA 接 +3V3，LEDK 由 MOSFET Q1（GPIO3）驱动，逻辑高点亮。
- **主要信号**:
  - GPIO17 (MOSI), GPIO16 (SCK), GPIO15 (CS), GPIO7 (DC), GPIO18 (RESET), GPIO2 (SDO)。
  - FPC2 引脚 17/18 提供 3.3 V，9/19/20/21/22 为地。
- **触摸**: 预留电容触摸 6 线（RST/INT/SCL/SDA/VDD/GND），当前未连接。
- 分辨率 320×480，需配合 ST7796S 初始化与方向配置。

## 摄像头（OV2640，J2 24P）
- **电源**: VDD28 (2.8 V) 与 VDD15 (1.5 V) 由板载 LDO 提供。
- **控制**: PWDN 下拉保持开启；RESET 上拉至 VSYS，默认不由 MCU 控制。
- **SCCB**: GPIO42 (SIOD), GPIO41 (SIOC)。
- **同步/时钟**: GPIO37 (XCLK), GPIO46 (PCLK), GPIO40 (VSYNC), GPIO39 (HREF)。
- **数据线（8-bit 模式）**:
  - D2→GPIO1, D3→GPIO21, D4→GPIO10, D5→GPIO48, D6→GPIO47, D7→GPIO45, D8→GPIO35, D9→GPIO38。
  - D0/D1 未引出，需在固件中映射为 8 位数据总线。

## 连接与扩展
- **USB Type-C**: GPIO19/GPIO20 分别对应 USB D-/D+。
- **扩展排针 H2**: EN_A, USB_D+, USB_D-, GND, VCC_5V。
- **电池接口**: PIN4 (1.25 mm) 连接 VBAT 与温度检测网络。

## 未决事项
- 确认 LCD 安装方向以设置 DISPLAY_SWAP_XY 与镜像参数。
- 若需读取电池电量，请确认 VBAT 分压是否接入 MCU ADC（目前未在原理图中发现）。
- 摄像头仅使用 8 位数据（D2–D9），固件需与硬件保持一致。
