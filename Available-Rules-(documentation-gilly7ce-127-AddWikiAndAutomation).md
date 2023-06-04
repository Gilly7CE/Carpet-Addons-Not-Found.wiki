
Welcome to Gradle 8.1.1!

Here are the highlights of this release:
 - Stable configuration cache
 - Experimental Kotlin DSL assignment syntax
 - Building with Java 20

For more details see https://docs.gradle.org/8.1.1/release-notes.html

Starting a Gradle Daemon (subsequent builds will be faster)

> Configure project :
Fabric Loom: 1.2.7
:remapping 1 mods from modImplementation (java-api)

> Task :compileJava

> Task :processResources
> Task :classes
> Task :generateDLIConfig
> Task :generateLog4jConfig
> Task :generateRemapClasspath
> Task :configureLaunch

> Task :runServer
[34m[15:06:36][m [32m[main/INFO][m [36m(FabricLoader/GameProvider)[m [0mLoading Minecraft 1.19.4 with Fabric Loader 0.14.19
[m[34m[15:06:36][m [32m[main/INFO][m [36m(FabricLoader)[m [0mLoading 5 mods:
	- carpet 1.4.101+v230319
	- carpet-addons-not-found 1.2.0
	- fabricloader 0.14.19
	- java 17
	- minecraft 1.19.4
[m[34m[15:06:37][m [32m[main/INFO][m [36m(FabricLoader/Mixin)[m [0mSpongePowered MIXIN Subsystem Version=0.8.5 Source=file:/home/runner/.gradle/caches/modules-2/files-2.1/net.fabricmc/sponge-mixin/0.12.4+mixin.0.8.5/e13b4069fe3555969811d4474f78576c707bbe1c/sponge-mixin-0.12.4+mixin.0.8.5.jar Service=Knot/Fabric Env=SERVER
[m[34m[15:06:37][m [32m[main/INFO][m [36m(FabricLoader/Mixin)[m [0mLoaded Fabric development mappings for mixin remapper!
[m[34m[15:06:37][m [32m[main/INFO][m [36m(FabricLoader/Mixin)[m [0mCompatibility level set to JAVA_17
[m[34m[15:06:45][m [32m[main/INFO][m [36m(Carpet Addons Not Found Rule Printer)[m [0mStarting in rule dump mode...
[m[34m[15:06:45][m [31m[main/ERROR][m [36m(Minecraft)[m [31mFailed to start the minecraft server
[m java.lang.RuntimeException: Could not execute entrypoint stage 'server' due to errors, provided by 'carpet-addons-not-found'!
	at net.fabricmc.loader.impl.entrypoint.EntrypointUtils.lambda$invoke0$0(EntrypointUtils.java:51) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.util.ExceptionUtil.gatherExceptions(ExceptionUtil.java:33) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.entrypoint.EntrypointUtils.invoke0(EntrypointUtils.java:49) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.entrypoint.EntrypointUtils.invoke(EntrypointUtils.java:35) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.game.minecraft.Hooks.startServer(Hooks.java:63) ~[fabric-loader-0.14.19.jar:?]
	at net.minecraft.server.Main.main(Main.java:112) ~[minecraft-merged-project-root-1.19.4-net.fabricmc.yarn.1_19_4.1.19.4+build.2-v2.jar:?]
	at net.fabricmc.loader.impl.game.minecraft.MinecraftGameProvider.launch(MinecraftGameProvider.java:462) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.launch.knot.Knot.launch(Knot.java:74) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.launch.knot.KnotServer.main(KnotServer.java:23) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.devlaunchinjector.Main.main(Main.java:86) ~[dev-launch-injector-0.2.1+build.8.jar:?]
Caused by: java.lang.NullPointerException: No language key provided for carpet-addons-not-found.rule.alwaysPickFlowersFromPots.desc
	at java.util.Objects.requireNonNull(Objects.java:235) ~[?:?]
	at carpet.settings.ParsedRule.<init>(ParsedRule.java:252) ~[fabric-carpet-1.19.4-1.4.101+v230319.jar:?]
	at carpet.settings.ParsedRule.of(ParsedRule.java:161) ~[fabric-carpet-1.19.4-1.4.101+v230319.jar:?]
	at carpet.api.settings.SettingsManager.parseSettingsClass(SettingsManager.java:211) ~[fabric-carpet-1.19.4-1.4.101+v230319.jar:?]
	at carpetaddonsnotfound.wiki.CarpetRulePrinter.dumpRulesToOutput(CarpetRulePrinter.java:47) ~[main/:?]
	at carpetaddonsnotfound.wiki.CarpetRulePrinter.onInitializeServer(CarpetRulePrinter.java:33) ~[main/:?]
	at net.fabricmc.loader.impl.entrypoint.EntrypointUtils.invoke0(EntrypointUtils.java:47) ~[fabric-loader-0.14.19.jar:?]
	... 7 more

BUILD SUCCESSFUL in 36s
6 actionable tasks: 6 executed
