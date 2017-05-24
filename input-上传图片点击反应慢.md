上传图片我们离不开input元素，如下
```
<input type="file" accept="image/*">
```
有时我们点击上传按钮半天没反应，那是因为accept过滤的太慢了，我们需要把精确的过滤项写出来，如下
```
<input type="file" accept="image/gif,image/jpeg,image/jpg,image/png">
```
这样每次点击就会响应很快    
另外     
在ios高版本capture="camera"会导致直接开启摄像头，不会弹出选择本地相册