配置类, 负责配置下载中所需要的参数, 最好在应用启动后立即配置.    

配置最大下载数量, 默认 3, 设定范围 1 ~ 6    
```
[FKConfigure configure].maxAction = 3;
```   

配置信息分发速率, 默认 5 倍, 最小 1 倍, 最大 10 倍, 1 倍为 0.2 秒    
```
[FKConfigure configure].distributeSpeed = 5;
```    

配置 NSURLSessionConfiguration, 包含 `Background Session` 和 `Foreground Session`. 鉴于系统类中包含了新的特性, 所以配置相关都在一个模版上进行配置, FKDownloader 会以此模版进行配置 Session, 其中 `allowsCellularAccess` 为默认开启    
```
[FKConfigure configure].templateBackgroundConfiguration.allowsCellularAccess = NO;
[FKConfigure configure].templateForegroundConfiguration.allowsCellularAccess = NO;
```    

配置后台下载的系统回调, 此方法在 `-[AppDelegate application:handleEventsForBackgroundURLSession:completionHandler]` 中使用    
```
- (void)application:(UIApplication *)application handleEventsForBackgroundURLSession:(NSString *)identifier completionHandler:(void (^)(void))completionHandler {
    if ([identifier isEqualToString:[FKConfigure configure].backgroundSessionIdentifier]) {
        [FKConfigure configure].completionHandler = completionHandler;
    }
}
```    

配置完成后, 使配置生效    
```
[[FKConfigure configure] takeSession];
```    

FKDownloader 采用计时器执行轮询执行任务, 间隔 1s, 默认情况下, 该计时器不会激活, 需要现式激活后才可进行任务    
```
[[FKConfigure configure] activateQueue];
```   