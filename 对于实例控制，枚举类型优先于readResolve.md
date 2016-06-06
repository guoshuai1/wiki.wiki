如果依赖readResolve进行实例控制，带有对象引用类型的所有实例域都必须声明为transient。如果Singleton包含一个非transient的对象引用域，这个域的内容就可以在Singleton的readResolve方法之前被反序列化。当对象引用域的内容被反序列化时，它就允许一个精心制作的流“盗用”指向最初被反序列化的Singletion的引用。
代码如下：
```java
package EffectiveJava.SerializableLearn;

import java.io.Serializable;
import java.util.Arrays;

/**
 * Created by guoshuai1 on 2016/6/6.
 */
public class Elvis implements Serializable {
    public static final  Elvis INSTANCE = new Elvis();
    private Elvis(){}

    private String[] favoriteSongs = {"aaa","bbb"};//通过声明为transient可以修正这个问题

    public void printFavorites(){
        System.out.println(Arrays.toString(favoriteSongs));
    }

    private Object readResolve(){
        return INSTANCE;
    }

}
package EffectiveJava.SerializableLearn;

import java.io.Serializable;

/**
 * Created by guoshuai1 on 2016/6/6.
 */
public class ElvisStealer implements Serializable {

    static Elvis impersonator;

    private Elvis payload;


    private Object readResolve(){
        //save a refernce to the "unResolved" Elvis instance
        impersonator = payload;

        return new String[]{"A Fool Such as I"};
    }

    private static final long serialVersionUID =0;

}
package EffectiveJava.SerializableLearn;

import java.io.ByteArrayInputStream;
import java.io.InputStream;
import java.io.ObjectInputStream;

/**
 * Created by guoshuai1 on 2016/6/6.
 */
public class ElvisImpersonator {

    private static final byte[] serializedForm = new byte[] {
            (byte)0xac, (byte)0xed, 0x00, 0x05, 0x73, 0x72, 0x00, 0x05,
            0x45, 0x6c, 0x76, 0x69, 0x73, (byte)0x84, (byte)0xe6,
            (byte)0x93, 0x33, (byte)0xc3, (byte)0xf4, (byte)0x8b,
            0x32, 0x02, 0x00, 0x01, 0x4c, 0x00, 0x0d, 0x66, 0x61, 0x76,
            0x6f, 0x72, 0x69, 0x74, 0x65, 0x53, 0x6f, 0x6e, 0x67, 0x73,
            0x74, 0x00, 0x12, 0x4c, 0x6a, 0x61, 0x76, 0x61, 0x2f, 0x6c,
            0x61, 0x6e, 0x67, 0x2f, 0x4f, 0x62, 0x6a, 0x65, 0x63, 0x74,
            0x3b, 0x78, 0x70, 0x73, 0x72, 0x00, 0x0c, 0x45, 0x6c, 0x76,
            0x69, 0x73, 0x53, 0x74, 0x65, 0x61, 0x6c, 0x65, 0x72, 0x00,
            0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x02, 0x00, 0x01,
            0x4c, 0x00, 0x07, 0x70, 0x61, 0x79, 0x6c, 0x6f, 0x61, 0x64,
            0x74, 0x00, 0x07, 0x4c, 0x45, 0x6c, 0x76, 0x69, 0x73, 0x3b,
            0x78, 0x70, 0x71, 0x00, 0x7e, 0x00, 0x02
    };

    public static void main(String[] args) {
        Elvis elvis = (Elvis) deserialize(serializedForm);
        Elvis impersonator = ElvisStealer.impersonator;
        elvis.printFavorites();
        impersonator.printFavorites();
    }

    private static Object deserialize(byte[] sf) {
        try {
            InputStream is = new ByteArrayInputStream(sf);
            ObjectInputStream ois = new ObjectInputStream(is);
            return ois.readObject();
        } catch (Exception e) {
            throw new IllegalArgumentException(e);
        }
    }
}
````
可能由于serializedForm 不对，没有复现书中所描述的结果，
按照书中所说，impersonator.printFavorites();会输出新的值"A Fool Such as I" ,证明创建了两个不同的实例。

通过将favorites域声明为transient，可以修正这个问题，但是最好把Elvis做成是一个单元素的枚举类型（见第3条）进行修正。从历史上看，readResolve方法被用于所有可序列化的实例控制的类。自从Java 1.5发行版本以来，它就不再是在可序列化的类中维持实例控制的最佳方法了。就如ElvisStealer攻击所示范的，这种方法很脆弱，需要万分谨慎。

如果反过来，你将一个可序列化的实例受控的类编写成枚举，就可以绝对保证除了所声明的常量之外，不会有别的实例。JVM对此提供了保障，这一点你可以确信无疑。从你这方面来讲，并不需要特别注意什么。以下是把Elvis写成枚举的例子：

```java
// Enum singleton - the preferred approach
public enum Elvis {
INSTANCE;
private String[] favoriteSongs =
{ "Hound Dog", "Heartbreak Hotel" };
public void printFavorites() {
System.out.println(Arrays.toString(favoriteSongs));
}
}

````

总而言之，你应该尽可能地使用枚举类型来实施实例控制的约束条件。如果做不到，同时又需要一个既可序列化又是实例受控的类，就必须提供一个readResolver方法，并确保该类的所有实例域都为基本类型，或者是瞬时的。
