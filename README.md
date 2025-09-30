本项目结构如下：
project/
│
├─ app.py #主程序入口
├─ utils/
│ ├─ init.py
│ └─ baidu_transcriber.py #调用百度语音识别API
│
├─ templates/
│ └─ index.html #web前端
│
├─ samples/
│ └─ samples1.m4a #示例1（今天天气真好）
│ └─ samples2.wav #示例2 （123456789）
│
├─ requirements.txt #项目依赖
├─ .env #环境变量，存放API密钥
└─ ffmpeg.exe #音频处理工具

环境配置：

首次使用时，请先创建虚拟环境并安装依赖：

# 1. 克隆仓库
git clone https://github.com/8me4ever/project.git
cd project

# 2. 创建虚拟环境
python -m venv venv

# 3. 激活虚拟环境
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

# 4. 安装依赖
pip install -r requirements.txt


运行主程序
python app.py
