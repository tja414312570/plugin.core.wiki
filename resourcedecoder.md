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
* 自定义资源解析器，如果你的资源不遵循Plugin的定义规范，你需要使用自定义解析器，以及自定义的RegisterDefinition解析器
* 这里是标准抽象资源的具体实现
```java
package com.yanan.frame.plugin.decoder;

import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.util.List;
import java.util.Objects;

import com.typesafe.config.Config;
import com.typesafe.config.ConfigFactory;
import com.typesafe.config.ConfigValue;
import com.typesafe.config.ConfigValueType;
import com.typesafe.config.impl.SimpleConfigObject;
import com.yanan.frame.plugin.Environment;
import com.yanan.frame.plugin.Plugin;
import com.yanan.frame.plugin.PlugsFactory;
import com.yanan.frame.plugin.annotations.Register;
import com.yanan.frame.plugin.builder.PluginDefinitionBuilderFactory;
import com.yanan.frame.plugin.definition.RegisterDefinition;
import com.yanan.frame.plugin.exception.PluginInitException;
import com.yanan.frame.plugin.exception.PluginRuntimeException;
import com.yanan.utils.reflect.AppClassLoader;
import com.yanan.utils.resource.Resource;

/**
 * 标准抽象资源解析
 * 
 * @author yanan
 * @param <T> 抽象资源实现
 */
@Register(attribute = { "com.yanan.utils.resource.AbstractResourceEntry", "AbstractResourceEntry" })
public class StandAbstractResourceDecoder<K extends Resource> implements ResourceDecoder<K> {
	//当前资源名称
	private String resourceName;
	
	public void buildPlugsByConfigList(List<? extends Object> list) {
		for (Object conf : list) {
			buildPlugByConfig(conf);
		}
	}
	/**
	 * 调用PluginDefinitionBuilderFactory解析配置，并将生成的Definition添加到容器
	 * @param conf 配置
	 */
	public void buildPlugByConfig(Object conf) {
		if (conf == null)
			throw new PluginInitException("conf is null");
		//检查配置类型
		if(!AppClassLoader.implementsOf(conf.getClass(), ConfigValue.class))
			throw new UnsupportedOperationException("the config type is not support");
		ConfigValue configValue = (ConfigValue) conf;
		Object plugin = null;
		try {
			//若果配置值只是字符串类型，调用默认解析方法即可
			if (configValue.valueType() == ConfigValueType.STRING) {
				Class<?> clzz = Class.forName((String) configValue.unwrapped());
				plugin = PluginDefinitionBuilderFactory.builderPluginDefinitionAuto(clzz);
				//若果是配置类型，调用专用的解析config的方法解析配置
			} else if (configValue.valueType() == ConfigValueType.OBJECT) {
				plugin = PluginDefinitionBuilderFactory.buildRegisterDefinitionByConfig(((SimpleConfigObject) configValue).toConfig());

			}
			//判断解析后的定义类型
			if(Objects.equals(plugin.getClass(), Plugin.class)) {
				PlugsFactory.getInstance().addPlugininDefinition((Plugin) plugin);
			}else {
				PlugsFactory.getInstance().addRegisterDefinition((RegisterDefinition) plugin);
			}
		} catch (Throwable e) {
			throw new PluginInitException("failed to add plug at conf  " + configValue.unwrapped()
			+" at resource "+resourceName+" at line "+configValue.origin().lineNumber(), e);
		}
	}

	@Override
	public void decodeResource(PlugsFactory factory, Resource resource) {
		this.resourceName = resource.getPath();
		InputStream is = null;
		InputStreamReader reader = null;
		try {
			is = resource.getInputStream();
			reader = new InputStreamReader(is);
			//将资源转化为Config
			Config config = ConfigFactory.parseReader(reader);
			//将Config添加到全局Config
			Environment.getEnviroment().mergeConfig(config);
			config.allowKeyNull(true);
			//获取plugins列表
			List<? extends Object> list = config.getValueList("plugins");
			//解析
			buildPlugsByConfigList(list);
		} catch (Exception e) {
			throw new PluginRuntimeException("failed to add plug at file " + resource.getPath(), e);
		} finally {
			try {
				if (reader != null) {
					reader.close();
				}
				if (is != null) {
					is.close();
				}
			} catch (IOException e) {
				e.printStackTrace();
			}

		}
	}
}


```