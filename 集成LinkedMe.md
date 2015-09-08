## 集成LinkedMe的主要包括两个环节：

（一）提供APP的相关信息；

（二）集成SDK，掌握LinkedMe的API；

### （一）提供APP的相关信息；
1. 提供APP的开发包名
       LinkedMe由APP的包名生成唯一的APP_ID，用来区分不同的APP应用。例如LinkedMeSample的开发报名为com.microquation.LinkedMeSample.
2. App Store的下载地址
       LinkedMe在判断手机没有安装应用时，直接跳转到App store的产品详情页下载。
3. 注册App的URL_Scheme
       在工程info.plist文件中定义键值，具体如下图所示：

   备注:首先，添加URL types键值；其次，再添加任意字符串的URL Scheme键值对，例如:linkeme。