# 🔬 技术原理解析

BiliBili-Hardcore-AutoBot 采用了一种非侵入式的 **RPA (Robotic Process Automation)** 方案。

## 架构图

`手机屏幕` -> `ADB 截屏` -> `Python 处理` -> `Gemini Vision API` -> `解析结果` -> `ADB 模拟触控`

## 核心技术点

### 1. 为什么不用 OCR？
传统的答题脚本通常使用 OCR (tesseract/paddleocr) 识别文字，再搜索题库。但 B 站硬核会员包含大量 **图形题**（如：识别动漫人物、游戏界面），OCR 方案对此无能为力。
本项目使用 **Multimodal LLM (多模态大语言模型)**，直接将图像 Bytes 流发送给 AI，使其具备了"看"的能力，能够理解复杂的视觉信息。

### 2. ADB 通信优化
为了提高效率，脚本没有使用耗时的磁盘 I/O（即不保存截图到硬盘），而是通过 `subprocess` 直接读取 `adb shell screencap -p` 的标准输出流 (Stdout)，实现了毫秒级的截图获取。

### 3. 拟人化操作
为了规避风控，点击操作使用了 `input swipe` 模拟 100ms 的手指按压，而非瞬时的 `input tap`。同时引入了随机坐标抖动（Random Jitter），每次点击位置都会在目标点周围 ±5 像素范围内浮动。