## 谨慎地实现Serializable 接口
当一个父类实现Serializable接口后，他的子类都将自动的实现序列化。
父类没有实现Serializable（父类设计只是用来被继承，不能强迫所有子类自动序列化），子类序列化。
需要：父类中提供一个无参构造器，子类要负责序列化（反序列化）父类的域。

***

```java
package EffectiveJava.SerializableLearn;

import java.util.concurrent.atomic.AtomicReference;

/**
 * Created by guoshuai1 on 2016/6/6.
 */
public abstract class AbstractFoo {
    private int x, y;

    private enum State {NEW, INITALIZING, INITALIZED}

    private final AtomicReference<State> init = new AtomicReference<State>(State.NEW);

    public AbstractFoo(int x, int y) {
        initialize(x, y);
    }

    protected AbstractFoo() {
    }

    protected final void initialize(int x, int y) {
        if (!init.compareAndSet(State.NEW, State.INITALIZING)) {
            throw new IllegalStateException("");
        }
        this.x = x;
        this.y = y;
        this.init.set(State.INITALIZED);
    }

    protected final int getX() {
        checkInit();
        return x;
    }


    protected final int getY() {
        checkInit();
        return y;
    }


    private void checkInit() {
        if (State.INITALIZED != init.get()) {
            throw new IllegalStateException("");
        }
    }

}

package EffectiveJava.SerializableLearn;

import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

/**
 * Created by guoshuai1 on 2016/6/6.
 */
public class Foo extends AbstractFoo implements Serializable {

    public static final long serialVersionUID = 12312L;

    private void readObject(ObjectInputStream s) throws IOException, ClassNotFoundException {
        s.defaultReadObject();//先反序列化对象 就算对象中所有与都是transient,也建议写，以免以后增加非transient的实例域，保持兼容性
        int x = s.readInt();//再反序列化父类的域 
        int y = s.readInt();//再反序列化父类的域 
        initialize(x,y);
    }
    private void writeObject(ObjectOutputStream s) throws IOException {
        s.defaultWriteObject();//先序列化对象 
        s.writeInt(getX());//再序列化父类的域 
        s.writeInt(getY());//再序列化父类的域 
    }

    public Foo(int x, int y) {
        super(x, y);
    }
    public String toString(){
        return getX()+","+getY()+","+z;
    }
}

package EffectiveJava.SerializableLearn;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;

/**
 * Created by guoshuai1 on 2016/6/6.
 */
public class Test {
    public static void main(String[] args) {
        Foo foo = new Foo(1, 2, 3);
        FileInputStream in = null;
        FileOutputStream out = null;
        ObjectInputStream oin = null;
        ObjectOutputStream oout = null;

        try {
            out = new FileOutputStream("Test.txt");
            oout = new ObjectOutputStream(out);
            oout.writeObject(foo);
            oout.close();
            oout=null;
            in = new FileInputStream("Test.txt");
            oin = new ObjectInputStream(in);
            Foo foo2=(Foo)oin.readObject();//子类反序列化

            System.out.println(foo2);
        } catch (Exception e) {
            e.printStackTrace();
        }finally {
            System.out.println("done");
        }
    }
}

````
***
有人说Object是所有类的父类，为啥所有的子类实现Serializable ，都好用.
猜测原因：Object没有其他的有参构造函数，默认无参构造。

***

注意：不管选择哪种序列化形式，都要编写每个可序列化的类声明一个显示的序列化版本UID(serial version UID).这样可以避免序列版本UID成为潜在的不兼容根源，性能上也避免运行时通过高开销计算产生一个UID
***
