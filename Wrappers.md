# Wrappers
Wrappers in scafall are kept very simple on purpose. It allows scafall to provide a platform independent API and move quickly on Minecraft updates.   

When having to modify the wrappers value, the platform specific APIs or the Minecraft internals should be used instead.  
For that, the wrappers can be unwrapped to your specific platform you are working on.    

So for example, in a modding scenario with access to `net.minecraft` you would unwrap it to the Minecraft object, modify it, and wrap it again when necessary.

## Minecraft Wrapper
This one is included in the base API.  
```kotlin
// Get wrapper util
val wrapper = ScafallProvider.get().minecraftWrapper

// wrap an ItemStack
wrapper.wrapMCStack(minecraftItemStack)
// or
minecraftItemStack.wrap()
```

## Spigot Wrapper
On Spigot, you can decide if you want to unwrap it to the Spigot representation or the Minecraft one if you are using NMS. 

> [!important]
> Spigot wrapping requires an additional api extension `com.wolfyscript.scafall.spigot:spigot-api`
> ```kotlin
> dependencies {
>   implementation("com.wolfyscript.scafall.spigot:spigot-api:<same_version_as_api>")
> }
> ```
This then allows you to get the spigot specific wrapper.
```kotlin
var wrapper = ScafallProvider.get().spigotWrapper

// wrap Spigot ItemStack
wrapper.wrapItemStack(spigotItemStack)
// or
spigotItemStack.wrap()

```

