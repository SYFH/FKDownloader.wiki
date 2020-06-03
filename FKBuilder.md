构建者主要负责创建任务, 设定任务的基本信息等.    
    
使用链接进行构建    
```
FKBuilder *builder = [FKBuilder buildWithURL:@"Download URL"];
```    

配置下载类型, 支持前台下载和后台下载, 默认为后台下载    
```
builder.downloadType = FKDownloadBackground;
```     

对下载链接进行预处理, 这一步主要流程为:    
1. 创建下载任务对应的文件夹与信息描述文件    
2. 生成内部使用的唯一任务编号    
3. 将任务放入内部缓存    

```
[builder prepare];
```    

FKDownloader 的每一个任务都对应一个本地信息文件, 当 App 因为重启等原因丢失内存缓存时, 一些信息获取逻辑会在控制台提示任务不存在等信息, 这时就需要手动执行上述流程, 使任务信息加载到内存中. 该场景可在 Demo 中下载信息列表界面中, 每个 Cell 赋值 URL 时看到.