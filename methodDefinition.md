## 方法定义 用于描述一个方法的执行策略的定义 （MethodDefinition 和 ConstructorDefinition）
* 其中方法定义（MethodDefinition）有属性 
```java
		//定义需要执行的方法
		private Method method;
		//需要执行方法或构造器的参数的类型
		protected Class<?>[] argsType;
		//需要执行方法或构造器的参数
		protected Object[] args;
		//当一些参数不能在解析时执行，需要在实例化时才能获取到的具体指时的参数解析器集合
		protected ParameterResolver<ConfigValue>[] resolvers;
		//当存在实例化时解析参数是，为配置文件中定义的类型
		protected String[] type;
		/**
		 * 方法定义，用于描述方法的执行策略
		 * @param constructor 需要执行的构造器
		 * @param argsType 参数类型
		 * @param args 参数
		 * @param resolvers 解析器集合
		 * @param type 原始类型
		 */
		public MethodDefinition(Method method, Class<?>[] argsType, Object[] args,
				ParameterResolver<ConfigValue>[] resolvers, String[] type) {
			super();
			this.method = method;
			this.argsType = argsType;
			this.args = args;
			this.resolvers = resolvers;
			this.type = type;
		}
```
* 构造器定义(ConstructorDefinition extends MethodDefinition)
```java
	//需要执行的构造器
	private Constructor<?> constructor;
	/**
	 * 构造器定义，用于描述构造器的执行策略
	 * @param constructor 需要执行的构造器
	 * @param argsType 参数类型
	 * @param args 参数
	 * @param resolvers 解析器集合
	 * @param type 原始类型
	 */
	public ConstructorDefinition(Constructor<?> constructor, Class<?>[] argsType, Object[] args,
			ParameterResolver<ConfigValue>[] resolvers, String[] type) {
		super(null,argsType,args,resolvers,type);
		this.constructor = constructor;
	}
```