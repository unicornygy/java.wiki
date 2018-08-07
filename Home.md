Integer x = 1 、Integer.valueOf(1) 、 new Integer(1) 三者的区别：

Integer x = 1 ：在自动装箱时会调用valueOf()方法，在缓存中寻找是否存在1值；
new Integer(1)：生成新对象；
Integer.valueOf(1)：在缓存中寻找是否存在1值；

# 2018/8/7
# asyn4j
在编写异步处理消息机制时，使用了这个包，达到了效果，但是在数据量很大的时候貌似出现了问题（等待详细的日志内容）；
https://blog.csdn.net/qq_34120041/article/details/53582832
https://github.com/xiaochunping/asyn4j（具体可见）
