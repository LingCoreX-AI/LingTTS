# LingTTS hello 0.5.0

ESP32-S3 最小 I2S 示例，MAX98357A 默认 BCLK=15、LRCK=16、DIN=7。
在本目录运行 idf.py build；之后按实际串口执行 flash/monitor。
默认 4 MB Flash 分区、八线 PSRAM；模型/词典来自 SDK assets。
menuconfig 中的 HELLO_FORCE_INTERNAL 可强制内部工作区，默认语速 1.0、音量 30%。
配置结构保留旧槽位，但不再接受设备凭证或 g2pM 资源；无需激活且不限合成时长。
商用须书面授权。
