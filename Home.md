
MarkDown语法可以参考[leanote][1]
[1]:http://blog.leanote.com/post/freewalk/Markdown-%E8%AF%AD%E6%B3%95%E6%89%8B%E5%86%8C

*  [MarkDown语法参考leanote](http://blog.leanote.com/post/freewalk/Markdown-%E8%AF%AD%E6%B3%95%E6%89%8B%E5%86%8C)
*  [java高亮展示](#java高亮展示)  


## java高亮展示  ##
原文格式:
<pre>
```language
   code
```
</pre>
----
显示效果：
```java
public interface TaskExecutor extends Executor {

	/**
	 * Execute the given {@code task}.
	 * <p>The call might return immediately if the implementation uses
	 * an asynchronous execution strategy, or might block in the case
	 * of synchronous execution.
	 * @param task the {@code Runnable} to execute (never {@code null})
	 * @throws TaskRejectedException if the given task was not accepted
	 */
	@Override
	void execute(Runnable task);

}
```

## link图片展示 ##
<pre>
![java学习导图](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/javalearn/java%E5%AD%A6%E4%B9%A0%E5%AF%BC%E5%9B%BE.png)
</pre>
----
显示效果：
![java学习导图](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/javalearn/java%E5%AD%A6%E4%B9%A0%E5%AF%BC%E5%9B%BE.png)

## 引用格式 ##
<pre>
> ## 标题1 ##
>> 条数1
>> 条数2
</pre>
显示效果：
> ## 标题1 ##
>> 条数1  
>> 条数2  