# Spotify Backend

A local mock server for a Spotify-style Android client. Built with Ktor and Netty, it serves a home feed, playlists, and MP3 files. All data ships with the project, so you don't need a database, an account, or a Spotify API key.

## Quick start

Install JDK 11, then run the command for your system from the project root. The Gradle Wrapper is included; the first run needs an internet connection to download Gradle and the dependencies.

**Windows PowerShell**

```powershell
.\gradlew.bat run
```

**macOS / Linux**

```sh
sh ./gradlew run
```

The server listens on `0.0.0.0:8080`. Open [http://localhost:8080/](http://localhost:8080/) in a browser on the same computer; if you see `Hello World!`, it is running. Press `Ctrl+C` to stop it.

## API

All endpoints use `GET`. The links below work on the computer running the server.

| Path | Returns |
| --- | --- |
| [`/`](http://localhost:8080/) | The text `Hello World!` |
| [`/feed`](http://localhost:8080/feed) | An array of home feed sections, each with a `section_title` and `albums` |
| [`/playlists`](http://localhost:8080/playlists) | All playlists, each with an `id` and `songs` |
| [`/playlist/{id}`](http://localhost:8080/playlist/1) | The playlist with the given ID, or `null` (still with status 200) if there is no match |
| [`/songs/{filename}.mp3`](http://localhost:8080/songs/LeeSSang_Hexagonal.mp3) | The matching MP3 file |

### From feed to playback

An album's `id` in the feed is also its playlist ID. To play the album **Hexagonal**, for example, the client:

1. Gets the album's `id`, `1`, from `/feed`.
2. Requests `/playlist/1`.
3. Passes `songs[0].src` to the player.

The first song in that playlist looks like this:

```json
{
  "name": "HEXAGONAL (Intro)",
  "lyric": "Bizzy",
  "src": "http://10.0.2.2:8080/songs/LeeSSang_Hexagonal.mp3",
  "length": "3:47"
}
```

## Connecting an Android client

`10.0.2.2` is the Android emulator's alias for the host computer. Each `src` is a fixed absolute URL that uses this address, and it does not change with the client's API base URL. If playlists load but songs don't play, first check which address the player is requesting.

| Client runs on | API base URL | Audio URL |
| --- | --- | --- |
| Android Studio emulator | `http://10.0.2.2:8080/` | Use `src` as returned |
| Development computer | `http://localhost:8080/` | Replace `10.0.2.2` in `src` with `localhost` |
| Physical device on the same LAN | `http://<computer's LAN IP>:8080/` | Replace `10.0.2.2` in `src` with the computer's LAN IP |

## Updating the data

1. Add the MP3 to [static/songs/](src/main/resources/static/songs/).
2. Add the song to its playlist in [playlists.json](src/main/resources/playlists.json). Fill in all four string fields shown in the example above. The filename in `src` must match the MP3 exactly, including case and extension.
3. To show a new playlist on the home feed, add an album with the same ID to an `albums` array in [feed.json](src/main/resources/feed.json). An album can appear in more than one section.
4. Restart the server to load the changes. If you run the packaged JAR, rebuild it first.

`/feed` and `/playlists` return the JSON files as they are, but `/playlist/{id}` parses all of `playlists.json` into Kotlin models. If you add a field to a playlist or song, also add it to `Playlist` or `Song` in [Application.kt](src/main/kotlin/com/laioffer/Application.kt); otherwise, `/playlist/{id}` will fail.

## Building and testing

The project uses Kotlin 1.8.10, Ktor 2.2.4, and Gradle 7.5.1. The commands below are for PowerShell; on macOS or Linux, replace `.\gradlew.bat` with `sh ./gradlew`.

| Command | Purpose |
| --- | --- |
| `.\gradlew.bat run -Pdevelopment` | Run the server in Ktor development mode |
| `.\gradlew.bat test` | Run the tests; [ApplicationTest](src/test/kotlin/com/laioffer/ApplicationTest.kt) has no test cases yet |
| `.\gradlew.bat build` | Build the project and run all checks |
| `.\gradlew.bat buildFatJar` | Package the app, dependencies, and resources into a JAR in `build/libs/` |

After running `buildFatJar`, you can start the server from the project root. `java -version` must report 11 or later:

```sh
java -jar "build/libs/com.laioffer.spotify_backend-all.jar"
```
