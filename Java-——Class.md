# 解读Class类
* enum是一种类，annotation是一种接口（An enum is a kind of class and an annotation is a kind of interface）
* 每个数组都是一个类，可以通过反射得到一个对象
* 原始的Java类型boolean,byte,char,short,int,long,float,double和关键字都可以表示为一个Class对象。
* Class没有公共的构造函数，而是通过调用类加载器中defineClass方法，在类加载的时候通过虚拟机（VM）自动构造Class对象。

