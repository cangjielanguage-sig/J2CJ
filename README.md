# J2CJ: Java To CangJie translator

J2CJ 是一个基于AST转换的 Java 到 Cangjie 源码转换工具，期望对 Java 生态做到尽可能兼容，减轻从 Java 迁移到 Cangjie 的开发者的工作量，提高代码迁移效率。

需要注意的是，为了确保最终代码生成质量，转换结果需要人工介入和检查，请人工确保程序运行结果符合预期。

## 设计目标

 - **易用性：** 支持 Intellij IDEA 插件，一键式转换，方便易用
 - **准确性：** 基于 AST 语义转换，保证转换前后语义一致性与代码正确性
 - **易扩展：** 支持自定义 API 映射，方便开发者自由选择转换目标

## 最新版本

从 [这里](https://gitcode.com/Cangjie-SIG/j2cj/releases) 获取最新和历史版本

J2CJ 的最新版本是 `1.6.1`，包含如下特性：

 - 为 IntelliJ IDEA 插件引入高级选项
 - 修复 CJMAP 生成
 - 修复内部类中 final 变量的用法
 - 检测Android翻译并使用Android的映射。
 - 为 android.text.TextUtils、android.content.SharedPreferences、android.util.Pair、android.util.ArrayMap、android.util.ArraySet、android.util.LongSparseArray、android.util.SparseArray、android.util.SparseBooleanArray、android.util.SparseIntArray、android.util.SparseLongArray、android.database.sqlite.SQLiteDatabase、android.database.Cursor 添加默认映射

## 使用说明

推荐使用 IDE 插件，J2CJ 的 IDE 插件从 [这里](https://gitcode.com/Cangjie-SIG/j2cj/releases/download/1.6.1-0.53/j2cj-plugin-0.0.7.zip) 下载

J2CJ IDE 插件支持 Intellij IDEA 和 Android Studio

**使用方式：**
1. File -> Settings -> Pluggins -> Install plugin from disk，选择 J2CJ 插件，例如 `j2cj-plugin-x.y.z.zip`，安装成功
2. Tools ‑> Convert Project to Cangjie
![image.png](https://raw.gitcode.com/user-images/assets/4665900/86470fac-0b18-4c03-858b-748eb292dde7/image.png 'image.png')
3. 输入生成结果的存放路径，点击 `Convert` 即可

## 自定义 API 映射

`cjmap` 是 J2CJ 的一个重要功能，除了进行 Java 语法语义本身的转换之外，对 Java API，尤其是大量的三方库的 API 自定义映射是现实中更重要的课题

开发者可以参考 [开发文档](https://gitcode.com/Cangjie-SIG/j2cj/releases/download/1.6.1-0.53/j2cj-user-guide-zh.pdf) 中的章节 【5  映射】来了解 `cjmap` 的功能

## 注意事项

请仔细阅读 [开发文档](https://gitcode.com/Cangjie-SIG/j2cj/releases/download/1.6.1-0.53/j2cj-user-guide-zh.pdf)，其中章节【7 J2CJ 不支持的 Java 特性】有详细列举转换过程中可能会出现的问题，开发者请根据该章节中的提示来对转换失败的代码进行修改

