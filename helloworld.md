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
			id:test1, #定义ID属性标识此定义作为一个单例
			init:init2 #初始化后调用init2方法
			field.name:test1 from plug #初始化时将name1字段赋值为string类型的内容
			field.date.date:"2020-07-17 09:51:35" #初始化时将date字段使用date解析器将内容解析以后赋值
		},{
			ref:test1 #引用test1的定义
			id:test2 #定义ID时，表明此处仅引用test1的配置，也就是是此配置继承字test1，但拥有独立的实例，因此test1 != test2
			field.name:test ref
			field.date.date:"2020-07-20 09:31:30"
		},
		{
			ref:test1, #引用test1的定义，但此处没有使用新的id，表明此定义的实例和test1的实例为同一个实例 this == test1，此处的作用仅用于在test2实例化之后调用init方法
			init:[init] #直接调用init方法
		}
		
	]
```
* 5、在Main中使用PlugsFactory.init()方法
```java
PlugsFactory.init("classpath:plugin.yc");
```