* 1、安装Plugin.util环境
* 2、安装Plugin.core
* 3、编写一个简单类
```java
import java.util.Date;

public class SimpleRegister {

	private String name;
	private Date date;
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public Date getDate() {
		return date;
	}
	public void setDate(Date date) {
		this.date = date;
	}

	public SimpleRegister() {
	}
	public static SimpleRegister getInstance() {
		return new SimpleRegister();
	}
	public void init() {
		System.out.println(PlugsFactory.getInstance().getPlugin(InvokeHandler.class).getRegisterList());
		System.out.println("执行init:"+this+"[name=" + name + ", date=" + date + "]");
	}
	public void init2() {
		System.out.println("执行init2:"+this+"[name=" + name + ", date=" + date + "]");
	}
}

```
* 4、编写Plugin.yc文件
```java
#组件列表
plugins:[
		com.yanan.frame.plugin.builder.resolver.ArrayParameterResolver,#数组解析
		com.yanan.frame.plugin.builder.resolver.ReferenceParameterResolver,#引用解析
		com.yanan.frame.plugin.builder.resolver.DateParameterResolver,#日期解析
		{
			class:com.test.SimpleRegister,
			id:test1,
			init:init2
			field.name:test1 from plug
			field.date.date:"2020-07-17 09:51:35"
		},{
			ref:test1
			id:test2
			field.name:test ref
			field.date.date:"2020-07-20 09:31:30"
		},
		{
			ref:test1,
			init:[init]
		}
		
	]
```
* 5、在Main中使用PlugsFactory.init()方法
```java
PlugsFactory.getInstance().init("classpath:plugin.yc");
```