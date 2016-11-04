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
如果想要在lib/app中使用Butterknife库，则需要在当前module的build.gradle中添加compile信息;
如果你在lib库的build.gradle中引用了Butterknife的compile信息，然后想要在app中直接使用Butterknife，这样的结果是注解失败；（即：loulib中的butterknife不能直接在loudemo中使用，在loudemo中须再次引入到build.gradle中）；

## 小技巧
使用Android Studio的插件[ButterKnifeZelezny](https://github.com/avast/android-butterknife-zelezny)，可以快速自动生成代码；

## 链接
- https://github.com/JakeWharton/butterknife