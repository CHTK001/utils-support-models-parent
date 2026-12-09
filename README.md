# utils-support-models-parent

预编译 ONNX 模型库聚合项目。模型以 jar 形式发布到 GitHub Packages，通过 SPI 机制与应用层解耦。

## 模块

本仓库共 **141** 个模型资源模块（全部版本 `4.0.0.43`），按主要能力分为：

| 分组 | 模块数 | 代表模块 |
|---|---|---|
| ASR 语音识别 | 7 | `whisper`、`sensevoice`、`paraformer-zh-small`、`zipformer-zh`、`wespeaker` |
| TTS 语音合成 | 4 | `mms-tts-eng`、`moss-tts`、`pocket-tts`、`vits-icefall-zh` |
| OCR / 文档 | 16 | `paddleocrv6-tiny`、`paddleocrv6-medium`、`ppdoclayout*`、`doclaynet`、`qota-ocr`、`lac`、`macbert4csc` |
| 嵌入 / 文本 | 27 | `bge-*`、`minilm-*`、`cn-clip-*`、`chinese-clip-vit-h-14`、`wemm-embedding-*`、`openembed-0.8b`、`ms-marco-minilm-l6` |
| 视觉 | 73 | `yolo*`、`scrfd-face`、`retinaface-r34`、`tinaface`、`sam2-tiny`、`animegan*`、`gfpgan`、`rmbg*` |
| 其它 / 专项 | 14 | `action-c3d`、`dfsmn-ans`、`timestral-5m`、`ueba`、`vit-gpt2-captioning` |

完整清单见根 `pom.xml` 的 `<modules>`，各模块的资源路径见其 `src/main/resources`。

## 使用方式

### Maven

```xml
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/CHTK001/utils-support-models-parent</url>
    </repository>
</repositories>

<!-- 按需引入 -->
<dependency>
    <groupId>com.chua</groupId>
    <artifactId>utils-support-models-onnx-whisper</artifactId>
    <version>4.0.0.43</version>
</dependency>
```

### Gradle

```kotlin
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/CHTK001/utils-support-models-parent")
    }
}

dependencies {
    implementation("com.chua:utils-support-models-onnx-whisper:4.0.0.43")
}
```

## 模型下载

部分体积较大的权重不随 Git 提交，按需运行 `scripts/fetch-*.ps1` 拉取：

```bash
pwsh ./scripts/fetch-fire-smoke.ps1      # 其它：fetch-action-c3d / fetch-barcode / fetch-doclaynet /
                                        # fetch-ppe / fetch-seal-detect / fetch-seal-inspection / fetch-table-detect
```

脚本会写入对应模块的 `src/main/resources`，再执行 `mvn clean install` 打包。未拉取的模块仍可编译，但对应模型在运行时不可用。

运行时由 `ModelRegistry`（或 `NativeLoader`）从 classpath 解压到缓存目录；没有内嵌资源时按注册条目的 `downloadUrl` + `downloadFiles` 下载。

## 构建

```bash
mvn clean install -DskipTests
```

## 发布

```bash
mvn deploy
```

目标仓库：`https://maven.pkg.github.com/CHTK001/utils-support-models-parent`

## 新增模型

1. 新建 `utils-support-models-onnx-<name>` 资源模块，把主模型与运行所需配置（`config.json`、`tokenizer.json`、`vocab.txt`、标签、词典、`*.onnx_data` 等）放在同一 `src/main/resources` 目录。
2. 在 `utils-support-parent-starter` 的 `OnnxModelRegistrar` 中 `reg(...)` 注册模型；有 `downloadUrl` 时，**必须**把主文件之外的配置/词表/外置权重登记到 `downloadFiles`（同远程目录用相对文件名，跨目录用绝对 URL）。只登记主模型会导致下载后无法预处理或解码。
3. 注册后用 `ModelRegistry.get(id).downloadFiles()` 核对附属文件清单，并编译 `utils-support-deeplearning-onnx-starter`。
