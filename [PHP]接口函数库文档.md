> 该函数库对应语言：PHP
> 文档对应接口函数库所有分支最新版本  
> 函数库开发者：SSOC官方_Jan.F隽  
> 该函数库兼顾了大多情况，可作为SSOC接口函数库的基本模板  
> ★本文档的**“开发指南”**部分，介绍了许多重要的流程和调用**关键点**，**务必不能错过**  
> ★**本文档使用了php.net的函数示例语法，[ ]包括的参数(数组内的除外)为可选参数**

## 部署

1. 下载适宜分支文件，详情见一号WIKI
2. 拷贝到适宜require的目录
    * 若为codeigniter，应该拷贝到application/libraries下，通过load()对其实例化导入 [教程](http://codeigniter.org.cn/user_guide/general/creating_libraries.html)
    * 若为原生，需要每个涉及到用户操作的页面require该文件，同时需要**对其实例化**才可使用
3. 配置

    大多有中文说明
    ```
    //ssqlite缓存数据库文件路径,必须为已创建的数据库文件,必须和Client内的配置相同
	"sqlite_db_path" => "../Client/SSOC_CLIENT_TEMP.db",
	//轮询回调时间间隔(ms)
	"polling_time" => 100,
	/*最大轮询次数
	设置轮询的超时时间,其值=轮询间隔x最大次数
	例如polling_time为100,max_time为30,则超时时间为3000ms(3s)
	如果函数在超时时间内没有查询到任务的回调,则判定操作失败,返回false
	*/
	"max_time" => 30,
	/*默认用户标识类型
	该函数库的默认用户标识类型,可填入username或uid.即传参用户时,其用户的标识可为这两种类型的其中一种
	如果在调用时想使用默认值另外的类型,传递该参数即可
	填入uid,函数执行时将另外调用get_username()获取username
	该偏好设定只与开发者习惯有关,方便开发者接入而设,对系统并无影响
	*/
	"default_identifier" => "username"
    ```

    **关于轮询超时的问题，下文有更详细的介绍**

## 文档
> 执行类的函数，大多返回boolean布尔值  
> 获取类函数，返回响应数据类型，string或array  
> 文档尚未完善，看不懂，发issue就好

**ITR开发人员：关于credit的用户信息修改能力，ITR分支有额外的使用文档，具体看页尾补充**

### 目录
* 用户状态管理
    * [通过token鉴权](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E4%BD%BF%E7%94%A8token%E5%88%A4%E6%96%AD%E6%98%AF%E5%90%A6%E7%99%BB%E5%BD%95%E9%89%B4%E6%9D%83)
    * [通过用户标识鉴权](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E4%BD%BF%E7%94%A8%E7%94%A8%E6%88%B7%E6%A0%87%E8%AF%86%E5%88%A4%E6%96%AD%E6%98%AF%E5%90%A6%E7%99%BB%E5%BD%95)
    * [登录](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E7%99%BB%E5%BD%95)
    * [注销](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E6%B3%A8%E9%94%80)
* 用户信息管理
    * [注册](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E6%B3%A8%E5%86%8C)
    * [获取用户全部信息](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E8%8E%B7%E5%8F%96%E6%89%80%E6%9C%89%E4%BF%A1%E6%81%AF)
    * [获取特定字段信息](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E8%8E%B7%E5%8F%96%E7%94%A8%E6%88%B7%E7%9A%84%E7%89%B9%E5%AE%9A%E5%AD%97%E6%AE%B5%E4%BF%A1%E6%81%AF)
    * [修改信息](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E4%BF%AE%E6%94%B9%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF)
* ITR分支补充说明
    * [修改credit字段信息](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/2+%E2%98%85+%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E4%BF%AE%E6%94%B9%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF-credit%E5%AD%97%E6%AE%B5)

### 阐要
* 函数库内的函数，因为考虑到php-fpm的问题，都是**同步阻塞**调用，所以在函数返回前，当前进程是**阻塞着等函数执行结果的**，就是从主程序调用login后，主程序会等着login函数返回true或false，直到函数有返回值，主程序才会进行下面的操作。  
    * 函数返回的时间受Client与CUS的通信延迟/Client和函数库的轮询间隔有关系，为了防止意外情况导致的程序崩溃，函数库引入了**执行超时**机制，如果超时时间(=轮询间隔x最大次数，[看配置项介绍](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E9%83%A8%E7%BD%B2))内函数没有响应，那么会返回false，这有利于主程序部署进一步的容错逻辑，优化用户体验(比如提醒用户再试一次等等)  
    * 因为一条从子系统生成的指令到其完成callback，必须要经历两次轮询，因此一条指令的**最长**执行时间应该该是：Client轮询时间+双向网络延迟+函数库轮询时间。其中两次轮询时间都可调节，开发者**可根据业务的需求调整间隔**。
* 因为所有的函数都有失败的可能性，所以在调用函数库函数时，有必要在其上下文进行**结果的检测**，如

```
if (login(...) == true) {...}
```
亦或
```
$res = get_userInfo_all(...);
if ($res == false) { 容错逻辑 }else{ 正常处理逻辑 }
```
这和sql语句执行错误的道理是一样的，只不过SSOC可能更加简化，一个false就表示'执行失败'了



-----



### 用户状态

#### 使用token判断是否登录(鉴权)
最普适的且最简单鉴权方法，只需要一个token
```
boolean auth ( string $token )
```

###### 参数
* **token** token就行

###### 返回值
* 已登录返回true
* 没有登录返回false

#### 使用用户标识判断是否登录
这种鉴权方法不需要获取到cookie的token，不适用于安全环境  
但子系统可以通过这一函数知道**该用户在全生态群的状态**
```
boolean is_login ( string $user_param  [, string $type = CONFIG['default_identifier'] ] )
```

###### 参数
* **user_param** 用户标识，可以为uid或username
* **type** 用户标识类型，可选，默认为在配置中定义的，仅可填入uid或username，详细请看default_identifier的配置说明

###### 返回值
* 已登录返回true
* 没有登录返回false

#### 登录
```
boolean login ( string $username , string $password )
```

###### 参数
* **username** 用户名，这是唯一的
* **password** md5后的32位小写字符串

###### 返回值
* 全网已经处理完成该用户的登录，返回true
* 用户不存在，密码错误或CUS连接超时，返回false

###### 开发指南
在获取到登录后的true返回后，一般都需要将用户的凭证(token)以cookie形式发送到用户浏览器  
开发者需要在登录成功后，调用[get_userinfo](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E8%8E%B7%E5%8F%96%E7%94%A8%E6%88%B7%E7%9A%84%E7%89%B9%E5%AE%9A%E5%AD%97%E6%AE%B5%E4%BF%A1%E6%81%AF)获取token，将token以cookie形式发送给用户  

#### 注销
```
boolean logout ( string $user_param [, string $type = CONFIG['default_identifier'] ] )
```

###### 参数
* **user_param** 用户标识，可以为uid或username
* **type** 用户标识类型，可选，默认为在配置中定义的，仅可填入uid或username，详细请看default_identifier的配置说明

###### 返回值
* 全网已经处理完成该用户的注销，返回true
* 用户不存在，用户并没有登录或CUS连接超时，返回false


-----


### 用户信息

#### 注册
```
boolean register ( string $username , string $password , string $nickname , integer $credit [, array $options = [] ] )
```

###### 参数
* **username** 注册的用户(登录)名，必须唯一，大小写不敏感
* **password** md5后的32位小写字符串
* **nickname** 用户昵称，可重复，无硬性要求
* **credit** 积分
* **options** 可选，默认是一个空数组，需要写入options的用户属性，详细看[options的介绍](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BBefore+ALL%5DSOCSSO%E5%9F%BA%E6%9C%AC%E4%BB%8B%E7%BB%8D#%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF)  
 

格式：   

```
$options = [
        "phone" => "0000",
        "属性名" => "值"
        ]
```


###### 返回值
* 注册成功，返回true
* 用户名已存在、语法错误、超时，返回false

###### 额外注意/开发指南
* 在注册成功后，CUS会**自动触发新注册用户在全网的登录操作**，所以开发者获取到true后，可以直接将用户跳转到用户页面了，不需要调用login()
* options非必需值，开发者觉得某用户的属性需要全网统一时，才需要填写该参数,[options的介绍](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BBefore+ALL%5DSOCSSO%E5%9F%BA%E6%9C%AC%E4%BB%8B%E7%BB%8D#%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF) 

#### 获取所有信息
```
mix get_userinfo_all( string $user_param [, boolean $is_request = true [, string $type = CONFIG['default_identifier'] ]])
```

###### 参数
* **user_param** 用户标识，可以为uid或username
* **is_request** 当用户没有登录时(缓存数据库没有用户信息)，是否允许向CUS获取用户信息，默认为允许，可选
* **type** 用户标识类型，可选，默认为在配置中定义的，仅可填入uid或username，详细请看default_identifier的配置说明

###### 返回值
* 返回false的情况有
    * **is_request** 为false，且用户没有登录情况下
    * 用户不存在
    * CUS连接超时
* 当获取成功，返回一个多维数组
* 注意：只有用户登录时，才会返回token

#### 获取用户的特定字段信息
```
mix get_userinfo ( string $user_param , string $column [, boolean $is_request = true [, string $type = CONFIG['default_identifier'] ]])
```
###### 参数
* **user_param** 用户标识，可以为uid或username
* **column** 需要获取的字段名，支持**token**/nickname/username/uid/credit/options/create_time/update_time/last_login
* **is_request** 当用户没有登录时(缓存数据库没有用户信息)，是否允许向CUS获取用户信息，默认为允许，可选
* **type** 用户标识类型，可选，默认为在配置中定义的，仅可填入uid或username，详细请看default_identifier的配置说明

###### 返回值
* 返回false的情况有
    * **is_request** 为false，且用户没有登录情况下
    * 用户不存在
    * CUS连接超时
* 返回用户信息的情况有
    * **数组**  **column** 填入为 ‘options’ 时
    * **字符串**  其余情况
* 注意：只有用户登录时，才会返回token

###### 开发指南
login函数已提及

#### 修改用户信息
```
boolean edit_userinfo ( string $user_param , string $column , array $data [, string $type = CONFIG['default_identifier'] ])
```

###### 参数
* **user_param** 用户标识，可以为uid或username
* **column** 需要修改的字段名，**仅支持nickname/password/credit/options**，其他修改将会抛出致命错误
* **data** 需要修改的数据，必须为数组，请看下面说明
* **type** 用户标识类型，可选，默认为在配置中定义的，仅可填入uid或username，详细请看default_identifier的配置说明

###### **data**格式说明
无论修改字段是什么，必须按以下格式的数组传参  
**data**的格式随参数而改变  
* nickname

    ```
    $data = [
            "nickname" => "新的NICKNAME"
        ]
    ```
* password

    ```
    $data = [
            "ex_password" => "旧密码 32位md5小写",
            "cur_password" => "新密码 32位md5小写"
        ]
    ```
    * 注意：ex_password有检验用途
* credit

    ```
    $data = [
            "credit" => "新credit"
        ]
    ```
* options 

    ```
    $data = [
            "column" => "属性名",
            "value" => "值"
        ]
    ```
    * 注意：如果属性名存在，则会覆盖；如果不存在，CUS会自动增加该属性并附上value的值

###### 返回值
* 如果修改的**column**在范围之外，会抛出致命错误，影响程序执行
* 如果**data**格式错误，返回false
* 通信超时，返回false
* 修改成功，返回true

###### 开发指南
假若修改成功后想马上获取修改后的值，直接调用[get_userinfo](http://dev.itrclub.com/LYJSpeedX/SOCSSO/wiki/%5BPHP%5D%E6%8E%A5%E5%8F%A3%E5%87%BD%E6%95%B0%E5%BA%93%E6%96%87%E6%A1%A3#%E8%8E%B7%E5%8F%96%E7%94%A8%E6%88%B7%E7%9A%84%E7%89%B9%E5%AE%9A%E5%AD%97%E6%AE%B5%E4%BF%A1%E6%81%AF)即可，同时全网的数据都将会刷新

-----

### ITR分支的补充说明
> **注意：ITR分支功能与Master有冲突，本补充说明如果与上文有冲突，则以本说明为准**

#### 修改用户信息-credit字段
> 这是一个补充函数,ITR分支要求credit的修改必须**提供原因**

```
boolean edit_userinfo_credit ( string $username , integer $credit , string $reason )
```

###### 参数
* **username** 需要修改的用户名(因为ITR分支不允许uid，所以并没有user_param参数)
* **credit** 需要修改为的credit整型数值
* **reason** 本次修改的原因

###### 返回值
* 成功返回true
* 失败返回false

###### 额外注意/开发指南
* 提交原因后，函数库会自动加上时间戳，**reason参数无需提供时间信息**
* 如果你使用了ITR分支，或者你隶属ITRClub，你修改用户信息涉及到credit时，不能使用上文的edit_userinfo函数，必须通过本函数接口修改credit，提供修改原因
* **credit修改的原因保存在options里的credit_log数组中**，假若你想获取某一用户积分修改的日志，调用get_userinfo($user_param,**'options'**)并读取返回的options多维数组即可，如： 
 
    ```
    $options = get_userinfo('test','options');
    $log = $options['credit_log'];
    ```
   
    这样$log就会存储该用户credit修改的全量日志数组，下标由0开始    
* 提供本函数的流程：
    1. 触发edit_userinfo($user_param,**'credit'**)
    2. 触发edit_userinfo($user_param,**'options'**,**['column'=>'credit_log','value'=>[0=>'reason1',1=>'reason2...']]**)
    3. 返回true or false  
* 本函数只是封装了options中credit_log数组属性的追加逻辑，**注意：调用edit_userinfo修改options的其他属性值时，不应该涉及credit_log属性，该属性应该由本函数维护**