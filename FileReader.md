# FileReader
## 事件
* onload ：文件成功读完时触发
* onloadend ：文件读完时触发，无论成功与否
* onloadstart ：开始读取文件时触发
* onprogress ：文件读取中，常用于获取读取进度
* onabort ：文件读取操作中断
* onerror ：文件读取出错
## 属性
* result ：读取到的文件内容，当读取操作完成后生效
* readyState ：FileReader对象的当前状态
* error ：出错时的错误信息
## 方法
* abort ：中断文件读取操作
* readAsBinaryString ：将文件内容读取为二进制格式
* readAsDataURL ：将文件内容读取为DataURL格式，通常所说的base64格式
* readAsText ：将文件内容读取为文本