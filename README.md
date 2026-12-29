# LenoMusicSources

LenoMusic 的**独立音源模块仓**（酷我 / 网易云 / 酷狗 / QQ 音乐 / 音乐库 + 第三方聚合 + 歌词/封面实现）。

## 与主程序的关系

- 主程序 `../LenoMusic` 不包含任何音源协议实现，只认 `SourceProvider` 契约；
- 本仓 `sources_plugin.leno` 导出动态模块 API，打包成 `.lenm` 模块包并 **AES-128-CBC 轻加密**成
  `sources.bin`；主程序启动时解密并用 LenoLang 原生 `modules.load_bytes` 进程内加载；
- 改音源只需本仓重新构建 `sources.bin` 并发布/更新到主程序 `plugins/`（或远程清单），
  **不需要重新发布 LenoMusic 主程序**。

## 构建

```bat
:: 需要同级的 LenoLang 编译器：../Leno/build/leno.exe
..\Leno\build\leno.exe tools\build_sources_plugin.leno
```

产物：
- `plugins/sources.bin`（加密模块包，供主程序内嵌/自动更新）
- `plugins/sources-manifest.json`（版本 / 协议 / sha256 / keyVer）
- 同时复制一份到 `../LenoMusic/plugins/` 供主程序打包

也可单测模块包：

```bat
..\Leno\build\leno.exe sources_plugin.leno ...   :: 直接用主程序或
..\Leno\build\leno.exe test\test_netease_crypto.leno
```

## 导出 ABI（主程序经 `modules.call` 调用，模块 ABI = 1）

| 导出 | 说明 |
|---|---|
| `abi(): int` | 必须等于 1 |
| `version(): string` | 模块版本 |
| `sources(): Array[Array[string]]` | `[id, 显示名, "1"/"0", 说明]` |
| `headers(src): Array[string]` | `[UA, "Header: value", ...]` |
| `search(src, kw, limit, cancel): Array[Array[string]]` | 搜索行（`songrow` 字段协议） |
| `probe(rows, budget, cancel): Array[Array[string]]` | 补齐直链/体积（原地改行） |
| `directurl(src, songid): string` | 取直链 |
| `coverurl(src, songid): string` | 封面 URL |
| `savelyric(src, songid, out, mode, row): int` | 保存歌词，返回字节数 |

协议字段见 `songrow.leno`；主程序侧的调用封装在 `../LenoMusic/plugin_provider.leno`。

## 测试

```bat
..\Leno\build\leno.exe test\test_kugou_search.leno
..\Leno\build\leno.exe test\test_netease_crypto.leno
..\Leno\build\leno.exe test\test_lyric_mode.leno
```

## 文件

- `sources_plugin.leno` —— 导出入口（模块包入口）
- `builtin_provider.leno` —— 各音源分派实现（`SourceProvider` 内置实现）
- `kuwo_core.leno` / `netease_core.leno` / `kugou_core.leno` / `qq_core.leno` / `yinyueku_core.leno`
- `kuwo_lyric.leno` 等各源歌词 + `thirdparty.leno`（第三方聚合/探测）+ 各自加密模块
- `songrow.leno` / `parsing.leno` / `source_provider.leno` —— 行协议与 Provider 契约副本（bundle 内自包含）
