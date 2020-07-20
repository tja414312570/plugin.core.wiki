Plugin.core是一个提供组件定义，组件代理，调用拦截，全局环境等功能组件，可以用于管理项目中服务和实现的依赖关系，采用灵活的hoconf配置，灵活的架构
* 依赖管理
* 生命周期管理
* 动态代理
* 方法，构造器拦截
* 全局环境，全局变量
* 事件注册与事件分发
* 自动注入

## 基于Hoconf配置
* 拥有json的语法的简便，但比json更宽松，更适合做配置语言
```java
#组件列表
plugins:[
		com.YaNan.frame.plugin.builder.resolver.DateParameterResolver,#日期解析
		{
			class:com.test.SimpleRegister,
			id:test1,
			init:init2
			field.name:test1 from plug
			field.date.date:"2020-07-17 09:51:35"
		}
```
## 注解开发
* 快速开发，不长改变的配置，使用注解更方便
```java
	package com.test;

	import java.util.Date;
	import java.util.List;

	import com.yanan.frame.plugin.annotations.AfterInstantiation;
	import com.yanan.frame.plugin.annotations.Register;

	@Register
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
		@AfterInstantiation
		public void init() {
			System.out.println(PlugsFactory.getInstance().getPlugin(InvokeHandler.class).getRegisterList());
			System.out.println("执行init:"+this+"[name=" + name + ", date=" + date + "]");
		}
	}
```
## 多种资源支持
* 支持多种资源，可以扩展自定义资源（需要扩展对应的资源解析）
```java
	Resource scanRscource = new StandScanResource("classpath:com.test");
	Resource configResorce = ResourceManager.getResource("classpath:plugin.yc");
	PlugsFactory.init(scanRscource,configResorce);
```
## 全局事件
```java
	InterestedEventSource eventSource = new InterestedEventSource() {
			public String getName(){
				return "我的事件";
			}
		};
	Environment.getEnviroment().registEventListener(eventSource,
	event->System.out::println);
	Environment.getEnviroment().distributeEvent(eventSource, abstractEvent);
	Environment.getEnviroment().removeEventListener(eventSource, eventListener2);
```
