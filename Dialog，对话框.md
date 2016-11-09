[toc]


弹出系统级别对话框
=================

### 添加权限
``` xml
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
```

### 设置对话框的window类型
``` java
// ...
alertDialog.getWindow().setType(WindowManager.LayoutParams.TYPE_SYSTEM_ALERT);
alertDialog.show();
```

### 参考资料
- 《第一行代码》第五章，p210