# 如何使用:
本组件目前实现了`BasicAuth` 和`BearerToken`的验证,以及简单的`Acl`,使用方法简单,首先在
加载代码后,在 `config/beans/base` 中的 `middlewares` 里 添加 `\Swoft\Auth\Middleware\AuthMiddleware::class`
```php
'serverDispatcher' => [
        'middlewares' => [
            \Swoft\Auth\Middleware\AuthMiddleware::class,
         ...
        ]
    ],
```

### 配置文件 
在../src/config/properties/app中添加

- jwt secret 建议不要使用默认值

```php
'auth'=>[
        'service'=>\Swoft\Auth\AuthUserService::class,
        'manager'=>\Swoft\Auth\AuthManager::class
        'jwt'=>[
            'algorithm'=>'HS256',
            'secret'=>'1231231'
        ]
    ],

```

可以自己继承下面俩个类实现自己的特定逻辑 可以参考 [AuthManagerInterface](https://github.com/aprchen/swoft-auth/wiki/AuthManagerInterface)
```
\Swoft\Auth\AuthUserService:class;
\Swoft\Auth\AuthManager:class;
```
也可以用分别实现下面的接口进行替换 [AuthServiceInterface](https://github.com/aprchen/swoft-auth/wiki/AuthServiceInterface)
```
\Swoft\Auth\Mapping\AuthManagerInterface;
\Swoft\Auth\Mapping\AuthServiceInterface;
```

