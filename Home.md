Integer x = 1 、Integer.valueOf(1) 、 new Integer(1) 三者的区别：

Integer x = 1 ：在自动装箱时会调用valueOf()方法，在缓存中寻找是否存在1值；
new Integer(1)：生成新对象；
Integer.valueOf(1)：在缓存中寻找是否存在1值；