Welcome to the 2A-LibreLoginNext wiki!
# LibreLoginNext 国内免下载依赖打包版 · 变更说明（Wiki）

> 本文档记录对本仓库 LibreLoginNext 所做改动：**改了什么、为什么这么做、有什么优缺点**。
> 基线与说明对象：上游 `MiguVerse/LibreLoginNext` 0.25.3（commit `d291ccd`）。

---

## 一、一句话总结

把插件从「**启动时用 Libby 联网下载依赖并做 SHA-256 校验**」改为「**所有依赖直接打包进插件本体、零运行时联网**」，并按实际部署环境裁剪为 **Velocity 专用**版本。

| 项目 | 原版（上游） | 本打包版 |
|---|---|---|
| 依赖加载方式 | Libby 启动时按 `libby.json` 动态下载 | 全部 `implementation` 打包进 jar |
| 依赖来源 | jitpack / Maven Central / 官方源 | 本地仓库 `libs-local/` + 阿里云镜像 |
| 联网要求 | 每次启动需联网下载 | **零联网** |
| 支持平台 | Paper / BungeeCord / Velocity | **Velocity only** |
| 产物体积 | 小（骨架，依赖外部下载） | ~33 MB（含全部依赖） |
| 启动行为 | `Loading libraries...` + 下载 + 校验 | 直接加载，无下载无校验 |

---

## 二、背景：为什么需要改

1. **Libby 运行时下载在国内网络下频繁失败**
   原插件在 `onLoad` / 构造器阶段调用 `configureFromJSON()`，按 `libby.json` 清单从 jitpack.io、GitHub、Modrinth、exceptionflug 等源下载依赖并校验 SHA-256。实测结论：
   - `jitpack.io` 对 packetevents / ACF 等 SNAPSHOT 返回 **401**，基本不可用；
   - `GitHub` 直连与 `ghproxy` 超时不可达，`ghfast.top` 404；
   - 仅 `maven.aliyun.com`、`papermc` 快照库、`modrinth` 国内可达。
   结果：服务器在国内经常因「下载失败/校验失败」起不来。

2. **部署形态是 Velocity 代理**
   实际运行环境是 `Velocity 3.5.0` 代理 + Paper 后端，插件需要以 Velocity 插件身份运行，因此平台裁剪到 Velocity。

---

## 三、改动清单（详细）

### 1. 移除 Libby 动态加载机制
- **`settings.gradle`**：移除 jitpack `pluginManagement` 与 libby 插件解析。
- **`Plugin/build.gradle.kts`**：移除 `xyz.miguvt.libby.plugin` 与全部 `libby(...)` 依赖声明，改为 `implementation(...)` 直接打包；新增国内镜像仓库。
- **`VelocityBootstrap.java`**：删除构造器中的 `VelocityLibraryManager` 伪造 `PluginContainer` hack、`configureFromJSON()`、`PacketEventsLibraryLoader.loadPlatform(...)` 调用，改为直接用注入的 `PluginContainer` 初始化 PacketEvents。

### 2. 依赖全部打包进本体
数据库驱动、ACF、配置、缓存、加密、邮件、BStats 等全部改为 `implementation` 打进 jar，并用 Shadow 的 `relocate` 统一搬迁到 `xyz.miguvt.libreloginnext.lib.*`，避免与服务器上其他插件冲突。

### 3. PacketEvents 本地化（关键）
- 从 Modrinth 官方发布（2.13.0，国内可达）下载各平台 fat jar；
- 提取**纯 packetevents 类 + `assets/mappings` 数据**生成 clean jar（`assets` 缺失会导致运行期 `Cannot find resource file mappings/registries/block.nbt`）；
- 在 `build.gradle.kts` 中用 `files()` 直接引用 clean jar；
- 因各平台 fat jar 存在同名但字节码不兼容的共享类（上游特意用 `verifyPacketEventsRuntimeIsolation` 禁止多平台混装），本版只打包 **Velocity 平台** clean jar（`packetevents-velocity-2.13.0-clean.jar`）。
- clean jar 无 pom 会丢失传递依赖，显式补了 `net.kyori:adventure-nbt:4.25.0`。

### 4. 本地 Maven 仓库 `libs-local/`
用于存放国内网络无法稳定获取的 jitpack 依赖（ACF、LegacyMessage、NanoLimbo API、RedisBungee、floodgate/cumulus、geyser-event、velocity-proxy 等），构建时通过 `maven { url = uri("${rootDir}/libs-local") }` 优先解析，绕开 jitpack。

### 5. 平台裁剪（Paper → Velocity）
- 删除 BungeeCord 平台（7 个文件）与 `bungee.yml`；
- 先交付 Paper 版，后按部署环境改为 Velocity-only，删除 Paper 平台（18 个文件）与 `paper-plugin.yml`；
- 仓库当前保留 Paper 版产物供回退使用。

### 6. 修复 Velocity 插件元数据打包
`velocity-plugin.json`（annotationProcessor 生成）未进入 shadow jar 会导致 Velocity 无法识别插件。改为手动放入 `src/main/resources/` 并做 `${version}` 展开，确保打进产物。

### 7. 其它
- `floodgate` 依赖排除 `org.geysermc.geyser`（geyser-common 国内拿不到且代码未直接使用）；
- 保留 `adventure` 版本 force 统一，避免多依赖带来不兼容版本。

---

## 四、为什么这么做

| 决策 | 理由 |
|---|---|
| 依赖打包进本体 | 彻底消除启动期联网下载与校验，国内环境可稳定启动 |
| 平台裁剪到 Velocity | 匹配实际部署（Velocity 代理架构），缩小体积、减少冲突面 |
| PacketEvents 用官方 Modrinth 源 | Modrinth 国内可达，且是 packetevents 官方发布通道，版本可信 |
| 搭 `libs-local` 本地仓库 | jitpack 401 不可用，但依赖 jar 可从 Gradle 缓存/官方源取得后本地化，保证可复现构建 |
| 保留 relocate | 与 libby 一样隔离依赖命名空间，避免与后端/其它代理插件类冲突 |
| 显式补 `adventure-nbt` | clean jar 无 pom 丢传递依赖，补上避免运行期 `ClassNotFoundException` |

---

## 五、优缺点

### 优点
- ✅ **国内网络可正常启动**：零联网、无下载失败、无校验失败，这是本次改造的核心收益。
- ✅ **启动更快更稳**：免去每次启动的下载与哈希校验耗时，行为确定。
- ✅ **可复现构建**：依赖版本全部锁定在产物中，不受远端仓库状态影响。
- ✅ **更安全**：启动期无外部网络请求，规避供应链下载与中间人篡改风险（配合已锁定的 SHA-256 产物）。
- ✅ **无需服务器端额外缓存**：Libby 的 `libs/` 下载目录不再产生。

### 缺点
- ❌ **产物体积大**：~33 MB（原骨架仅数百 KB），但一次性成本、磁盘影响可忽略。
- ❌ **升级依赖需重新打包**：失去 Libby 的「改 `libby.json` 即热更新依赖」便利，依赖升级要重新走一遍构建流程。
- ❌ **平台受限**：仅 Velocity；BungeeCord / Paper 需另备对应打包版（仓库保留了 Paper 版产物）。
- ❌ **跨环境构建有前置条件**：构建依赖 `libs-local/` 与已备好的 packetevents clean jar，换机器需同步这些资源（或再次走下载/提取流程）。
- ❌ **维护成本转移**：Libby 原本自动处理的版本解析/冲突规避，现在由构建脚本的 relocate 与显式依赖声明承担，规则需随上游依赖变化同步维护。

---

## 六、构建与使用

```bash
# 构建（产出 Plugin/build/libs/LibreLoginNext-Velocity.jar）
./gradlew :Plugin:shadowJar

# 部署
# 将 jar 放入 Velocity 的 plugins/ 目录，重启代理
# 首次启动自动生成 plugins/libreloginnext/config.conf 与 messages.conf
```

产物校验：
- `LibreLoginNext-Velocity.jar`（33 MB）
- SHA-256：`fb95bde81d4f4001d1d05bcaa3748bc32bae039edeaf082d0d1319996492ce1c`

---

## 七、验证结果（真实环境）

在 Velocity 3.5.0-SNAPSHOT-609 上冒烟测试通过：

```
[packetevents]: Loaded packetevents v2.13.0 for libreloginnext
Loaded plugin libreloginnext 0.25.3 by miguvt, kyngs
[libreloginnext]: No old plugin folders found for migration.
[libreloginnext]: Loading messages...
[libreloginnext]: Loading configuration...
```

- 插件加载、启用、生成配置正常，**ERROR 计数 0**；
- 插件数据目录**无 `libs/` 下载目录**、无 `Loading libraries...` 日志，确认零运行时下载。

---

## 八、已知限制与后续

1. **版本上限依赖外部组件**：登录 limbo（NanoLimbo）的 MC 版本支持取决于 NanoLimbo 自身版本，与本打包版无直接关系（当前用户环境已将 NanoLimbo 升级到支持 26.2 的 1.13.0）。
2. **Geyser/Floodgate**：floodgate 依赖已排除 geyser-common，基岩版（Floodgate）集成未验证，如需请另行评估。
3. **上游同步**：后续如需跟上上游新版本，需重复「下载依赖 → 提取 clean jar → 更新本地仓库」流程，建议将 `libs-local/` 与 `.deps/` 一并纳入版本管理。
