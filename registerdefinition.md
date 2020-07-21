## RegisterDefinition 组件定义
* 组件定义是用于描述组件的相关属性以及一些列如构造器或引用等的抽象
```
	/**
	 * 代理容器，当组件拥有单例属性，此容器用于存放实例
	 */
	private volatile Map<Integer, Object> proxyContainer;
	/**
	 * 组件类，用于描述此定义所属的具体类
	 */
	private Class<?> registerClass;
	/**
	 * 引用ID，当此定义引用其他定义时拥有此属性
	 */
	private String referenceId;
	/**
	 * 类加载器
	 */
	private AppClassLoader loader;
	/**
	 * 注册注解 通过注解注册时有效
	 */
	private Register register;
	/**
	 * 组件接口类，普通类（为实现服务接口的类）无效
	 */
	private Class<?>[] services;
	/**
	 * 优先级，值越大，优先级越低
	 */
	private int priority = 0;
	/**
	 * 属性，此属性为匹配属性
	 */
	private String[] attribute = { "*" };
	/**
	 * 是否为单例模式
	 */
	private boolean signlton;
	/**
	 * 组件文件，当组件用文件注册时有效
	 */
	private File file;
	/**
	 * 描述，用于组件说明等
	 */
	private String description = "";
	/**
	 * 代理方式
	 */
	private ProxyModel proxyModel = ProxyModel.DEFAULT;
	/**
	 * 方法拦截器 映射
	 */
	private Map<Method, InvokeHandlerSet> methodInterceptMapping;
	/**
	 * Config
	 */
	private Config config;
	/**
	 * 实例化的方法，当此属性存在，组件使用此方法获取对象
	 */
	private MethodDefinition instanceMethod;
	/**
	 * 实例化的构造器，当此属性存在，组件使用此构造器实例化对象
	 */
	private ConstructorDefinition instanceConstructor;
	/**
	 * 构造器拦截器链路和构造器的拦截器链
	 */
	private Map<Constructor<?>, InvokeHandlerSet> constructorInterceptMapping;
	/**
	 * 一个容器，可用于记录，查询该注册器的相关数据
	 */
	private Map<String, Object> attributes;
	/**
	 * 属性拦截器链
	 */
	private Map<Field, InvokeHandlerSet> fieldInterceptMapping;
	/**
	 * 初始化后执行的方法集合
	 */
	private List<MethodDefinition> afterInstanceExecuteMethod;
	/**
	 * 初始化后需要处理属性结合
	 */
	private List<FieldDefinition> afterInstanceInitField;
	/**
	 * 组件ID
	 */
	private String id;
	/**
	 * 链接对象
	 */
	private RegisterDefinition linkRegister;
	/**
	 * 链接之后的原代理的代理对象
	 */
	private Object linkProxy;
```
# 常用方法
* addMethodHandler(Method method, InvokeHandlerSet invokeHandlerSet) 给方法添加拦截器链
* addConstructorHandler(Constructor<?> constructor, InvokeHandler handler) 给构造器添加拦截器链
* addAfterInstanceExecuteMethod(MethodDefinition methodDefinition) 当实例化后，需要执行的方法
* addFieldDefinition(FieldDefinition fieldDefinition) 当实例化后，需要处理的属性