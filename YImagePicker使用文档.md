<!-- TOC -->
- [小红书图片选择器](#小红书图片选择器)
    - [属性配置](#属性配置)
    - [自定义交互层ICropPickerBindPresenter](#自定义交互层icroppickerbindpresenter)
    - [自定义UI样式CropUiConfig](#自定义ui样式cropuiconfig)
    - [Activity样式](#Activity样式)
    - [Fragment样式](#Fragment样式)
- [微信图片选择器](#微信图片选择器)
    - [属性配置](#属性配置)
    - [自定义交互层IMultiPickerBindPresenter](#自定义交互层imultipickerbindpresenter)
    - [自定义UI样式PickerUiConfig](#自定义ui样式pickeruiconfig)
    - [Activity样式](#Activity样式)
    - [Fragment样式](#Fragment样式)
- [调用预览](#调用预览)
    - [普通预览](#普通预览)
    - [编辑预览](#编辑预览)
- [调用单图剪裁](#调用单图剪裁)
    - [设置剪裁比例](#设置剪裁比例)
    - [设置圆形剪裁](#设置圆形剪裁)
- [调用拍照](#调用拍照)
- [调用拍照并剪裁](#调用拍照并剪裁)
- [设置选择器调用失败回调](#设置选择器调用失败回调)
<!-- /TOC -->

## 小红书图片选择器
### 属性配置
```java
ImagePicker.withMulti(new WXImgPickerPresenter())
            .setMaxCount(9)//设置选择的最大数
            .setColumnCount(4)//设置列数
            .mimeType(MimeType.ofAll())//设置要加载的文件类型，可指定单一类型
            .filterMimeType(MimeType.GIF)//设置需要过滤掉加载的文件类型
            .showCamera(true)//显示拍照
            .setVideoSinglePick(true)//设置视频单选
            .setSinglePickImageOrVideoType(true)//设置图片和视频单一类型选择
            .setMaxVideoDuration(2000L)//设置视频可选取的最大时长
            .setLastImageList(null)//设置上一次操作的图片列表，下次选择时默认恢复上一次选择的状态
            .setShieldList(null)//设置需要屏蔽掉的图片列表，下次选择时已屏蔽的文件不可选择
            .pick(this, new OnImagePickCompleteListener() {
                @Override
                public void onImagePickComplete(ArrayList<ImageItem> items) {
                    //图片选择回调，主线程
                }
            });
```
### 自定义交互层ICropPickerBindPresenter
### 自定义UI样式CropUiConfig
### Activity样式
### Fragment样式
## 微信图片选择器
### 属性配置
### 自定义交互层IMultiPickerBindPresenter
### 自定义UI样式PickerUiConfig
### Activity样式
### Fragment样式
## 调用预览
### 普通预览
### 编辑预览
## 调用单图剪裁
### 设置剪裁比例
### 设置圆形剪裁
## 调用拍照
## 调用拍照并剪裁
## 设置选择器调用失败回调