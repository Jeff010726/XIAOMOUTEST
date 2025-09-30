# ST7796S LCD Integration Notes

## 面板信息
- 尺寸：3.5 英寸，320 × 480，透射式。
- 控制器：Sitronix ST7796S，4 线 SPI。
- 供电：2.7–3.3 V（与 MCU 共享 3V3）。
- 背光：白光 LED，GPIO3 通过 MOSFET Q1 控制，输入高电平点亮。

## FPC2 引脚对照
| Pin | 信号 | 网络 | 描述 |
|----:|------|------|------|
| 7 | LEDK | LEDK | 背光阴极（连接 MOSFET） |
| 8 | LEDA | LEDA | 背光阳极（3V3） |
| 9 | GND | GND | 地 |
| 10 | RESET | SPI_RESET | 复位，低有效 |
| 11 | SDI | SPI_MOSI | 主机 MOSI |
| 12 | SDO | SDO | 主机 MISO（可选读） |
| 14 | SCK | SPI_SCK | SPI 时钟 |
| 15 | RS/DC | SPI_DC | 数据/命令选择 |
| 16 | CS | SPI_CS | 片选 |
| 17 | IOVCC | +3V3 | IO 电源 |
| 18 | VCI | +3V3 | 模拟电源 |
| 19–22 | GND | GND | 地 |

触控相关引脚（1–6）当前未连接，可留待触控模组版本使用。

## 固件要点
- 使用 esp_lcd_new_panel_st7796，SPI 主机建议 SPI3_HOST，时钟 40 MHz 起调。
- 在 LCD 初始化后调用：
  - esp_lcd_panel_invert_color(panel, false)
  - esp_lcd_panel_swap_xy(panel, true)（竖屏布局）
  - esp_lcd_panel_mirror(panel, false, false)
- SpiLcdDisplay 构造时使用 DISPLAY_WIDTH = 320，DISPLAY_HEIGHT = 480。
- 背光通过 PwmBacklight(GPIO3, false) 管理，可根据需要调整 PWM 频率。

## 调试清单
1. 上电确认 GPIO3 输出 PWM，调节亮度是否生效。
2. 通过 LVGL 显示测试画面，检查旋转与镜像是否符合面板安装方向。
3. 若出现花屏，可降低 SPI 时钟（如 26 MHz、20 MHz）。
4. 如需读取面板状态，配置 DISPLAY_SPI_MISO_PIN = GPIO_NUM_2 并启用 io_config.flags. 
