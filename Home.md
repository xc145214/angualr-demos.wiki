
# angularjs 路由如何禁止缓存

angular默认的模板加载都会被缓存起来，使用的缓存服务是$tempalteCache, 发送模板请求的服务是$templateRequest，你可以有两种方案：

1. 每次发送$http请求模板完成后，你调用`$tempalteCache.remove(url) `或`removeAll`清除所有模板缓存
2. 使用$provide.decorator改写原生的$templateRequest，禁掉缓存，$templateRequest的源码，你可以看到它默认使用$tempalteCache作为缓存，你可以去掉它

参考:在controller中：
```
    /**
     * 监控路由变化
     */
    $rootScope.$on('$locationChangeStart', function () {
        //console.log('$locationChangeStart');
       $templateCache.removeAll();//删除缓存
    });
```