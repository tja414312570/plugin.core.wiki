## 服务与注册器
我们把每一种调用关系都独立出服务与服务的实现的方式，通过属性，id，或则构造器参数的方式去重新组合个部分逻辑之间
的依赖关系，我们希望服务消费方不关注服务的实现，而只需要关注服务提供的api
我们希望服务与消费之间的高度解耦
* 举个🌰

登录的时候，我需要调用发送短信接口，很遗憾，短信功能还没开通，我登录方管你什么时候实现，怎么实现，你只需要给接口
就行

就像这样
```java
@Service
public interface SmsService{
	void sendSms(String mobileNo,String content);
}
消费方
@Service
private SmsService smsService;
smsService.sendSms("xxx","xxx");
提供方
public class SmsServiceImpl implements SmsService{
	public void sendSms(String mobildNo,String content){
		//To-Do
	}
}

```