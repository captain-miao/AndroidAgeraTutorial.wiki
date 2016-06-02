如[[上一篇|Reactive-programming]]所讲, 
observable作为事件源，updatable观察事件。   
注册观察者(updatable)方法：`Observable.addUpdatable(Updatable)`  
注销观察者(updatable)方法：`Observable.removeUpdatable(Updatable)`  
事件分发给观察者(updatable)方法：`Updatable.update()`  
在activity中的用法举例:

```java
public class MyUpdatableActivity extends Activity implements Updatable {
  private Observable observable;
  
  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    observable = new MyObservable();
  }
   
  @Override
  public void update() {
    // 事件通知 处理
  }
      
  @Override
  protected void onResume() {
    super.onResume();
    observable.addUpdatable(this);
    update();
  }
      
  @Override
  protected void onPause() {
    super.onPause();
    observable.removeUpdatable(this);
  }
}
```

Updatable的注册和注销必须配对使用。不能重复注册updatable，不能尚未注册就注销updatable，也不能重复注销updatable，等其他非法操作。

# Activation lifecycle and event chain

被观察者(observable)状态：  
_active_状态：有观察者 (至少注册一个updatable)  
_inactive_状态：没有观察者 (没有注册updatable)

换句话说, 注册updatable是observable从_inactive_状态激活为_active_状态，注销全部的updatable可以让observable从_active_状态变为_inactive_状态。

![](https://github.com/google/agera/raw/master/doc/images/observablelifecycle.png)

observable还可以观察其它“上游”(事件传播路径)的observables，把它们的事件转换成自己的事件。
一个常见的例子一个repository，它的数据依赖另一个repository的数据。 
为了事件传播路径的正确性, 处于中间位置的observable一般持有上游observables的强引用, 通常当自己_active_的时候向上游注册updatable，当自己_inactive_的时候向上游注销updatable。
这就是说，在下游方向上的强引用只用于注册/注销updatable，这也意味着，在最下游的updatable(那些不被中间位置的observable管理的observables)最终控制所有observables_active_和_inactive_。
在事件链。

![](https://github.com/google/agera/raw/master/doc/images/downstream.png)

# UI lifecycle

事件链在构建有生命周期UI的响应式架构方面非常有用。UI元素比如Activity、Fragment、其中的View，
Android生命周期中定义的成对状态变化，比如：onStart 到 onStop，onResume 到 onPause，onAttachedToWindow 到 onDetachedFromWindow 等等。
让UI元素成为或者拥有一个updatable，通过从repository获取数据来更新UI。反过来repository可以使用其他的事件源和数据源(不需要是repository)来计算自己的数据。

在UI元素生命周期的开始，上述的updatable被注册，然后repository处于活动状态。这将连接事件链，激活所有相关的数据处理流程，保持数据和UI是最新的。

在UI元素生命周期结束时，同一个repository将注销updatable，假设所有updatable都被注销，那么事件链将级联断开。
如果UI元素是不会再激活(例如activity.onDestroyed())，因为当前系统不活动了没有下游的引用，UI元素可以被垃圾回收，因此很容易防止activity泄漏。

![](https://github.com/google/agera/raw/master/doc/images/uilifecycle.png)

# Threading

Agera 推荐指明执行线程, 使用Loopers(Looper在Android中大量存在, 比如：APP Main Looper 和 IntentService中)来定义下面的线程约定。
为了处理内部状态生命周期，每一个observable在生命周期内都关联一个_worker Looper_，Looper的线程是：实例化observable的线程。
observable的注册和注销事件分发都是来自_worker Looper_。如果observable观察了其它observable，它内部的 updatable 将会从当前线程注册到上游的observables。

observable必须在有Looper的线程上注册updatable，updatable和observable可以运行在不同线程。
observable会使用相同Looper的线程的分发`Updatable.update()`。

注销updatable可以在任何线程, 但为了避免updatable注销后，事件被分发在内部形成竞争条件, 推荐注销updatable和注册updatable在同一个线程完成。

开发者有责任保证Looper的存活和observables一样。由于Looper导致的异常和内存泄漏是开发者的责任。
然而在实践中，绝大多数情况下都是使用主线程Looper，而主线程是随app一直存活着。

