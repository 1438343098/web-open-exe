
1. 右键创建 start.bat 快捷方式
2. win+r 输入  shell:startup
3.把start.bat 快捷方式放进去启动文件夹

4.前端网页使用get 的方式调用http://localhost:33228/runExe?index=数字云广播客户端的exe 文件路径 就可以唤起这个应用
示例代码
fetch('http://localhost:33228/runExe?index=G:\\Program Files\\tus\\DBBClient.exe')