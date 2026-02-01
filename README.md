# JetpackLearn

>> kotlin 视频学习
### Fragment

```kotlin

override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {

        return inflater.inflate(R.layout.fragment_blank, container, false)
    }


```
### 出现如下错误 

>>> Avoid passing null as the view root (needed to resolve layout parameters on the inflated layout's root element)

#### 这是一个 Android Studio 的 Lint 警告，意思是："避免将 null 作为视图根传递（需要解析布局参数到所加载布局的根元素上）"
### 这是什么意思？
#### 当你使用 inflater.inflate(R.layout.fragment_blank, null, true)时：
#### 第二个参数 null表示没有指定父容器
#### 布局文件中的 layout_width和 layout_height属性会被忽略
#### 这可能导致布局显示不正确


**为什么会这样？**
```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"  <!-- 这会被忽略 -->
    android:layout_height="match_parent"> <!-- 这会被忽略 -->
    
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello"/>
</LinearLayout>
```
## 当传递 null作为父容器时：
- match_parent实际上会变成 wrap_content
- 因为系统不知道"相对于谁"来匹配父级

### 最后一个参数如何设置为true呢 有什么问题

>>传递 true可能会导致视图被添加两次的情况，主要发生在 Fragment 的 onCreateView()方法中。让我详细解释：

### 1. Fragment 中重复添加的机制

```kotlin
// Activity 代码
supportFragmentManager.beginTransaction()
    .add(R.id.fragment_container, MyFragment())  // 添加到容器
    .commit()
```