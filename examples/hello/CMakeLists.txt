# LingTTS 最小例子：引擎 API（lingtts_engine.h），几句文本 → I2S 播放
cmake_minimum_required(VERSION 3.16)
# 从解压后的 SDK 包构建，组件与资源位于包根目录。
set(LT_ROOT "${CMAKE_CURRENT_LIST_DIR}/../..")
if(NOT EXISTS "${LT_ROOT}/components/lingtts")
    message(FATAL_ERROR "请从 GitHub Releases 下载并解压 SDK 包，再在包内构建本示例。")
endif()
set(EXTRA_COMPONENT_DIRS "${LT_ROOT}/components/lingtts")
set(LT_ASSETS "${LT_ROOT}/assets")
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
set(PROJECT_VER "0.5.0")
project(lingtts_hello)

# idf.py flash 时把模型和词典写进 lingtts_model / lingtts_fe 分区；
set(LINGTTS_ASSET_DIR "${LT_ASSETS}" CACHE PATH "lingtts.bin / lingtts_fe.bin 所在目录")
if(LINGTTS_LICENSE)
    message(FATAL_ERROR "SDK 0.5.0 S3 does not accept device license files")
endif()
lingtts_flash_assets("${LINGTTS_ASSET_DIR}")
