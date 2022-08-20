Welcome to the mystore-api-dev wiki!
这个文档将用于记录在开发中的一些心得体会和经验教训，以及一些笔记。

部分笔记发布在了issue中，但是后面不会把它们专门迁移到wiki里了

* 为了方便项目的维护，在相对重要的数据表中需要加上时间戳

* 在写ResponseCode时，使用@Getter标注是Spring框架的做法，更加Spring的做法是通过一个静态文件进行配置让其注入，这是更加SpringBoot方式的开发

* 在接收传入的参数时，参数前面不写@RequestParam时就没有把他当做请求参数处理，传没传入都不会被检测

* 使用全局异常来解决当参数不足之后的返回前端的报错码，将其封装为前端可以看懂的信息（AOP的经典使用场景之一，切入类中进行操作）

* @Service("userService") 括号中的userService让spring在创建一个名为userService的对象时效率更高

* 参数使用@RequestBody时，只能使用JSON传递参数

* 针对md5可能被暴力破解，一般的方法是给数据加salt，使其不能被正常还原，spring的SpringSecurity可以直接使用加salt的方法

* 图片如何存储并显示：在数据库中存的图片都是字符串，同时还要再加上一个图片的服务器地址，前端拿到后可以进行图片的处理

* 在前后端分离项目中，前端和后端之间不是以长连接的形式进行通信，只是在客户端和后端中都存了session的id，在构建addressService里的delete方法时，如果只验证addressId而不顾userId，则会让一个用户登录进去之后可以删除其他用户的地址（横向越权的问题）

* 验签的原理：将所有参数生成一个字符串，字符串由密钥加密，之后将加密的结果与预期结果比对