1. 首先需要配置android的sdk的环境变量，path里面添加..sdk/platform-tools和..sdk/tools
2. cmd打开终端
3. 查看手机终端 adb devices 
4. 如果只有一个终端， adb install [apk完整路径] 即可安装
5. 如果多个终端， adb -s [设备名称] install [apk完整路径] 即可安装
