## Xiaomou Board Bring-up Notes

该目录集中记录 Xiaomou 定制板在移植前的硬件分析与计划：

- hardware-overview.md：总结 MCUs、电源、音频、显示、连接器等关键信息，来源于 debug/sch/Netlist_Schematic1_2025-09-30.enet。
- camera-ov2640.md：WS-2640-V2（OV2640）摄像头的引脚映射及固件注意事项。
- display-st7796s.md：3.5 英寸 ST7796S SPI LCD 的接线与初始化建议。
- porting-plan.md：移植任务拆解，覆盖板级实现、外设调试、构建与验证。

实现代码时，请保持文档与原理图/实际改动同步，尤其是摄像头数据线与显示屏驱动的配置信息。

