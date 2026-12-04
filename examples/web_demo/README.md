# LingTTS web_demo 0.5.0

ESP32-S3 N16R8 + MAX98357A，BCLK=15、LRCK=16、DIN=7，默认音量 50%。
在本目录运行 idf.py build；按实际串口 flash/monitor。
使用 16 MB Flash、八线 PSRAM；仅把 assets 中的配套模型和词典写入资源分区，不写 NVS 或设备授权区。
连接热点 LingTTS-Demo，密码 lingtts-demo，浏览器打开 http://192.168.4.1 。
输入中文，选择 0.5～2.0 倍语速播放。可成套替换独立英语 1.1.0 资源，不提供混合朗读。
接口包含 /api/status，旧 licensed 字段在本版不表示设备或商业授权，unlimited 为 true。
本版无需设备凭证、不联网激活、不限制周期或次数；商业部署仍须书面授权。
