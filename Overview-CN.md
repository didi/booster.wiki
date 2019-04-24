Booster 主要由 Transformer 和 Task 组成，Transformer 主要用于对字节码进行扫描或修改（取决于 Transformer 的功能），Task 主要用于构建过程中的资源处理，为了满足特异的优化需求，Booster 提供了 [Transformer SPI](../tree/master/booster-transform-spi) and [VariantProcessor SPI](../tree/master/booster-task-spi) 允许开发者进行定制，以下是 Booster 的整体框架：

![Booster Architecture](https://github.com/didichuxing/booster/raw/master/assets/booster-architecture.png)

## 内置 Transformers

- [booster-transform-bugfix-toast](../tree/master/booster-transform-bugfix-toast)

    用于修复 Android 7.1.1 (N MR1) 中 Toast 导致的系统错误

- [booster-transform-lint](../tree/master/booster-transform-lint)

    用于检测潜在的性能问题

- [booster-transform-shrink](../tree/master/booster-transform-shrink)

    用于清除 class 文件中的常量（如：BuildConfig.class、R$id.class、R$layout.class 等）

- [booster-transform-usage](../tree/master/booster-transform-usage)

    用于扫描特定 API 的使用情况

## 内置 Tasks

- [booster-task-artifact](../tree/master/booster-task-artifact)

    提供显示 artifact 的 task

- [booster-task-dependency](../tree/master/booster-task-dependency)

    提供显示所有依赖项的标识符及文件路径的 task

- [booster-task-permission](../tree/master/booster-task-permission)

    提供显示所有依赖项使用的 Android 权限

