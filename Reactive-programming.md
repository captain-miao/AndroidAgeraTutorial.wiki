Agera使用著名的_观察者模式_实现响应式编程的驱动机制。被观察者(observable)实现`Observable`接口， 并向所有注册的观察者们(observers)广播事件。观察者(observer)实现`Updatable`接口, 可以注册和注销到`Observable`中，接受通知事件触发更新操作，故此命名为`Updatable`

### `Observable`
```
public interface Observable {

  void addUpdatable(@NonNull Updatable updatable);

  void removeUpdatable(@NonNull Updatable updatable);
}
```
### `observer`
```
public interface Updatable {

  void update();
}
```

接下来的文档中，将用_observable_和_updatable_来表示被观察者和观察者对象。

# Push event, pull data

Agera 使用 _push event, pull data_ 模型。push event：_observable_只是事件通知，不携带任何数据, pull data：_updatable_可以自己主动从数据源拉取数据。

这种_push event, pull data_ 模型, 观察者就不需要提供数据了(ps:通常意义上的观察者模式是支持带数据和不带数据的), 可以封装简单的事件，比如 按钮点击事件，下拉刷新触发事件,a signal to re-sync (sent to the app as a GCM message)等。
```
    // push event
    mObservable = new OnClickObservable() {
        @Override
        public void onClick(View view) {
            dispatchUpdate();
        }
    };

    @Override
    public void update() {
    	// pull data
        String result = mRepository.get();
        mBinding.setImageUrl(result);
    }
```

但是, observables一般也提供数据。一个可以提供数据，可以定义事件源，并且通过事件变化来提供数据的_observable_，称为`Repository`. 这并没有改变_push event, pull data_ 模型: 当数据变化时，repository通知所有观察者更新；观察者各自从repository拉取数据响应事件。这种模型的好处是：将数据和事件通知分离，repository可以实现懒加载.

_push event, pull data_模型在多线程环境下,updatable可能看不到所有的历史数据。这样特意设计的: 因为大多数情况下(尤其更新app UI), 本来就只需要关心最新的数据。 

一个典型Agera风格的响应式Client由以下几部分组成：
* 向Observables注册一个Updatable，用于事件通知;
* 可直接调用update，来初始化或更改Client状态;
* 等待Observables的通知，拉取最新的数据来更新Client;
* 当不需要事件了，需要向Observables注销updatable，释放资源。

ps: 一个Repository的定义
```
    // 数据源 text color Supplier
    Supplier<Integer> supplier = new Supplier<Integer>() {
        @NonNull
        @Override
        public Integer get() {
            return MockRandomData.getRandomColor();
        }
    };
    
    mRepository = Repositories.repositoryWithInitialValue(0)
            .observe(mObservable)// 事件源
            .onUpdatesPerLoop()
            .thenGetFrom(supplier)// 数据源
            .compile();
```
