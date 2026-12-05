# LingTTS: Offline Chinese and English Neural Text-to-Speech for ESP32-S3

[简体中文](README.md) | English

LingTTS is a neural text-to-speech model for offline Chinese and English speech synthesis on ESP32-S3-class devices. It generates speech locally from Chinese or English text, including stories, short passages and device information. The ESP-IDF SDK provides an integration interface.

**Chinese samples:** [short sample](samples/mandarin-short.wav) · [short story](samples/mandarin-story.wav) · [type and synthesize your own text](https://edge.lingcorex.cn/#listen). The Chinese WAV samples are from a previous LingTTS Voice A release. The online demo runs a separately deployed PC build; use board measurements below for device performance.

## What's new in 0.5.0

- **Improved Mandarin pronunciation:** frontend 1.0.2 refines context-sensitive readings for common polyphonic characters, grammatical constructions and conversational neutral tones.
- **Smaller SDK:** remove unused modules and redundant license files.
- **Consistent resource packages:** unify the directory layout, version labels and instructions for Mandarin Voices A/B and American English Voice A.

[Release notes](releases/v0.5.0.md) · [Download SDK and demo firmware](https://github.com/LingCoreX-AI/LingTTS/releases/tag/v0.5.0)

## Offline Chinese and English speech synthesis on ESP32-S3

The same LingTTS SDK and engine API generate speech locally on ESP32-S3 using the loaded Chinese or English resources. No cloud connection is needed; the ESP-IDF SDK provides the integration interface.

### Chinese

Synthesizes Mandarin stories, short passages, instructions and device information from Chinese text.

**Listen first:** [Chinese short sample](samples/mandarin-short.wav) · [Chinese story](samples/mandarin-story.wav) · [type Chinese text online](https://edge.lingcorex.cn/#listen). The Mandarin WAV samples are from a previous version; the online demo runs a separately deployed PC build.

- **Resources:** 1.83 MB per voice model, or about 2.38 MB including the trimmed dictionary.
- **Board speed:** approximately 0.42 RTF with PSRAM on ESP32-S3 N16R8 for the Mandarin hello example.
- **Voices:** Mandarin female A and B. Voice A is the default; Voice B is a separate model resource.

### English

Synthesizes everyday conversations, instructions, stories and short passages with an American English female voice.

**Listen first:** [English short sample](samples/english-short.wav) · [English story](samples/english-story.wav). Both WAV samples were generated from text by an actual ESP32-S3.

- **Resources:** 1.61 MB model plus an approximately 95 KB trimmed dictionary, about **1.71 MB** combined.
- **Board speed:** approximately 0.39 RTF with PSRAM on ESP32-S3 N16R8 for the English hello example.
- **Voice:** one American English female Voice A. Download the optional English resources and replace the model and dictionary together; hello and web_demo are shared.

RTF is synthesis compute time divided by audio duration. Lower is faster; values below 1 are faster than real time. Performance depends on the text, application and memory configuration.

**Offline use and licensing:** both languages synthesize locally. Examples use MIT; the core engine, models and dictionaries use the separate community license. Commercial deployment requires written authorization.

If LingTTS is useful for your ESP32 or embedded speech project, consider starring the repository so you can find it again and help other developers discover it.

## ESP32-P4 Port and Board Performance

LingTTS has been ported to the **ESP32-P4**, and offline Chinese and English synthesis passed on-device tests. The ESP32-P4 rev 3.2 test board ran at 400 MHz with 32 MiB of PSRAM. Audio output was 16 kHz mono PCM.

| Language | Memory mode | Synthesis RTF | Time to first PCM |
| --- | --- | ---: | ---: |
| Chinese | PSRAM | 0.373–0.388 | 184.0–208.5 ms |
| Chinese | Internal RAM workspace | 0.497–0.545 | 254.3–278.7 ms |
| English | PSRAM | 0.358–0.363 | 109.5–131.8 ms |
| English | Internal RAM workspace | 0.473–0.485 | 160.5–182.1 ms |

Each language and memory mode was tested on three sentences, with three runs per sentence. The table shows the range of per-sentence medians. RTF is synthesis time excluding audio callback time, divided by audio duration. Values below 1 are faster than real time. Time to first PCM is measured from the synthesis call to the first non-empty audio callback.

To try LingTTS on an ESP32-P4 board, [request the P4 evaluation build on the LingCoreX website](https://edge.lingcorex.cn/lingtts/business/#contact).

## Specifications

16 kHz, 16-bit mono PCM, delivered in chunks. Mandarin model 1.1.1 and frontend 1.0.2.
The hello example uses a 4 MB Flash layout; the web demo requires ESP32-S3 N16R8 and MAX98357A.
See the [integration guide](docs/集成指南.md) and [resource packages](docs/资源包.md).

## Voices

### Chinese voices

Two Mandarin female voices are available: **Voice A** is included in the common SDK and ready-to-flash demo; **Voice B** is distributed as `lingtts-resources-zh-CN-female-b-0.5.0-community.tar.gz` in the [v0.5.0 Release](https://github.com/LingCoreX-AI/LingTTS/releases/tag/v0.5.0).

Voice B is a complete model; replace the model resource as described in the [integration guide](docs/集成指南.md). The demo defaults to Chinese Voice A. Keeping both Chinese voices requires an extra model partition, and switching requires recreating the engine.

### English voice

One **American English female Voice A** is available, model version **1.1.0**. Download `lingtts-resources-en-US-female-a-0.5.0-community.tar.gz` from the [v0.5.0 Release](https://github.com/LingCoreX-AI/LingTTS/releases/tag/v0.5.0).

Upgrade to the common SDK, then [replace the model and dictionary together](docs/英语资源切换.md). No application replacement or changes to hello/web_demo are required. English Voice A and Mandarin Voice A are separate language models. Mixed-language speech and automatic runtime management of two language packages are not supported.

## Try it on a board

The demo requires an ESP32-S3 N16R8 board, MAX98357A amplifier and speaker. Connect BCLK to GPIO 15, LRC to GPIO 16, and DIN to GPIO 7. Download the community demo package from [Releases](../../releases), extract it and run:

```bash
python -m pip install esptool==4.12.0
python flash.py --port COM5  # Linux / WSL: python3 flash.py --port /dev/ttyUSB0
```

Connect a phone to the `LingTTS-Demo` Wi-Fi hotspot (password `lingtts-demo`), open http://192.168.4.1, enter Chinese text, select a speech speed and play it. Defaults are 1.0× speed and 50% playback volume.

For ESP-IDF integration, clone this repository and fetch the versioned binary SDK package with checksum verification:

```bash
# Linux / WSL
./scripts/get-sdk.sh

# Windows PowerShell
.\scripts\Get-LingTTSSdk.ps1
```

Then build from the SDK directory printed by the script, with ESP-IDF 5.5.6 configured:

```bash
idf.py -C examples/hello -B build/hello build
```

The examples and integration files are in this repository. The precompiled component, model and dictionary are distributed in the separately licensed SDK package. See the [Chinese integration guide](https://github.com/LingCoreX-AI/LingTTS/blob/main/docs/%E9%9B%86%E6%88%90%E6%8C%87%E5%8D%97.md).

## Limitations

- Chinese resources do not speak full English sentences; load the separate English resources. Mixed-language speech, SSML and emotion controls are unsupported.
- Polyphonic characters, names and model numbers may be mispronounced.

## Community projects

Share board ports, applications and other projects in [LingCoreX Community](https://github.com/LingCoreX-AI/community).

Community contribution: [fully offline voice Q&A about UNIHIKER K10 device specifications](https://github.com/LingCoreX-AI/community/blob/main/cases/unihiker-k10.md), shared by [rockets-cn](https://github.com/rockets-cn). The case links to the upstream project and technical discussion.

## License

Examples, public headers and integration files use the [MIT license](licenses/MIT.txt). The precompiled engine, model, dictionary and demo firmware use the separate [LingTTS Community License 1.0](licenses/LingTTS-Community-License-1.0.md). The core and model are not open-source software. Personal projects, education, and internal company R&D, testing and prototypes are free; commercial deployment requires written authorization. Contact service@lingcorex.cn.

Report board, documentation or pronunciation issues via [GitHub Issues](../../issues), including the board, SDK version, memory configuration and relevant logs. Do not include secrets or personal information.

## Speech speed

The hotspot demo offers 0.5–2.0× speech speed (default 1.0×). In the hello example, menuconfig → LingTTS hello → Speech speed percent accepts 50–200.

Set `cfg.speed = 1.2f` before engine creation, or call `lingtts_engine_set_speed(e, 0.8f)` between utterances in the same task that calls `speak`. Speed scales predicted phoneme durations; PCM and I2S stay at 16 kHz.
