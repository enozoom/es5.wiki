ES提供了对Mysql的支持，并实现了Model类：ModelAbstract。  

# \ES\Core\Model\ModelAbstract
这是所有Model的抽象基类，所有Model必须继承它，并且实现其抽象方法_attributes(),如：
```
namespace app\models;
use \ES\Core\Model\ModelAbstract as Model;
class User extends Model
{
  // tableName默认=当前类名（小写），所以下面的写法可以省略。
  protected $tableName = 'user';
  // primaryKey默认=当前类名（小写）_id，所以下面的写法可以省略。
  protected $primaryKey = 'user_id';

  /**
   * 获取数据表字段对应的标题
   * @param  string $attr $attrs中的键，即数据表中的字段
   * @return mix 当$attr为空时返回所有键值；当键存在时返回对应值，否则返回FALSE
   */
  public function _attributes($attr=''){
    $attrs = [// 数据表中的字段，保证一对一存在，因为insert操作时会过滤未在这里出现的字段。
      'user_id'=>'#',
      'user_name'=>'用户名',
      'password'=>'密码'
    ];
    return empty($attr)?$atts:(isset($atts[$attr])?$atts[$attr]:FALSE);
  }
}
```
## 基本数据操作
_get(string $where='', string $select='*', string $orderby='',array $limit=[]):array  
获取一组数据  

_getByPKID(int $id=0,string $select='*')  
根据主键获取一条数据  

_getTotalnum(string $where=''):int  
根据条件获取总行数  

_insert(array $data):int  
添加一行数据  

_update(int $pkid,array $array):int  
根据主键，更新一行数据  

_delete(string $where):int  
根据条件，删除多行数据  

_deleteByPKID($pkid):int  
根据主键，删除一行数据  

```
<?php
namespace app/controllers/dir;
use \ES\Core\Controller\HTMLController;
use \ES\Traits\DataLists;

final class Controller extends HTMLController
{
  use DataLists;
  public function __construct()
  {
    parent::__construct();
    // 载入model并本类及子类可用。
    $this->load->model('User');
  }

  /**
   * 查询操作
   * @param  {Number} $id     [description]
   * @param  {Number} $per    [description]
   * @param  {Number} $offset [description]
   * @return {[type]}         [description]
   */
  function method($id = 0,$per = 10,$offset = 0)
  {
    //// 获取一组数据及分页
    $where = empty($id)?'':"user_id < {$id}";
    $select = 'user_id,user_name';
    $orderby = 'user_id DESC';// 默认排序为主键倒序，所以本行可以不写
    $rows = $this->User->_get($where,$select,$oerderby,[$per,$offset]);
    // 多数情况，我们还需要分页
    $P = new \ES\Libraries\HTML\Pagination();
    $seg = 'dir/controller/method';
    //// 获取总行数
    $total = $this->User->_getTotalnum($where);
    $pagination = $total>$per?'':$P->init($total,$per,$offset,FALSE,$seg);
    $this->view(['rows'=>$rows, 'pagination'=>$pagination]);
    // 如果获取一组数据+分页，我们可以使用
    $sql = ['where'=>$where,'select'=>$select,'orderby'=>$orderby];
    $data = $this->__lists($this->User,$per,$offset,$sql,$seg,FALSE);
    $this->view($data);
    //// 获取一行数据
    $user = $this->User->_getByPKID($id,$select);
  }
}

```


## 事务
_transStart()  
事务开始  

_rollback()  
事务回滚  

_transEnd()  
事务结束  

```
function method()
{
  //// 插入多行数据
  $User = new \app\model\User();//类似于$this->load->model('User');
  $data = ['user_name'=>'张三','password'=>password_hash('123456')];
  $User->_transStart();
  $flag = TRUE;
  $ids = [];
  for($i=0;$i<100;$i++){
    $id = $User->_insert($data)
    if(!$id){
      $flag = FALSE;
      break;
    }
    $ids[] = $id;
  }
  $flag || $User->_rollback();
  $User->_transEnd();

  //// 更新数据
  $User->_update($ids[0],['user_name'=>'李四']);
  //// 删除一行数据
  $User->_deleteByPKID($ids[0]);
  //// 删除多行数据
  $User->_delete(sprintf('user_id IN (%s)',implode(',',$ids)));
}
```

