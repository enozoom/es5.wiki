ES提供了两个控制器基类（`DataController`,`HtmlController`）和一个控制器抽象类（`ControllerAbstract`）。  

`\ES\Core\Controller\ControllerAbstract`，所有控制器的根控制器，作为抽象类，其子类可以使用以下属性和方法：  
**public $load;**//\ES\Core\Load\Load的实现类，可以通过$load加载类库，数据模型，视图，并将加载对象设置为全类可访问对象。
```
final class Cls extends ControllerAbstract
{ 
  function method(){
    /**
      * 载入第三方类库等同于
      * $this->H5 = new \ES\Libraries\HTML\HTML5();
      * $this->H5->display();
     **/
    $this->load->library('HTML\HTML5','H5');
    $this->H5->display();

    /**
      * 载入数据模型等同于
      * $this->User = new \app\models\User();
      * $this->User->_get();
     **/
    $this->load->library('User');
    $this->User->_get();

    /**
      * 载入视图
     **/
    $this->load->view('html/esweb/home/index',['user'=>'访客']);
  }
}
```
**public $cmdq;**// 含有当前控制器、控制器方法、控制器文件夹、控制器方法参数信息的类
```
final class Cls extends ControllerAbstract
{ 
  function method($a,$b){
     var_dump(sprintf('控制器%s，文件夹%s，方法名%s，参数%s',
         $this->cmdq->c,$this->cmdq->d,$this->cmdq->m,$this->cmdq->q));
  }
}
```