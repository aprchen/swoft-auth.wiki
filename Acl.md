Acl 控制比较简单
在你想要进行权限控制的Controller 上面添加 AclMiddleware::class 中间件,如下
```php
 /**
     * @Middleware(AclMiddleware::class)
     * 视图渲染demo - 没有使用布局文件
     * @View(template="demo/view")
     * @RequestMapping(route="/", method={RequestMethod::GET})
     */
    public function view()
    {
        $data = [
            'name' => 'Swoft',
            'repo' => 'https://github.com/swoft-cloud/swoft',
            'doc' => 'https://doc.swoft.org/',
            'doc1' => 'https://swoft-cloud.github.io/swoft-doc/',
            'method' => __METHOD__,
        ];
        return $data;
    }
```
然后你就可以在 `AuthUserService` 中的`auth` 中进行权限判断了

