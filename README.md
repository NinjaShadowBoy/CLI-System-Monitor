# CLI System Monitor

A terminal system monitor I started writing in Kotlin as a follow-up to my [Linux hardware notes](https://github.com/NinjaShadowBoy/Studying-how-Linux-interacts-with-hardware). The idea is a full-screen terminal "cockpit" showing CPU, memory, disk, network, USB, and audio status with single-key navigation. Design notes and mockups live in [CLI-System-Monitor-Docs](https://github.com/NinjaShadowBoy/CLI-System-Monitor-Docs).

**Status: early work in progress.** Right now there is:

- A refreshing terminal screen drawn with JLine (`q` to quit)
- `/proc` readers for CPU, memory, and uptime in `System.kt` (Linux-only)

The main screen still displays placeholder values; `System.kt` isn't wired into it yet, and `Network.kt` and `Storage.kt` are empty.

## Stack

Kotlin 2.2 (JVM toolchain 17), `kotlinx.coroutines`, `kotlinx.serialization`, JLine 3, and Gradle (wrapper included).

## Build and run

You need JDK 17+.

```bash
git clone https://github.com/NinjaShadowBoy/CLI-System-Monitor.git
cd CLI-System-Monitor
chmod +x gradlew
./gradlew build
```

There's no Gradle `run` task yet, so open the folder in IntelliJ IDEA and run `main()` in `src/main/kotlin/Main.kt` with "Emulate terminal in output console" enabled.

## Layout

```text
src/main/kotlin/
├── Main.kt      main loop and key handling
├── Screen.kt    terminal helpers (clear, goto, shell command)
├── System.kt    /proc CPU, memory, and uptime readers
├── Network.kt   empty placeholder
└── Storage.kt   empty placeholder
```
