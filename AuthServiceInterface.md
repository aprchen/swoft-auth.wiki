下面是 的 AuthServiceInterface 简单实现,auth可以接收到 AclMiddleware 控制的controller 信息

在 config/beans/base 中的 添加如下代码进行替换
```php
 \Swoft\Auth\Mapping\AuthServiceInterface::class=>[
        'class'=>{NAMESPACE}\AuthService::class
    ]
```

```php
/**
 * Class AuthUserService
 * @package Swoft\Auth
 */
class AuthService extends AuthUserService implements AuthServiceInterface
{
   
    /**
     * <code>
     * $controller = $this->getHandlerArray($requestHandler)[0];
     * $method = $this->getHandlerArray($requestHandler)[1];
     * $id = $this->getUserIdentity();
     * if ($id) {
     * return true;
     * }
     * return false;
     * </code>
     *
     * @param string $requestHandler
     * @param ServerRequestInterface $request
     * @return bool
     */
    public function auth(string $requestHandler, ServerRequestInterface $request): bool
    {
        $id = $this->getUserIdentity();
        if($id){
            return true;
        }
        echo sprintf(" 你访问了: %s",$requestHandler);
        return false;
    }
}
```