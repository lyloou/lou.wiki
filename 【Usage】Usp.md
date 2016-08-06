``` java
//: TestUsp.java

String KEY_FIRST = "FIRST";

// get value before change
int first = Usp.init(mContext).getInt(KEY_FIRST, 22);
Ulog.d("Before First:" + first);

// change first
Usp.init(mContext).putInt(KEY_FIRST, 101).commit();

// get value after change
int changeFirst = Usp.init(mContext).getInt(KEY_FIRST, 23);
Ulog.d("After First:" + changeFirst);

//~ result is:
// first time you get: 22 and 101; 
// second time you get: 101 and 101;
```