# 使用ButterKnife

## 简介
> Bind Android views and callbacks to fields and methods.

## 使用步骤
在project-level的`build.gradle`中添加：
``` java
buildscript {
  repositories {
    mavenCentral()
   }
  dependencies {
    classpath 'com.neenbedankt.gradle.plugins:android-apt:1.8'
  }
}
```

在module-level的`build.gradle`中添加：
``` java
apply plugin: 'android-apt'

android {
  ...
}

dependencies {
  compile 'com.jakewharton:butterknife:8.2.1'
  apt 'com.jakewharton:butterknife-compiler:8.2.1'
}
```

## 注意事项
（在使用`V8.2.1`这个版本的时候出现的问题）
如果你的module引用的lib中使用了`butterknife`，如果你想要在module中也使用`butterknife`，那么在module-level的`build.gradle`中需要再次引入`butterknife`插件，否则会出现初始化不成功的问题（可以正确引用，但是不生效，具体原因待分析）；（也就是说，libs继承关系对`butterknife`无效）

## 小技巧
使用Android Studio的插件[ButterKnifeZelezny](https://github.com/avast/android-butterknife-zelezny)，可以快速自动生成代码；

## 链接
- https://github.com/JakeWharton/butterknife