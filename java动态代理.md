## 具体场景:
       为了使代理类和被代理类对第三方有相同的函数，代理类和被代理类一般实现一个公共的interface，
    该interface定义如下:
       

<code>public interface Calculator {
    public Integer add(Integer num1, Integer num2);
    public Integer minus(Integer num1, Integer num2);
}</code>