# Spotify Backend

为 Spotify 风格的 Android 客户端提供本地模拟数据。服务用 Ktor 和 Netty 提供首页推荐、歌单详情和 MP3 文件。所有数据都随项目打包，无需数据库、账号或 Spotify API 密钥。

## 快速启动

准备 JDK 11，在项目根目录运行以下命令。项目自带 Gradle Wrapper，首次运行需要联网下载 Gradle 和依赖。

**Windows PowerShell**

```powershell
.\gradlew.bat run
```

**macOS / Linux**

```sh
sh ./gradlew run
```

服务监听 `0.0.0.0:8080`。在电脑浏览器打开 [http://localhost:8080/](http://localhost:8080/)，看到 `Hello World!` 即表示启动成功。按 `Ctrl+C` 停止服务。

## 从首页到播放

以下链接可在运行服务的电脑上直接打开。所有接口均使用 `GET`。

| 路径 | 返回内容 |
| --- | --- |
| [`/`](http://localhost:8080/) | 文本 `Hello World!` |
| [`/feed`](http://localhost:8080/feed) | 首页分区数组，每个分区包含 `section_title` 和 `albums` |
| [`/playlists`](http://localhost:8080/playlists) | 全部歌单，每个歌单包含 `id` 和 `songs` |
| [`/playlist/{id}`](http://localhost:8080/playlist/1) | 指定 ID 的单个歌单 |
| [`/songs/{文件名}.mp3`](http://localhost:8080/songs/LeeSSang_Hexagonal.mp3) | 对应的 MP3 文件 |

以专辑 **Hexagonal** 为例，客户端从 `/feed` 取得专辑的 `id` 值 `1`，请求 `/playlist/1`，再把 `songs[0].src` 交给播放器。第一首歌的数据如下。

```json
{
  "name": "HEXAGONAL (Intro)",
  "lyric": "Bizzy",
  "src": "http://10.0.2.2:8080/songs/LeeSSang_Hexagonal.mp3",
  "length": "3:47"
}
```

### Android 联调

歌单中的 `src` 是预先写好的绝对地址，不会随客户端的 API 地址自动变化。如果能加载歌单却无法播放，请先检查播放器实际访问的地址。

| 运行客户端的位置 | API 基础地址 | 音频地址 |
| --- | --- | --- |
| Android Studio 模拟器 | `http://10.0.2.2:8080/` | 直接使用返回的 `src` |
| 开发电脑 | `http://localhost:8080/` | 测试时将 `src` 中的 `10.0.2.2` 换成 `localhost` |
| 同一局域网内的真机 | `http://<电脑局域网 IP>:8080/` | 将 `src` 中的 `10.0.2.2` 换成同一台电脑的局域网 IP |

## 更新数据

1. 将 MP3 放入 [static/songs/](src/main/resources/static/songs/)，保留文件名的大小写和扩展名。
2. 在 [playlists.json](src/main/resources/playlists.json) 的对应歌单中添加歌曲，按上面的示例填写四个字符串字段。`src` 的文件名必须与 MP3 一致。
3. 如果要在首页展示新歌单，在 [feed.json](src/main/resources/feed.json) 的 `albums` 中添加同 ID 的专辑。同一专辑可以出现在多个分区。
4. 重启服务以加载资源。如果使用打包后的 JAR，先重新打包再启动。

`/feed` 和 `/playlists` 直接返回 JSON 文件内容，`/playlist/{id}` 会先解析整个歌单文件。给歌单或歌曲新增字段时，请同步更新 [Application.kt](src/main/kotlin/com/laioffer/Application.kt) 中的 `Playlist` 或 `Song`，否则详情接口可能解析失败。

## 构建与测试

项目使用 Kotlin 1.8.10、Ktor 2.2.4 和 Gradle 7.5.1。以下命令适用于 PowerShell，macOS 和 Linux 用户可将 `.\gradlew.bat` 换成 `sh ./gradlew`。

| 命令 | 用途 |
| --- | --- |
| `.\gradlew.bat run -Pdevelopment` | 启用 Ktor 开发模式 |
| `.\gradlew.bat test` | 运行测试，当前 [ApplicationTest](src/test/kotlin/com/laioffer/ApplicationTest.kt) 尚无测试用例 |
| `.\gradlew.bat build` | 构建项目并运行检查 |
| `.\gradlew.bat buildFatJar` | 将应用、依赖和资源打包到 `build/libs/` |

打包后可在项目根目录直接启动服务。

```sh
java -jar "build/libs/com.laioffer.spotify_backend-all.jar"
```
