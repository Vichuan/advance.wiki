
# 代码优化
## 1.统一格式返回。

目前我们用的是的Spring mvc的，数据都统一放到responseBody 里面格式为

![image](http://note.youdao.com/yws/res/1629/DDF27B04075B4846B769D7AAF03D65E0)

controller 的实例代码如下

```java
@RequestMapping(value = "features", method = RequestMethod.POST)
@ResponseBody
public BaseResult<String> addFeatures(@RequestBody @Validated BatchTargetFeatureParams param) {
    logger.info("add feature|param:{}",param.toLogString());
    BaseResult<String> baseResult = BaseResultUtils.buildBaseResult(CommonCodeEnum.SUCCESS.getCode());
    targetFeatureService.createFeatureTargets(param);
    return baseResult;
}
```


为了更好区分层次对象

**controller**

名称统一如下

入参： xxxParam

出参： xxxVo

不强制废除基础类型，对于只需要单个参数场景还是允许存在，不过考虑到以后接口标准化。推荐用对象


**service**

名称统一如下

入参： xxxParam

出参： xxxDTO


**dao**

名称统一如下

域对象： DO


**第三方调用**


名称统一如下

入参： xxxReq

出参： xxxResp


**其它**

对于一些业务常用的id叫法，比如我们uuid 生成的id 统一叫serialNum, 数据统一生成的叫id.

对于每个层的对象建议还是要划分到不同的package 里面





## 2.参数验证

对于简单的参数验证，非空，非null 我们统一采用hibernate validate 枚举方式去做，对于需要国际化的需求，可以统一进行修改，但是这个hibernate需要统一用起来

具体实例如下:

```java
public class TestObjectDTO {
	@NotNull
	private Long id;

	@NotEmpty
	@CheckCase(value = CheckCase.CaseMode.LOWER,message = "decription必须是小写")
	private String decription;

	@NotNull
	@Valid
	private UserDTO userDTO;

	@Valid
	@NotNull
	private List<UserDTO> userDTOS;
}
```



**单个参数的：**


```java
@RequestMapping(path = "validate", method = RequestMethod.GET)
public String testStr(@Min(value = 2,message = "age必须大于2") int age) {
```



## 3.异常定义
异常其实可以作为一种返回类型

对于异常码的定义目前定义了一个基础业务异常

推荐写法如下

```java
import com.sensetime.iva.senseface.base.domain.enums.BaseEnumI;
/**
 * 异常码按服务名，模块名，具体某个子功能项异常来划分
 */
public enum TargetErrorEnum implements BaseEnumI {
    GET_USER_FAILED("100100001","查询用户异常"),
    TARGE_SPECIAL_LIBRARY_NOT_EXIST("200200001","特征库不存在"),
    TARGET_EXIST("200201001","目标已存在"),
    TARGET_SAVE_FAILED("200201002","对象保存失败"),
    TARGET_SYN_FAILED("200201003","对象同步失败"),
    ;
    TargetErrorEnum(String code,String value){
        this.code=code;
        this.value=value;
    }
    
	String code;
	String value;

	@Override
	public String getValue() {
		return value;
	}

	@Override
	public String getCode() {
		return code;
	}
}
```

基础枚举

```java
public interface BaseEnumI {
	String getValue();
 	String getCode();

	default BusinessException buildException(){
    		return new BusinessException(getCode(),getValue(),null);
	}

	default BusinessException businessException(Throwable e){
    		return new BusinessException(getCode(),getValue(),e);
	}
}
```

继承了基础枚举类型。里面会定义一个错误码和错误码装入异常统一通过hanlder 统一返回。

当然某些场景会用到自定义异常类型但我们要记住异常的继承关系还是遵循jdk
本身对于异常类的分类

![image](http://note.youdao.com/yws/res/1705/31C5729DFC7C43D7880DF14E55C9A19A)


关于异常想说的几句：
异常尽量还是要用到分级异常处理，如果可能会有多个异常返回，异常的分支处理不同的情况下还是以子类去捕捉，不要用父类去捕捉



## **4.日志打印**

目前我们的代码里面有很多异常打印没有上下文，这样其实失去了打印日志的意义的，

日志格式差异性也比较大

日志格式统一为：

**普通info日志：**

description...|param1:{}|param2:{}

     logger.info("add feature|param:{}",param.toLogString());

**补充：** param 主要为需要打印的出入参数辅助查找问题。


 **异常日志：**

description...|param1:{}|param2:{},param1,param2,e

       logger.error("save the taraget error|param:{}", JSONUtils.toJSONString(param), e);
**远程调用日志：**

调用前： >>>>|description...|param1:{}|param2:{}

```java
logger.info(">>>>|syn the target feature to vipper|synFeatureReq:{}|synTargetUrl:{}", synFeatureReq, synTargetUrl);
```

调用后：<<<<|description...|param1:{}|param2:{}

```java
logger.info("<<<<|syn the target feature to vipper|response:{}",response.getBody().getData());
```

**推荐性选择：**

对于一些大对象可能有些字段过长的话
可以用到如下选择

```java
public class BatchTargetFeatureParams extends BaseParameter {
     @ApiModelProperty("所属特征库")
     @NotNull
     private String tarLibSerial;
     @ApiModelProperty("所属特征库名称")
     private String tarLibName;
     
     @Size(min=1,max=100)
     @Valid
     @LogNotShow("feature items")
     private List<TargetFeatureParam> targetFeatureItemList;
}
```


基类代码：

```java
public class BaseParameter implements Serializable {
 	public String toString(){
 		return JSONUtil.toJSONString(this);
 	}

 	public String toLogString(){
 		return JSONUtil.toLogJsonString(this);
 	}
}
```

所有的入参可以继承我涉及的一个基类，里面复写了toString 和提供一个toLogString 方法，对于一些字段不想写入日志，可以用到我的那个annotaition
## 5.mysql 优化

  **索引：**

  对于所有需要查询的where 条件子句里面最好能够走索引防止以后数据变大导致全表扫描对链接的占满

  索引建立标准要符合以下几点。
  1. 索引的字段的能太大，尤其像varchar或者blob 这种大字段的要避免。
  2. 对于组合索引要注意最左前缀原则。
  3. 注意索引的区分度问题。

**事务**

  1.编程式事务优先于声明式事务

  声明式会带来两个问题
  1.事务超时，因为事务覆盖面可能由于忽略的原因导致整个方法都处在事务中。如果整个方法运行过长就会导致事务超时问题。

  2.第二个就是事务失效问题，因为声明式事务是通过spring aop 实现的这个时候就会涉及到内部调用的时候，没有调用到增强方法，导致注解失效的问题。

  事务失效相关文章：https://www.cnblogs.com/softidea/p/5962597.html

 **批量处理**
 1. 能够通过mybatis 批量处理地方一定要**避免**用for 循环。链接的开闭连接，耗费的资源是非常大的。

  




 **其余:**

  1.能单表查询的场景尽量单表查询。
  2.order by createDate 场景 尽量用 order by id 去代替
  3. 对于group by 的场景，能利用到索引最好不能的话。要慎用因为group by 会创建临时空间。性能比较低下，


## 6.redis 优化。
  1. 目前redis 能够发现的问题是，某些地方要批量写入内存的时候尽量用到pipeline
    也可以用 redis 事务muti +exec 代替。


 2. redis 默认失效策略是lru ， 如果失效的话需要有补偿策略，而不是返回null 可能会导致业务错误。
