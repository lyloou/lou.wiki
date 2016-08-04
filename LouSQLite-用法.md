## 使用方法

// 初始化
```
LouSQLite.init(mContext, MyCallBack.getInstance());
Phrase phrase = new Phrase("青青子衿，悠悠我心");
```

// 插入一个数据到数据库
```
LouSQLite.insert(MyCallBack.TABLE_PHRASE, phrase);
```

// 插入一组数据
```
List<Phrase> lists =  Arrays.asList(
        new Phrase("窈窕淑女，君子好逑"),
        new Phrase("海上生明月，天涯共此时"),
        new Phrase("青青子衿，悠悠我心"),
        new Phrase("人生若只如初见")
);
LouSQLite.insert(MyCallBack.TABLE_PHRASE, lists);
```

// 更新到数据库
```
LouSQLite.update(MyCallBack.TABLE_PHRASE, phrase, MyCallBack.KEY_PHRASE_ID + "=?", new String[]{phrase.getId()});
```

//  查找
```
List<Phrase> lists = LouSQLite.query(MyCallBack.TABLE_PHRASE, "select * from " + MyCallBack.TABLE_PHRASE, null);
```

// 从数据库中删除
```
LouSQLite.delete(MyCallBack.TABLE_PHRASE, MyCallBack.KEY_PHRASE_ID + "=?", new String[]{phrase.getId()});
```
