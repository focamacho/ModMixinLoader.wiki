```json
{
  "required": false,
  "package": "com.mixinexample.your.mixin.package",
  "refmap": "mixins.mixinexample.refmap.json",
  "target": "@env(DEFAULT)",
  "minVersion": "0.8",
  "compatibilityLevel": "JAVA_8",
  "mods": [
    "requiredModIdHere",
    "anotherRequiredMod",
    "thaumcraft"
  ],
  "mixins": [
    "YourMixinClass",
    "ThaumcraftContainerMixin"
  ]
}
```