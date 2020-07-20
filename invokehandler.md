# 构造器拦截是当Plug初始化一个实例时，会匹配属于此实例构造方法的处理者，此拦截器需要实现com.YaNan.frame.plugin.handler.InvokeHandler.InstanceHandler，通过此拦截器，你可以获取到实例一下内容：
* RegisterDescription registerDescription:调用实例的注册器描述
* Class<?> PlugClass:调用实例的接口类
* Constructor<?> Constructor:调用类的构造方法
* Object proxyObject:调用类的代理实例
* Object... arguments:调用类实例化时的参数
# 构造器拦截不提供阻止程序实例化的方法，但你可以抛出异常去阻止实例化对象
# 方法
```java
//实例化对象之前执行
public void after(RegisterDescription registerDescription, Class<?> plugClass, Constructor<?> constructor,
			Object proxyObject, Object... arguments) ;
//实例化对象之后执行
public void before(RegisterDescription registerDescription, Class<?> plugClass, Constructor<?> constructor,
			Object proxyObject, Object... arguments) ;
```
# @Register配置：
```java
@Support(Service.class)//仅作用于具有@Service修饰的Parameter、Field时的构造器
@Register(attribute="*",description="Service服务的注入")//attribute，匹配的包路径，此处为所有类，description为服务描述
```
# 案例，通过构造器拦截实现将具有@Service参数的构造器注入一个服务实体
```java
/**
 * 组件注入
 * @author yanan
 *
 */
@Support(Service.class)
@Register(attribute="*",description="Service服务的注入")
public class PluginWiredHandler implements InvokeHandler,FieldHandler,InstanceHandler{

	@Override
	public void before(RegisterDescription registerDescription, Class<?> plugClass, Constructor<?> constructor,
			Object... args) {
		
	}

	@Override
	public void after(RegisterDescription registerDescription, Class<?> plugClass, Constructor<?> constructor,
			Object proxyObject, Object... arguments) {
			Service service;
		//获取构造方法所有的参数
		Parameter[] parameters = constructor.getParameters();
		for(int i = 0;i<parameters.length;i++){
			Parameter parameter = parameters[i];
			//获取参数的Service注解
			service = parameter.getAnnotation(Service.class);
			if(service!=null){
				//如果参数不为Null时，不注入此参数
				if(arguments[i]==null){
					//获取参数的类型
					Class<?> type = parameters[i].getType();
					//如果Service的注解具有id属性，说明为Bean注入
					if(!service.id().trim().equals("")){
						//将该参数为设置为获取到的Bean
						arguments[i] = BeanContainer.getContext().getBean(service.id());
						if(arguments[i]==null)
							throw new PluginRuntimeException("could not found bean id for \""+service.id()+"\" at parameter \""+parameter.getName() + "\" at construct \""+ constructor+"\" at "+registerDescription.getRegisterClass());
					//如果获取到的参数类型为数组
					}else if(type.isArray()){
						//获得数组的真实类型
						Class<?> typeClass = ClassLoader.getListGenericType(parameters[i]);
						List<?> obj = PlugsFactory.getPlugsInstanceListByAttribute(typeClass, service.attribute());
						Object[] arr = (Object[]) Array.newInstance(typeClass, obj.size());
						arguments[i] = obj.toArray(arr);
					}else if(type.getClass().equals(List.class)){
						//获取数组参数的类型
						Class<?> typeClass = ClassLoader.getListGenericType(parameters[i]);
						//获取服务返回的所有实现的实例
						List<?> obj = PlugsFactory.getPlugsInstanceListByAttribute(typeClass, service.attribute());
						arguments[i] = obj;
					}else{
						//如果以上都没有匹配到，则首先从服务里获取，没有获取到时重Bean容器里获取。
						Object obj = null;
						try{
							obj=  PlugsFactory.getPlugsInstanceByAttributeStrict(type,service.attribute());
						}catch(Throwable t){
							obj = BeanContainer.getContext().getBean(type);
						}
						if(obj==null)
							throw new PluginRuntimeException("could not found register or bean at parameter \""+parameter.getName() + "\" at construct \""+ constructor+"\" at "+registerDescription.getRegisterClass());
						arguments[i] = obj;
					}
				}
			}
		}
}
```