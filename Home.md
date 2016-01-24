*  [MarkDown语法参考leanote](http://blog.leanote.com/post/freewalk/Markdown-%E8%AF%AD%E6%B3%95%E6%89%8B%E5%86%8C)
*  [java高亮展示](#java高亮展示)  
*  [链接](#链接) 
   *  [link图片展示](#link图片展示) 
   *  [link锚点](#link锚点) 
   *  [行内式](#行内式) 
*  [引用](#引用)  
*  [table](#table) 
*  [todo](#todo)

----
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
## 链接 ##
### link图片展示 ###
<pre>
![java学习导图](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/javalearn/java%E5%AD%A6%E4%B9%A0%E5%AF%BC%E5%9B%BE.png)
</pre>
----
显示效果：
![java学习导图](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/javalearn/java%E5%AD%A6%E4%B9%A0%E5%AF%BC%E5%9B%BE.png)

### link锚点 ###
<pre>
  [java高亮展示](#java高亮展示) 
</pre>
显示效果：
   [java高亮展示](#java高亮展示) 
### 行内式 ###
<pre>
[百度](http://www.baidu.com)
</pre>
显示效果：
[百度](http://www.baidu.com)

## 引用 ##
<pre>
>> 条数1
>> 条数2
</pre>
显示效果：
> ## 标题1 ##
>> 条数1  
>> 条数2  

## table ##
<pre>
| 项目      |    价格 | 数量  |
| :-------- | --------:| :--: |
| Computer  | 1600 元 |  5   |
| Phone     |   12 元 |  12  |
| Pipe      |    1 元 | 234  |
</pre>
显示效果：

| 项目      |    价格 | 数量  |
| :-------- | --------:| :--: |
| Computer  | 1600 元 |  5   |
| Phone     |   12 元 |  12  |
| Pipe      |    1 元 | 234  |

## todo ##
<pre>
- [x] 第一章
- [ ] 第二章
</pre>
显示效果：
- [x] 第一章
- [ ] 第二章