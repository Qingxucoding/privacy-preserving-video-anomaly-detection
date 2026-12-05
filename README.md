# 视频隐私预处理｜人脸区域模糊

一个基于 Python 和 OpenCV 的离线视频预处理原型。它逐帧检测人脸候选区域，对检测框内的像素做高斯模糊，再写出处理后的视频，供后续视频分析使用。

## 处理流程

1. 用 OpenCV 读取视频帧，对 YUV 的亮度通道做直方图均衡化。
2. 使用 OpenCV DNN 加载预训练的 Caffe SSD 人脸检测器，将满足置信度阈值的检测框映射回原始帧坐标。
3. 对检测框内的区域应用高斯模糊，将处理后的帧写入输出视频。

## 工程实践

负责树莓派采集端的实验环境和客户端配置，搭建摄像头与硬件测试环境，并参与视频模糊模块联调。仓库展示离线帧处理流程，树莓派用于项目的采集端实验。

## 查看代码与输入

主入口是 [`blur/blur.py`](blur/blur.py)。Caffe 配置和权重在 [`blur/DNN/`](blur/DNN/)，源自 OpenCV 的人脸检测示例。TensorFlow 检测、MTCNN 和摄像头采集脚本保存在同一目录，作为早期实验记录。 [OpenCV 模型配置](https://github.com/opencv/opencv/blob/4.x/samples/dnn/face_detector/deploy.prototxt) · [OpenCV Caffe 权重](https://github.com/opencv/opencv_3rdparty/blob/b2bfc75f6aea5b1f834ff0f0b865a7c18ff1459f/res10_300x300_ssd_iter_140000.caffemodel)

从仓库根目录进入 `blur/`，安装 Python 依赖后运行主脚本。

```bash
cd blur
python -m pip install opencv-python numpy tqdm
python blur.py
```

脚本读取 [`input_video.avi`](blur/input_video.avi)，输出 `output_blurred.avi`。[`test.mp4`](blur/test.mp4) 是同一输入样例的历史命名，文件实际使用 AVI 容器。两份原片用于查看输入，处理效果以运行生成的输出为准。

模糊范围取决于检测框，小尺寸、侧脸或遮挡情况下可能漏检。将视频用于分享或后续分析前，应检查输出中是否还有可识别区域。
