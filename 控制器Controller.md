ES提供了两个控制器基类（`DataController`,`HtmlController`）和一个控制器抽象类（`ControllerAbstract`）。  

##\ES\Core\Controller\ControllerAbstract##

`\ES\Core\Controller\ControllerAbstract`所有控制器的根控制器，作为抽象类，其子类可以使用以下属性和方法：  

**public $load;**  // 属性：\ES\Core\Load\Load的实现类，可以通过$load加载类库，数据模型，视图，并将加载对象设置为全类可访问对象。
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

**public $cmdq;**  
// 属性：含有当前控制器、控制器方法、控制器文件夹、控制器方法参数信息的类
```
final class Cls extends ControllerAbstract
{ 
  function method($a,$b){
     var_dump(sprintf('控制器%s，文件夹%s，方法名%s，参数%s',
         $this->cmdq->c,$this->cmdq->d,$this->cmdq->m,$this->cmdq->q));
  }
}
```

**public static function &getInstance():ControllerAbstract**  
方法：获取当前控制类  

**public function closeDB()**
方法：关闭数据库当前连接


***


##\ES\Core\Controller\HtmlController##

带有视图功能的控制器，在$this->load->view()进一步对数据装载进行处理，其子类除可继承ControllerAbstract的公开属性方法外，可使用以下属性方法：

```
// 属性，这些属性很好理解。
public $title;
public $keywords;
public $description;
public $css;
public $js;
public $viewport;
```

**protected function __data__(array &$data)**  
方法：对装载到视图页的数据进行处理或优化。

**protected function view(array $data=[],bool $hf=TRUE,string $layout_dir='')**  
方法：进一步对视图方法进行封装，载入前会自动调用__data__()。


***


##\ES\Core\Controller\DataController##
很多时候，我不需要视图，比如，仅仅需要写个数据接口，其子类除ControllerAbstract的公开属性方法外，可使用以下方法：

**protected function render($str='',$type='html',$httpCache=24)**  
输出结果，可指定页面类型，如:  
```
//输出一个json响应
$this->render(json_encode(['err'=>1]), 'json', 0);
```

**protected function __log($msg)**  
日志方法，跟踪调试。

**protected function __postRequires($requires=[])**  
判断当前是否是POST请求，同时必须存在哪些键，如：
```
public function method(){
  $result = ['err'=>1];
  if($this->__postRequires(['username','password'])){
    $where = sprintf("username = '%s'",$_POST['username']);
    if(!empty($u = $this->User->_get($where,'password')){
      if(password_verify($_POST['password'], $u[0]->password)){
        $result['err'] = 0;
      }
    }
  }
  $result['err'] && $this->__log($_POST);
  $this->render(json_encode($result), 'json', 0);
}
```