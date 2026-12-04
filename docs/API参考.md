# LingTTS SDK 0.5.0 API

包含 lingtts_engine.h，用 lingtts_engine_default_cfg() 初始化配置，再调用
create/speak/set_speed/stop/destroy。结构体完整定义见随包头文件。
模型与前端可由配置指针提供（保持有效且 16 字节对齐），或由同名 Flash 分区映射。
使用 get_mem() 查询实际工作区；INTERNAL 配置共享前端与合成临时区。

speak 同步执行，通过 PCM 回调提供 16 kHz int16 数据，回调返回非零或调用 stop 可中止。
set_speed 接受有限正数，推荐 0.5～2.0，默认 1.0；无效值不改变已有语速。
同一引擎串行调用；销毁和音色切换不得与合成并发。

## S3 兼容接口

- cfg.license/license_size 必须为空；显式传入返回 LINGTTS_ERR_LICENSE (-6)。
- cfg.g2pm/g2pm_size 必须为空；完整非空请求返回 LINGTTS_ERR_MODEL (-1)，不配对参数返回 ERR_ARG (-3)。
- lingtts_set_license 对有效 tts 返回 ERR_LICENSE，对 NULL tts 返回 ERR_ARG。
- lingtts_is_licensed 恒返回 0（不表示商业使用权）；eval_seconds_left 返回 UINT32_MAX。
- fe_g2pm_arena_size 返回 0；set_g2pm 对有效 fe 的空绑定返回 OK，非空返回 ERR_MODEL，NULL fe 返回 ERR_ARG。
- 不执行设备验签、不读取授权分区；保留设备 ID 查询作为诊断，不用于申请 S3 许可。
- 普通 .ltv 仍校验格式、CRC 和基础模型匹配；带签名标记的 .ltv 返回 ERR_VOICE (-5)，不跳过验签后放行。
- lingtts_version() 返回 SDK 版本字符串 0.5.0。
- LINGTTS_HAS_TENSOR_DEBUG=0；lingtts_set_debug 保留 ABI 但不注册回调、不输出中间张量。PCM 回调和统计接口正常工作。

默认中文路径可使用 engine_tts() 获取底层合成器；英语路径返回 NULL，使用 lingtts_english.h 的英语接口。
模型和词典必须使用同一语言的配套资源；不提供运行时双资源包管理。
