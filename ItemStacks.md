Scafall distinguishes between **ItemStack** (mutable) and **ItemStackSnapshot** (immutable) that are both a **ItemStackLike**.

## ItemStack
ItemStacks are mutable and data components on the ItemStack can be fetched, set, and removed.
> operations: `set`, `get`, `remove`
#### Create an immutable copy
```kotlin
val immutableStack = snapshot.snapshot()
```

## ItemStackSnapshot
ItemStackSnapshots are immutable, meaning no changes can be applied. Neither a `set` nor `remove` function exists.  
> operations: `get`
#### Create a mutable copy
```kotlin
val mutableStack = snapshot.createStack()
```

# Data Components
The API is very similar to the vanilla Data Component system. In fact, it tries to mirror the vanilla structure of data components as best as possible.  
Since it is cross-platform, the provided data is converted and applied to the ItemStacks on their native platform (or fallback to Minecraft itself).  
> [!note]
> When you get the data from a **ItemStackLike** (mutable/immutable) then changes to that data are not reflected on the **ItemStackLike**.  
> For changes to be applied, the data needs to be set to the **ItemStack** again.

#### Creating an ItemStack
```kotlin
import com.wolfyscript.scafall.wrappers.world.items.ItemStack
import com.wolfyscript.scafall.identifier.Key

val stack = ItemStack.of(Key.key(Key.MINECRAFT_NAMESPACE, "stick"))
```

#### Applying data
```kotlin
import com.wolfyscript.scafall.data.ItemStackDataKeys

// Specify a custom name for the item using the MiniMessage extension function
stack.set(ItemStackDataKeys.CUSTOM_NAME, "<purple><b>Special Stick".deserialize())
```

#### Removing data
```kotlin
import com.wolfyscript.scafall.data.ItemStackDataKeys

stack.remove(ItemStackDataKeys.CUSTOM_NAME)
```

#### Getting data
> [!note]
> The data returned is always **Nullable**. It's non-null when that data is present, otherwise null.  
> This is the same for all data components, including simple numbers, so no default values (e.g. Int? instead of Int).

```kotlin
import com.wolfyscript.scafall.data.ItemStackDataKeys
import net.kyori.adventure.text.Component

val data: Component? = stack.get(ItemStackDataKeys.CUSTOM_NAME)
```