# Xiaomou 定制开发板

基于 ESP32-S3-WROOM-1-N16R8 模组的语音交互设备，板载 ES8311 音频编解码器、NS4150B 功放、3.5 英寸 ST7796S SPI LCD 以及 OV2640 摄像头接口。

## 主要外设引脚

- **I2C (Codec/Sensor):** `GPIO4` (SCL), `GPIO5` (SDA)
- **I2S (音频):** `GPIO6` (MCLK), `GPIO14` (BCLK), `GPIO12` (LRCK), `GPIO11` (DIN), `GPIO13` (DOUT)
- **功放使能:** `GPIO9`
- **LCD (ST7796S SPI):** `GPIO15` (CS), `GPIO16` (SCK), `GPIO17` (MOSI), `GPIO7` (DC), `GPIO18` (RESET), `GPIO2` (SDO)
- **LCD 背光:** `GPIO3`
- **摄像头 (OV2640, 8-bit DVP):**
  - SCCB: `GPIO42` (SIOD), `GPIO41` (SIOC)
  - 时钟/同步: `GPIO37` (XCLK), `GPIO46` (PCLK), `GPIO39` (HREF), `GPIO40` (VSYNC)
  - 数据: `GPIO1`, `GPIO21`, `GPIO10`, `GPIO48`, `GPIO47`, `GPIO45`, `GPIO35`, `GPIO38`
- **按键/指示:** `GPIO0` (Boot 按键), `GPIO36` (指示灯)

## 构建说明

使用 `config.json` 中的 `xiaomou` 构建配置：

```bash
idf.py set-target esp32s3
idf.py -DBOARD_NAME=xiaomou build
```

固件默认采用 16MB Flash / 8MB PSRAM，并使用 `partitions/v2/16m.csv` 分区表。

