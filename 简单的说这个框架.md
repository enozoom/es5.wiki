ES5只是一个普通的框架，方便团队框架的统一。  

ES5将静态或动态网址解析成路由可识的C(controller)M(method)D(directory)Q(arguments,好像应该是a不是q,但确实是q.)。  

包括Cmdq在内的公共变量，都可以通过`ConfigStatic`获取，比如获取当前Controller类名，`\ES\Core\Toolkit\ConfigStatic::getConfig('c','Cmdq');`  很显然，我们需要带上命名空间，因为你会发现在`ES\Core\Load\`下也存在一个`ConfigStatic`，或许应该取名`ConfigInitStatic`更合理些。  

命名规律（文件名或类名，为了减少动脑，我让文件名和类名保持一致）可以看出一个类是何种类型的存在，比如`ConfigStatic`是以`Static`，那么这是一个静态类，这种规则还包括其他后缀，如Interface、Trait、Abstract，哦，好像就这四种，再有就是Controller、Model之类的基类子类了。  

框架从2014年开始改，每年都有变动，所以可以说没什么维护。大版本的改动都是核心代码的重写（无非就是路由解，缓存处理），而在app(在ES2中是application)中调用的形式变化不大。  

其实PHP框架真的很多，很多很强大。同时能够做web开发的语言也多的很。所以，ES确实谈不上优秀。