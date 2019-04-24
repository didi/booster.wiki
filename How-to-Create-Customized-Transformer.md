## Implementing Transformer SPI

Booster provides both [Binary Transformer](../tree/master/booster-transform-spi) and [ASM-based Transformer](../tree/master/booster-transform-asm), the following sample code shows how to create an instance of transformer for bytecode manipulation.

### MyTransformer.kt

```kotlin
@AutoService(ClassTransformer::class)
class MyTransformer : ClassTransformer {

    override fun transform(context: TransformContext, klass: ClassNode): ClassNode {
        // Do whatever you want
        return klass
    }

}
```

### Configuring

Typically, there are two approaches to apply customized tasks:

- Applying with buildSrc

  Just simply put the classes above into `${rootProject}/buildSrc/src`.

- Applying as standalone module

  For this approach, a standalone gradle module have to be created, and then, add this module into buildscript classpath:
  ```groovy
  buildscript {
      ......
      dependencies {
          classpath "com.didiglobal.booster:booster-gradle-plugin:$booster_version"
          classpath "<standalone-group-id>:<standalone-artifact-id>:<standalone-version>"
          ......
      }
  }
  ```
