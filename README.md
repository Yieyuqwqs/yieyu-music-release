<div align="center">

# 夜雨音乐 · Yieyu Music

**为热爱音乐的人而作**

[![Release](https://github.com/Yieyuqwqs/yieyu-music-release/actions/workflows/release.yml/badge.svg)](https://github.com/Yieyuqwqs/yieyu-music-release/actions/workflows/release.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material3-4285F4?logo=jetpackcompose&logoColor=white)
![Media3](https://img.shields.io/badge/Media3-ExoPlayer-FF6F00)
![C++](https://img.shields.io/badge/C%2B%2B-DSP%20Engine-00599C?logo=cplusplus&logoColor=white)
![Android](https://img.shields.io/badge/Android-API%2021%2B-3DDC84?logo=android&logoColor=white)

原生 Android 音乐播放器 · 八平台聚合 · 秒播 · 跟手

</div>

---

## 特性

- **八平台聚合** — 网易云 / QQ音乐 / 酷狗 / 酷我 / JOOX / 番茄 / 汽水 / Bilibili，一处搜索，统一队列
- **解析链** — 直连优先、网关与 JS 自定义音源按优先级串行试播，跨平台同曲兜底并标注来源
- **LX 自定义音源** — 沙箱 QuickJS，脚本仅可联网，兼容 LX 音源格式
- **歌词** — 逐字高亮、焦点羽化、翻译/音译、迷你歌词、桌面歌词
- **音效** — 10 段 EQ、卷积混响、环绕、频谱可视化，C++ DSP 引擎
- **界面** — 沉浸式播放页、清晰动态壁纸、完全自定义主题、签名入场
- **本地音乐** — 目录扫描、歌单导入（含 LX 歌单迁移）、下载管理

## 架构

```text
┌─────────────────────────────────────────────────────────┐
│  feature/   player · search · playlist · settings ...   │
├─────────────────────────────────────────────────────────┤
│  core/      domain · network · player · customsource    │
│             native (C++ DSP) · mvi                      │
├─────────────────────────────────────────────────────────┤
│  Kotlin + Compose + Media3        QuickJS 沙箱 (LX源)    │
└─────────────────────────────────────────────────────────┘

  搜索 ──▶ 候选序列 ──▶ 直连 ─▶ 网关 ─▶ 脚本 ─▶ 跨平台兜底
                              │ 任一成功即播，失败如实报错
                              ▼
                        ExoPlayer 拉流 ──▶ DSP ──▶ 出声
```

状态以密封类建模，非法状态无法表示；失败是类型的一部分，不靠补丁判断。

## 下载

到 [Releases](https://github.com/Yieyuqwqs/yieyu-music-release/releases) 或
[Actions](https://github.com/Yieyuqwqs/yieyu-music-release/actions) 下载对应架构的 release APK：

| 架构 | 适用 |
|---|---|
| `app-arm64-v8a-release.apk` | 多数手机 |
| `app-armeabi-v7a-release.apk` | 老设备 |
| `app-x86_64-release.apk` | 模拟器 |
| `app-universal-release.apk` | 不确定时兜底 |

## 构建

```bash
./gradlew :app:assembleRelease
```

正式版仓库只构建 release APK；全套测试在开发仓库完成，验证通过才同步至此。

## 公告

本软件免费提供，仅供个人学习与欣赏音乐使用，不得用于商业用途。
音乐内容来自各平台公开接口，版权归原权利人所有；如涉及侵权请联系删除。
账号与播放数据保存在本地设备，不上传服务器。
使用本软件产生的任何后果由使用者自行承担。

## 开发

**夜雨** — 设计与开发 · [@Yieyuqwqs](https://github.com/Yieyuqwqs)

特别鸣谢：开源社区（AndroidX · Compose · Media3），以及每一位听歌的人。

<div align="center">

夜雨音乐 · 为热爱音乐的人而作

</div>
