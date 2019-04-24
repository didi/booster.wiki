Booster consists chiefly of transformers and tasks, transformers are used for byte code scanning or manipulation (depends on the transformer's functionalities), tasks are used for artifact processing, to satisfy specialized optimization requirements, Booster provides [Transformer SPI](../tree/master/booster-transform-spi) and [VariantProcessor SPI](../tree/master/booster-task-spi) for developers to support customization.

The following figure shows the architecture of Booster:

![Booster Architecture](https://github.com/didichuxing/booster/raw/master/assets/booster-architecture.png)

## Built-in Transformers

- [booster-transform-bugfix-toast](../tree/master/booster-transform-bugfix-toast)

    Used to fix system bug caused by Toast on Android 7.1.1 (N MR1)

- [booster-transform-lint](../tree/master/booster-transform-lint)

    Used for potential performance issue detecting

- [booster-transform-shrink](../tree/master/booster-transform-shrink)

    Used for constants shrinking in class file

- [booster-transform-usage](../tree/master/booster-transform-usage)

    Used for API usage searching

## Built-in Tasks

- [booster-task-artifact](../tree/master/booster-task-artifact)

    Provides tasks show all artifacts

- [booster-task-dependency](../tree/master/booster-task-dependency)

    Provides tasks to show the module identifier and file path of each dependency

- [booster-task-permission](../tree/master/booster-task-permission)

    Provides tasks to show Android permission usage of each dependency

