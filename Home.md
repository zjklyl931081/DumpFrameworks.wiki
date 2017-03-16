


1、导出的文件在/Users/tron_coco/Headers 目录下 tron_coco为用户名

2、导出xcode 全部搜索你要的关键字

3、项目中使用私有api

4、采用NSBundle获取私有框架的framework模型

    NSBundle *a = [NSBundle bundleWithPath:@"System/Library/PrivateFrameworks/FMCore.framework"];
    if([a load]){
        NSLog(@"我加载好了");
         Class FMSystemInfo = NSClassFromString(@"FMSystemInfo_ios"); // 获取指定所有用到的类
  
        /*
            这里要采用kvc模式进行获取。对每个属性都采用kvc
          */
        id fm = [FMSystemInfo valueForKey:@"sharedInstance"]; 
        NSLog(@"%@",fm);
        NSLog(@"btMacAddress- %@", [fm valueForKey:@"btMacAddress"]);
        NSLog(@"wifiMacAddress- %@", [fm valueForKey:@"wifiMacAddress"]);
        NSLog(@"ecid- %@", [fm valueForKey:@"ecid"]);
        NSLog(@"meid- %@", [fm valueForKey:@"meid"]);
        NSLog(@"imei- %@", [fm valueForKey:@"imei"]);
        NSLog(@"serialNumber- %@", [fm valueForKey:@"serialNumber"]);
        NSLog(@"deviceModelName- %@", [fm valueForKey:@"deviceModelName"]);
        NSLog(@"deviceName- %@", [fm valueForKey:@"deviceName"]);
        NSLog(@"deviceUDID- %@", [fm valueForKey:@"deviceUDID"]);
        NSLog(@"osBuildVersion- %@", [fm valueForKey:@"osBuildVersion"]);
        NSLog(@"osVersion- %@", [fm valueForKey:@"osVersion"]);
        NSLog(@"deviceClass- %@", [fm valueForKey:@"deviceClass"]);
        NSLog(@"productName- %@", [fm valueForKey:@"productName"]);
        NSLog(@"productType- %@", [fm valueForKey:@"productType"]);

  
    }

参考git:https://github.com/zjklyl931081/iOS-Runtime-Headers