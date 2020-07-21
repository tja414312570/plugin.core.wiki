## 资源解析器 ResourceDecoder
* 资源解析器是PlugsFactory解析各种资源的具体实现，我们把各种资源统一都抽象为资源（Resource），但不同类型的资源解析方法是不同，目前我们分为两种资源，标准扫描资源（StandScannerResource）和标准抽象资源（文件系统资源和jar资源的统一），因此解析只有两种情况，一种是解析基于conf的文件，另一种就是扫描基于注解的资源
* 架构默认新增两个资源解析器（其它类型资源也可以使用这两种资源解析器解析），StandScanResourceDecoder和StandAbstractResourceDecoder
* 什么时候使用资源解析器？
* 当需要自定义解析某些文件时候，或解析的文件不遵循本架构规范的时候
* 获取系统默认解析器
```java
//ResourceDecoder<Resource>只是一个统一接口，用于规范解析器
//PlugsFactory.getPluginsInstanceByAttributeStrict(interface,attrs,args);是用于获取实现了
//interface的register的实例，attrs是指定从interface的所有注册器中找出具有声明属性为"AbstractResourceEntry"的实例
//decoder.decodeResource(PlugsFactory,resource)是解析资源
ResourceDecoder<Resource> decoder = PlugsFactory.
					getPluginsInstanceByAttributeStrict(
					new TypeToken<ResourceDecoder<Resource>>() {}.getTypeClass()
						, AbstractResourceEntry.class.getSimpleName());
decoder.decodeResource(PlugsFactory.getInstance(),resourceEntry);
```
* 注意！以上代码仅用于将资源解析为对应的PluginDefinition或RegisterDefinition添加到容器，并不能刷新容器，这不表明不能正常使用，而是所有具有ID属性的Definition不会初始化，而是在具体调用时才会初始化，如果你需要解析后初始化这些Definition，需要使用
 ```java
 //刷新并初始化容器中新增加的定义
 PlugsFactory.getInstance().refresh();
 ```