UC already supports several economy plugins, but if you're a developer and you'd like to add support for UC in your own economy plugin, here's how to do it.

# Depending on UC

## Gradle

```groovy
repositories {
    maven { url = 'https://jitpack.io/' }
}

dependencies {
    // If you need any of UC's APIs that use adventure, you'll need to depend on the shaded jar.
    compileOnly ('com.github.UltraCosmetics:UltraCosmetics:3.7-RELEASE') {
        attributes {
            attribute(Bundling.BUNDLING_ATTRIBUTE, getObjects().named(Bundling, Bundling.SHADOWED))
        }
    }
    // If you're only depending on UC for the economy API, you can use a regular dependency
    compileOnly ('com.github.UltraCosmetics:UltraCosmetics:3.7-RELEASE')
}
```

## Maven
```
<repositories>
    <!-- Add the JitPack repository -->
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <!-- If you need any of UC's APIs that use adventure, you'll need to depend on the shaded jar. -->
    <dependency>
        <groupId>com.github.UltraCosmetics</groupId>
        <artifactId>UltraCosmetics</artifactId>
        <version>3.7-RELEASE</version>
        <classifier>shadow</classifier>
        <scope>provided</scope>
    </dependency>
    
    <!-- If you're only depending on UC for the economy API, you can use a regular dependency. -->
    <dependency>
        <groupId>com.github.UltraCosmetics</groupId>
        <artifactId>UltraCosmetics</artifactId>
        <version>3.7-RELEASE</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

# Implementing `EconomyHook`

Create a class that implements UC's interface `EconomyHook`, and implement the three methods: `withdraw`, `deposit`, and `getName`. For `withdraw`, you should call the function given in the `onSuccess` parameter if the transaction was successful, or call the function given in the `onFailure` parameter if there are any problems (such as if the player doesn't have enough money to complete the transaction.) The `getName` function should simply return the name of your economy plugin as listed in its `plugin.yml`, with a colon and the name of the currency appended to it if applicable to your plugin.

## Example (async)

If your plugin supports async transactions, take a look at the [Treasury](https://github.com/UltraCosmetics/UltraCosmetics/blob/master/core/src/main/java/be/isach/ultracosmetics/economy/TreasuryHook.java) hook for an example of how to implement it.

## Example (sync)

Async transactions are preferred, but if your plugin doesn't support them, see the [Vault](https://github.com/UltraCosmetics/UltraCosmetics/blob/master/core/src/main/java/be/isach/ultracosmetics/economy/VaultHook.java) hook for what an implementation might look like.

# Registering your hook

Next, UC needs to be made aware of your hook. You'll need to provide a function that will create your economy hook, with a signature like this:

```java
EconomyHook create(UltraCosmetics ultraCosmetics, String currency);
```

You might do that in a lambda, constructor, or static method. Then, pass that function to UC's economy handler:

```java
UltraCosmeticsData.get().getPlugin().getEconomyHandler().addHook(yourMethod);
```

Finally, ensure the `Economy` option in UC's `config.yml` is set to the name of your plugin, as it appears in your plugin's `plugin.yml`. That's it!