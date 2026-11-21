# DSP profiles 配置缺口（未闭合）

## 现状

DSP 主固件 `agdsp.bin` 已归档（见 `archive/firmware/`），但内核加载音频通路还要一组
**VBC profile blob**：`audio_structure`、`dsp_vbc`、`cvs`、`dsp_smartamp`，
由驱动 `request_firmware()` 从 `/lib/firmware/<name>` 取。这组 blob 目前**本机、设备、上游仓库都没有**。

## 缺的是什么

| 项 | 内容 |
|---|---|
| 源 XML | `dsp_vbc.xml`、`audio_structure.xml`、`cvs.xml`（`dsp_smartamp` 视固件有无） |
| 产物 blob | 同名文件，落设备 `/lib/firmware/<name>`，格式 `vbc_fw_header`（magic `audio_profile` + num_mode/len_mode + 各 mode 字段） |
| 编译工具 | `mu300-audio` 仓库 `tools/vbc-profile/vbc-profile.py`（已在 `archive/upstream-src/mu300-audio.bundle` 内） |

工具用法：

```sh
python3 vbc-profile.py dsp_vbc.xml audio_structure.xml cvs.xml -o out/
# 每个 XML 编译出同名 blob，打印 num_mode x len_mode、字段数、总字节
```

## 为什么现在取不到

- **设备是 OpenWrt**：没有 Android 的 `/odm`、`/vendor` 分区，`/odm/etc/audio_params/sprd/` 不存在；
  已在设备 `/odm /vendor /lib/firmware /etc /usr/share` 全量检索，无 `audio_structure / dsp_vbc / cvs / *.xml`。
- **上游 `mu300-audio` 仓库不带 XML**：bundle 树里只有编译工具 `vbc-profile.py`，vendor 参数表不在源码里。
- **XML 源头**：同 SoC（UMS9620 / T760，ZTE U30 Air）**Android 固件包**的 `/odm/etc/audio_params/sprd/*.xml`，
  由私有 audio HAL 解析后交给驱动；Linux userspace 没有这一层，需要我们自己从固件 dump 里取 XML 再编译。

## 取到之后怎么做

1. 从同 SoC Android 固件提取 `/odm/etc/audio_params/sprd/` 下对应 XML；
2. 用 `vbc-profile.py` 编译成四个 blob；
3. 逐文件算 sha256，连同源 XML 一起归档进 `archive/firmware/profiles/`，补 `SHA256SUMS` 与出处说明；
4. 设备侧落 `/lib/firmware/`，写 1 到 "DSP VBC Profile Update" mixer control 加载；
5. 回归通话，确认 PCM 不再 EIO、双向有声。

## 与当前通话状态的关系

- DSP 主固件在、19/19 驱动加载、`agdsp.bin` running；缺 profiles 时 PCM 数据通路仍可能 EIO。
- 本次 6.18.60 通话走 **legacy_pcm 直连**兜底，不依赖这组 profile；profiles 缺口不阻塞当前直连通话，
  但完整 DSP 通路（场景路由/增益/智能功放）没闭环。
- EIO 与 profiles 缺失的因果尚未完全分离：补齐 profiles 后若仍 EIO，再转查 DMA / buffer / 后端 DAI 路由。

## 关联

- 主仓库任务 #37：补齐 DSP 通话 profiles 固件并验证出声。
- 上游出处锚点见 `../sources.json` 与 `mu300-audio.bundle`。
