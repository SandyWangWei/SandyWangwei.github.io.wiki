### LifeCycle源码分析

* * *

#### 如何使用

首先继承自LifecycleObserver实现需要绑定生命周期的对象
```
public class PlayPresenter implements LifecycleObserver {

    private PlayViewModel mPlayViewModel;

    public PlayPresenter(PlayViewModel viewModel){
        this.mPlayViewModel = viewModel;
    }

    @OnLifecycleEvent(Lifecycle.Event.ON_RESUME)
    public void onResume(){
        //请求歌曲信息

    }

    @OnLifecycleEvent(Lifecycle.Event.ON_PAUSE)
    public void onPause(){

    }
}
```

其次在Fragement中添加绑定信息
```
 @Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        mPlayPresenter = new PlayPresenter(mPlayViewModel);
        getLifecycle().addObserver(mPlayPresenter);
    }
```

主要就是getLifecycle().addObserver方法：
```
//首先获取当前的状态
State initialState = mState == DESTROYED ? DESTROYED : INITIALIZED;
        //新建状态驱动的观察者
        ObserverWithState statefulObserver = new ObserverWithState(observer, initialState);
        
        //确认之前是否已经存在
        ObserverWithState previous = mObserverMap.putIfAbsent(observer, statefulObserver);
        //已经存在则返回
        if (previous != null) {
            return;
        }
        //获取当前的界面lifecycleOwner
        LifecycleOwner lifecycleOwner = mLifecycleOwner.get();
        if (lifecycleOwner == null) {
            // it is null we should be destroyed. Fallback quickly
            return;
        }
        //是否是重入
        boolean isReentrance = mAddingObserverCounter != 0 || mHandlingEvent;
        State targetState = calculateTargetState(observer);
        mAddingObserverCounter++;
        //首次监听会把之前的生命周期触发
        while ((statefulObserver.mState.compareTo(targetState) < 0
                && mObserverMap.contains(observer))) {
            pushParentState(statefulObserver.mState);
           //分发事件 statefulObserver.dispatchEvent(lifecycleOwner, upEvent(statefulObserver.mState));
            popParentState();
            // mState / subling may have been changed recalculate
            targetState = calculateTargetState(observer);
        }
```
可以看出在设置了Observer的时，会将observer放入mObserverMap中，并且会触发从INITED开始到当前状态的事件回调。

但是dispatchEvent是如何触发事件回调的呢？这还要从ObserverWithState初始化说起，

```
 static class ObserverWithState {
        State mState;
        LifecycleEventObserver mLifecycleObserver;

        ObserverWithState(LifecycleObserver observer, State initialState) {
            mLifecycleObserver = Lifecycling.lifecycleEventObserver(observer);
            mState = initialState;
        }

        void dispatchEvent(LifecycleOwner owner, Event event) {
            State newState = getStateAfter(event);
            mState = min(mState, newState);
            mLifecycleObserver.onStateChanged(owner, event);
            mState = newState;
        }
    }
```
实例化mLifecycleObserver的过程其实就是将继承自LifeCycleOwner的观察者中的回调方法取出的过程，文章一开始的Presenter是依靠注解实现回调方法的设置，Lifecycling.lifecycleEventObserver就是反射去解析的过程，将反射出来的方法放在CompositeGeneratedAdaptersObserver中，并且在dispatchEvent中调用onStateChanged来触发通知对应的方法调用