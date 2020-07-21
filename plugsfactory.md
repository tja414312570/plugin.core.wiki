## PlugsFactory 提供统一定义获取与实例获取，本质是一个定义容器（DefinitionContainer），同时处理Plugin和Register的关系
# 获取实例
* PlugsFactory采用单例模式，让整个架构仅有一个容器
* 通过getInstance()方法就可以获取到实例
* 获取到实例最后，可以手动添加各种定义（Definition)，以及获取各种定义

# 添加资源和初始化
* PlugsFacoty提供一个初始化方法(init),改方法提供三种调用形式,分别为init(),init(String... paths),init(Resource... resources)
* init()方法会判断容器中是否有资源文件，没有资源文件是会默认获取"classpath:plugin.yc"配置，解析之后会调用refresh()方法解析配置以及初始化容器
* init(String...)和init(Resource...)则是将资源加入到容器后调用init()方法
* * 以下两种添加资源的方式不会刷新容器，仅仅将资源添加到容器
* addScanPath(String...)和addScanPath(Class<?>...)用于添加扫描资源
* addResource(Resource...)用于添加统一资源

# 添加定义
* void addRegisterDefinition(Class<?> registerClass) 将类作为RegisterDefinition使用默认定义解析的方式加入容器
* void addPlugininDefinition(Class<?> serviceClass) 将类作为Plugin使用默认定义解析的方式加入容器
* void addRegisterDefinition(RegisterDefinition registerDefinition) 将一个RegisterDefinition添加到容器
* void addPlugininDefinition(Plugin plugin) 将一个Plugin添加到容器

# 容器刷新 refresh()
* 容器刷新使用与将容器的资源调用具体的资源解析器并解析后将对应的定义加入到容器中，以及初始化容器中新增加的注册定义(RegisterDefiniton)
* 初始化注册定义包括构建注册定义的各种拦截器，如果注册定义有ID属性，并同时实例化ID属性的注册定义

# 获取实例 getPluginsInstance***
* getPluginsInstance(String id) 通过ID的形式获取实例，类时spring中的bean id
* getPluginsInstance(Class<T> serviceClass, Object... args) 获取服务类的一个默认实例，传入构造器参数
* getPluginsInstanceWithDefault(Class<T> serviceClass, Class<? extends T> defaultClass, Object... args) 获取服务类的一个默认实例，如果此注册不存在，使用一个默认注册类作为注册实例
* getPluginsInstanceAllowNull(Class<T> serviceClass, Object... args) 获取换一个服务类的实例，如果服务类没有注册实例时返回控制
* getPluginsInstanceNew(Class<T> serviceClass, Object... args) 强制使用new的方式获取一个实例，即使单例模式也会重新生成
* getPluginsInstanceByInsClass(Class<T> serviceClass, Class<?> insClass, Object... args) 获取组件实例，当组件中有多个组件实现实例时，返回一个默认组件
* getPluginsInstanceByInsClass(Class<T> serviceClass, Class<?> insClass,Class<?>[] types, Object... args) 获取组件实例，当组件中有多个组件实现实例时，返回一个默认组件
* getPluginsInstanceByAttribute(Class<T> serviceClass, String attribute, Object... args) 通过组件实例的属性（attribute）获取组件实例，当组件中有多个组件实例与之匹配时，返回一个优先级组件，如果没有匹配的组件，返回一个默认组件，因此这是一种不严谨的组件获取方式，如果需要使用严谨模式（当 匹配值不通过时，返回null），需要使用方法具体选择某个组件实例作为返回组件实例依赖其优先级，当所有优先级相同时选第一个 优先级数值越低，优先级越高
* getPluginsInstanceByAttributeStrict(Class<T> serviceClass, String attribute, Object... args)通过组件实例的属性（attribute）获取组件实例，当组件中有多个组件实例与之匹配时，返回一个优先级组件，如果没有匹配的组件，会抛出异常，因此这是一种严谨的组件获取方式
# 获取一组实例
* getPluginsInstanceListByAttribute(Class<T> serviceClass, String attribute, Object... args)  获取组件中匹配属性的实例列表 返回的list按其优先级排序 优先级数值越低，优先级越高
* getPluginsInstanceList(Class<T> serviceClass, Object... args)获取组件的实例列表 返回的list按其优先级排序 优先级数值越低，优先级越高