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

# 接下来就是简单的配置了

