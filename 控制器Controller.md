ES提供了三个控制器基类和一个控制器抽象类。  

\ES\Core\Controller\ControllerAbstract，所有控制器的根控制器，作为抽象类，其子类可以使用以下属性和方法：  
public $load;//\ES\Core\Load\Load的实现类，可以通过$load加载类库，数据模型，视图，并将加载对象设置为全类可访问对象。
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
