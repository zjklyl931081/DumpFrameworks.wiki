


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





-------------------------------------------------------------------
就知道有些事情没那么简单

2017-03-17 14:55:43.426094 IMEI[615:77245] libMobileGestalt MobileGestaltSupport.m:153: pid 615 (IMEI) does not have sandbox access for VasUgeSzVyHdB27g2XpN0g and IS NOT appropriately entitled
2017-03-17 14:55:43.426131 IMEI[615:77245] libMobileGestalt MobileGestalt.c:549: no access to SerialNumber (see <rdar://problem/11744455>)
2017-03-17 14:55:43.426145 IMEI[615:77245] appleIDClientIdentifier- (null)
2017-03-17 14:55:43.426194 IMEI[615:77245] productVersion- 10.0.2
2017-03-17 14:55:43.427100 IMEI[615:77245] libMobileGestalt MobileGestaltSupport.m:153: pid 615 (IMEI) does not have sandbox access for re6Zb+zwFKJNlkQTUeT+/w and IS NOT appropriately entitled
2017-03-17 14:55:43.427127 IMEI[615:77245] libMobileGestalt MobileGestalt.c:549: no access to UniqueDeviceID (see <rdar://problem/11744455>)
2017-03-17 14:55:43.427139 IMEI[615:77245] userAgentHeader- (null)
2017-03-17 14:55:43.427830 IMEI[615:77245] libMobileGestalt MobileGestaltSupport.m:153: pid 615 (IMEI) does not have sandbox access for re6Zb+zwFKJNlkQTUeT+/w and IS NOT appropriately entitled
2017-03-17 14:55:43.427855 IMEI[615:77245] libMobileGestalt MobileGestalt.c:549: no access to UniqueDeviceID (see <rdar://problem/11744455>)
2017-03-17 14:55:43.428484 IMEI[615:77245] libMobileGestalt MobileGestaltSupport.m:153: pid 615 (IMEI) does not have sandbox access for VasUgeSzVyHdB27g2XpN0g and IS NOT appropriately entitled
2017-03-17 14:55:43.428504 IMEI[615:77245] libMobileGestalt MobileGestalt.c:549: no access to SerialNumber (see <rdar://problem/11744455>)

在真机就显示下面这些东西

后来又继续找
 NSBundle *privatePath = [NSBundle bundleWithPath:@"/System/Library/PrivateFrameworks/AppleAccount.framework"];
    if([privatePath load]){
        NSLog(@"我加载好了");
        Class AADeviceInfo = NSClassFromString(@"AADeviceInfo");
 
        NSLog(@"productVersion- %@", [AADeviceInfo valueForKey:@"productVersion"]);
         NSLog(@"userAgentHeader- %@", [AADeviceInfo valueForKey:@"userAgentHeader"]);
        // appleIDClientIdentifier- 57C61460-A28D-4715-B1A1-AE0D32E45A4D
         NSLog(@"appleIDClientIdentifier- %@", [AADeviceInfo valueForKey:@"appleIDClientIdentifier"]);
        NSLog(@"appleIDClientIdentifier- %@", [AADeviceInfo valueForKey:@"apnsToken"]);
        NSLog(@"appleIDClientIdentifier- %@", [AADeviceInfo valueForKey:@"serialNumber"]);
        NSLog(@"productVersion- %@", [AADeviceInfo valueForKey:@"osVersion"]);
        NSLog(@"userAgentHeader- %@", [AADeviceInfo valueForKey:@"udid"]);
        NSLog(@"appleIDClientIdentifier- %@", [AADeviceInfo valueForKey:@"infoDictionary"]);
    }
找了appleIDClientIdentifier 用上了








