# 域初始化是当程序实例一个对象之后，Plugin会搜索到此实例的所有属性对应的拦截器，此拦截器需要实现com.YaNan.frame.plugin.handler.FieldHandler，通过此拦截器，你可以获取到实例一下内容：
* RegisterDescription registerDescription:此代理对象的注册描述
* Object proxy:代理对象
* Object target:原始对象
* FieldDesc desc:属性描述
* Object[] args:参数
# 方法
```java
    	/**
	 * 当要准备字段时掉此方法
	 * @param registerDescription
	 * @param proxy
	 * @param target
	 * @param desc
	 * @param args
	 */
	void preparedField(RegisterDescription registerDescription, Object proxy, Object target, FieldDesc desc,
			Object[] args);

}
```
# @Register配置：
```java
@Support(Service.class)//仅作用于具有@Service修饰的Parameter、Field时的构造器
@Register(attribute="*",description="Service服务的注入")//attribute，匹配的包路径，此处为所有类，description为服务描述
```
# 案例，通过Filed拦截实现将具有@Service参数的属性注入一个服务实体
```java
/**
 * 组件注入
 * @author yanan
 *
 */
@Support(Service.class)
@Register(attribute="*",description="Service服务的注入")
public class PluginWiredHandler implements FieldHandler{

	
	@Override
	public void preparedField(RegisterDescription registerDescription, Object proxy, Object target, FieldDesc desc,
			Object[] args) {
			Field field = desc.getField();
			Service service = desc.getAnnotation();
			try {
				field.setAccessible(true);
				Class<?> type = field.getType();
				if(!service.id().trim().equals("")){
					Object object = BeanContainer.getContext().getBean(service.id());
					if(object==null)
						throw new PluginRuntimeException("could not found bean id for \""+service.id()+"\" at field \""+field.getName() +"\" at "+registerDescription.getRegisterClass());
					field.set(target,object);
				}else if(type.isArray()){
					List<?> obj = PlugsFactory.getPlugsInstanceListByAttribute(type, service.attribute());
					field.set(target, obj.toArray());
				}else if(type.getClass().equals(List.class)){
					List<?> obj = PlugsFactory.getPlugsInstanceListByAttribute(type, service.attribute());
					field.set(target, obj);
				}else{
					Object obj = null;
					try{
						obj=  PlugsFactory.getPlugsInstanceByAttributeStrict(type,service.attribute());
					}catch(Throwable t){
						obj = BeanContainer.getContext().getBean(type);
					}
					if(obj==null)
						throw new PluginRuntimeException("could not found register or bean at field \""+field.getName() +"\" at "+registerDescription.getRegisterClass());
					field.set(target, obj);
				}
				field.setAccessible(false);
			} catch (IllegalArgumentException | IllegalAccessException e) {
				throw new RuntimeException("failed to autowired service ! "
						+ "\"service is null\r\nat class : " + registerDescription.getRegisterClass().getName()
						+ "\r\nat field : " + desc.getField().getName());
			}
	}
}
```