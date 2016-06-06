``java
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

