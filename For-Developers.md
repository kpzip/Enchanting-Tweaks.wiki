# Make Your Mod Compatible

Some parts of this tutorial will require you to have Enchanting Tweaks installed as an optional dependency.
This is not a tutorial on how to setup and use optional dependencies. If you do not know how to do that, I recommend you start [here](https://gist.github.com/BoogieMonster1O1/3a4f427aa553b8751ca4e349cc160d96).

## Adding enchantments

If you mod adds enchantments to the game, then most of the work is done for you!
However there are a few things you may need to do depending on what type of enchantment you have added:

### Adding a description for your enchantment

Adding a description for your enchantment is very simple. Just add an entry in your [language file](https://fabricmc.net/wiki/tutorial:lang) (likely `en_us.json`)<br>for `enchantment.descriptions.<your modid>:<your enchantment id>.line1`.<br>If you would like your description to have multiple lines, simply add another entry in your language file, but change `line1` to `line2` etc. Enchanting Tweaks supports up to 10 lines. It is advised that you use meaningful color coding in your descriptions by using the `§` symbol followed by a [color code](https://htmlcolorcodes.com/minecraft-color-codes/).

**Example:**

```json
{
  "_comment": "Other translation Keys Here",
  "enchantment.descriptions.example_mod:example_enchantment.line1": "§8-Enchantment Description Line 1",
  "enchantment.descriptions.example_mod:example_enchantment.line2": "§8-Enchantment Description Line 2"
}
```

### Adding a custom applicability tooltip element for your enchantment

Adding a custom applicability tag for your enchantment requires that you have Enchanting Tweaks as an optional dependency.<br><br>
The applicability tooltip element on an enchanted item is designed to tell the player what items said enchantment can be applied to. If your enchantment applies in the same way vanilla enchantments do, (i.e. you don't override the `isAcceptableItem` method in your enchantment's class) then you do not need to do anything, as Enchanting Tweaks will apply the correct tooltip automatically.

However, if your mod adds an enchantment that can only be applied to a custom item, or an enchantment that can only be applied to a custom set of items, you will need to to do a little work to make it show up properly.
1. First, In your custom enchantment's class, implement the `CustomApplicabilityTooltipProvider` interface.
2. Secondly, Override the `getApplicabilityTooltipTranslationKey` method. You will want to return a translation key that decribes what set of items your enchantment is applicable to.
3. Lastly add an entry for said translation key in your language file. Make sure to append `.line1` to the end of translation key inside the language file. You an add more lines by adding more translation keys with `.line2`, `.line3` etc. at the end. Enchanting Tweaks supports up to 10 lines.

**Example:**

Enchantment Java File:
```java
public class ExampleEnchantment extends Enchantment implements CustomApplicabilityTooltipProvider {
    
    /*
     *Other Code Here
     */
    
    //How you might have implemented this function
    @Override
    public boolean isAcceptableItem(ItemStack stack) {
        if (stack.getItem() instanceof ExampleItem1 || stack.getItem() instanceof ExampleItem2/*etc...*/) {
            return true;
        }
        return false;
    }
    
    //It is best practice to use the prefix so that all translation keys will be similar
    @Override
    public String getApplicabilityTooltipTranslationKey() {
        return CustomApplicabilityTooltipProvider.TRANSLATION_KEY_PREFIX + ".example_items";
    }
}
```
Language File:
```json
{
  "_comment": "Other translation Keys Here",
  "enchantment.descriptions.applicable.example_items.line1": "§8-Example Item 1",
  "enchantment.descriptions.applicable.example_items.line2": "§8-Example Item 2"
}
```

## Adding Custom Anvils/Enchanting Tables/etc.

Adding support for enchanting tweaks in custom Anvils and Custom Enchanting Tables requires that you have Enchanting Tweaks as an optional dependency.<br><br>
Adding support for custom blocks that handle enchantments is very simple. Make sure that instead of calling `enchantment.getMaxLevel()` call `EnchantmentTweaksHelper.getEnchantmentMaxLevel(enchatnment)` This should allow your mod to get the proper maximum level set in the Enchanting Tweaks config. Support for exclusive/non exclusive enchantments should work automatically, just make sure that to check for exclusivity you call `enchantment.canCombine(otherEnchantment)` and not `enchantment.canAccept(otherEnchantment)`.