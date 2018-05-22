下面是 的 AuthServiceInterface 简单实现,auth可以接收到 AclMiddleware 控制的controller 信息

在 config/beans/base 中的 添加如下代码进行替换
```php
 \Swoft\Auth\Constants\ServiceConstants::AUTH_USERS_SERVICE=>[
        'class'=>{NAMESPACE}\AuthService::class
    ]
```

```php
/**
 * Class AuthUserService
 * @package Swoft\Auth
 */
class AuthUserService implements AuthServiceInterface
{
    public function getUserIdentity(): string
    {
        if (!$this->getSession()) {
            return '';
        }
        return $this->getSession()->getIdentity() ?? '';
    }

    public function getUserExtendData(): array
    {
        if (!$this->getSession()) {
            return [];
        }
        return $this->getSession()->getExtendedData() ?? [];
    }

    /**
     * @return AuthSession |null
     */
    public function getSession()
    {
        return RequestContext::getContextDataByKey(AuthConstants::AUTH_SESSION) ?? null;
    }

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
        echo sprintf(" 你访问了: %s",$requestHandler);
        return true;
    }

    /**
     * @param string $handler
     * @return array|null
     */
    protected function getHandlerArray(string $handler)
    {
        $segments = explode('@', trim($handler));
        if (!isset($segments[1])) {
            return null;
        }
        return $segments;
    }

}
```