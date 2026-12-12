# KajiuliBot-Allay-Server

KajiuliBot 的 **Allay** 适配仓库（v0.1.7）。

本仓库自包含。注意：**Allay 的 Gradle 插件要求 JVM 21**，所以这个仓库必须用 JDK 21 跑 Gradle。

## 构建

```bash
export JAVA_HOME=/path/to/jdk-21
./gradlew :server-Allay:shadowJar \
  -Dorg.gradle.java.installations.paths=/path/to/jdk-21,/path/to/jdk-8
```

（AdapterCommon 用 JDK 8 toolchain，所以路径里要带上 JDK 8，否则会报找不到 javaCompiler。）

产物：`server/Allay/build/libs/KajiuliBot-Allay-0.1.7.jar`

## 安装

jar 放进 Allay 的 `plugins/`，配置目录 `plugins/kajiulibot/config.yml`，入口 `agent.allay.HuHoBotAllay`。

## 配置

只走 Redis，key 与其它系列一致。

## 更新检查

`https://github.com/kajiuli/KajiuliBot-Allay-Server/releases`

## 许可

AGPL-3.0，见 `LICENSE`。
