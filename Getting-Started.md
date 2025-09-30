# Getting Started

To start using CoreLib in your mod add the following to your build script (`build.gradle`):

## Repositories

```gradle
repositories {
    maven {
        url "https://maven.scsupercraft.dev"
    }
}
```

## Dependencies

### Fabric

```gradle
dependencies {
    modCompileOnlyApi "dev.scsupercraft.mc.libraries.corelib:corelib-common-${minecraft_version}:${corelib_version}"
    modRuntimeOnly "dev.scsupercraft.mc.libraries.corelib:corelib-fabric-${minecraft_version}:${corelib_version}"
}
```

### Neoforge

```gradle
dependencies {
    compileOnlyApi "dev.scsupercraft.mc.libraries.corelib:corelib-common-${minecraft_version}:${corelib_version}"
    runtimeOnly "dev.scsupercraft.mc.libraries.corelib:corelib-neoforge-${minecraft_version}:${corelib_version}"
}
```

## Choose a Version

For a list of available versions, see [CurseForge](https://minecraft.curseforge.com/projects/corelib/files).

In your `gradle.properties` file add the following:

```properties
corelib_version = 1.0.1
```
