下面是一个 AuthManagerInterface 的简单实现

在 config/beans/base 中的 添加如下代码进行替换
```php
  \Swoft\Auth\Constants\ServiceConstants::AUTH_MANAGER=>[
        'class'=>{NAMESPACE}\AuthManagerService::class
    ],
```

```php
/**
 * Class AuthManagerService
 * @package App\Domain\User\Service
 * @Bean()
 */
class AuthManagerService extends AuthManager implements AuthManagerInterface
{
      /**
     * @var string
     */
    protected $cacheClass = Redis::class;
    /**
     * @var bool 开启缓存
     */
    protected $cacheEnable = true;

    /**
     * @param string $username
     * @param string $password
     * @return \Swoft\Auth\Bean\AuthSession
     */
    public function adminBasicLogin(string $username,string $password){
        return $this->login(AdminNormalAccount::class,[
            AdminNormalAccount::LOGIN_DATA_USERNAME=>$username,
            AdminNormalAccount::LOGIN_DATA_PASSWORD=>$password
        ]);
    }
}


/**
 * User: sl
 * Date: 2018/4/19
 * Time: 下午2:00
 * Class AdminNormalAccount
 * @package App\Component\Auth\Account
 * @author April2 <ott321@yeah.net>
 * @Bean()
 */
class AdminNormalAccount implements AccountTypeInterface
{
    /**
     * @Inject()
     * @var AdminUserDAO
     */
    protected $dao;

    const ROLE = 'role';

    /**
     * @param array $data
     * @return AuthResult|null|\Swoft\Auth\Bean\AuthResult
     * @throws \Swoft\Db\Exception\DbException
     */
    public function login(array $data):AuthResult
    {
        $username = $data[self::LOGIN_DATA_USERNAME];
        $password = $data[self::LOGIN_DATA_PASSWORD];
        $user = $this->dao::findOneByUsername($username);
        $res = new AuthResult();
        if($user instanceof AdminUserBean && $user->verify($password)){
            $res->setExtendedData([self::ROLE=>$user->getIsAdministrator()]);
            $res->setIdentity($user->getId());
        }
        return $res;
    }

    /**
     * @param string $identity Identity
     *
     * @return bool Authentication successful
     * @throws \Swoft\Db\Exception\DbException
     */
    public function authenticate(string $identity):bool
    {
        return $this->dao::issetUserById($identity);
    }
}


```