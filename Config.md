配置文件
可以自己继承\Swoft\Auth\AuthUserService:class和\Swoft\Auth\AuthManager:class俩个类实现自己的特定逻辑,也可以用分别实现
\Swoft\Auth\Mapping\AuthManagerInterface, \Swoft\Auth\Mapping\AuthServiceInterface进行替换

jwt secret 一定自己替换一下
```php
'auth'=>[
        'service'=>\Swoft\Auth\AuthUserService:class,
        'manager'=>\Swoft\Auth\AuthManager:class
        'jwt'=>[
            'algorithm'=>'HS256',
            'secret'=>'1231231'
        ]
    ],

```