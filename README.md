PokerEye: AI-Powered Poker Hand Recognition System

PokerEye is an innovative solution that leverages AI and computer vision to recognize poker hands in real-time. Designed to enhance poker gameplay, this system automates hand identification, improves accuracy, and reduces mental fatigue for players, allowing them to focus on strategy.

🎯 Project Objectives

    •    Real-Time Recognition: Automate the detection of standard poker hand combinations using video streams.
    •    Enhanced Accuracy: Use AI models trained on diverse poker card datasets to minimize errors.
    •    User-Friendly Design: Provide a seamless interface for real-time feedback on identified poker hands.
    •    Educational Application: Serve as a learning tool for poker enthusiasts to understand hand rankings and strategies.

🛠️ Features

    •    Real-Time Hand Detection: Recognizes poker hands using a live video feed.
    •    High Accuracy: Powered by YOLOv8 and OpenCV for precise identification.
    •    User Interface: Displays hand combinations and rankings intuitively.
    •    Data Storage: MongoDB integration for storing hand data and analysis.

🧰 Tech Stack

    •    Programming Language: Python
    •    Deep Learning Frameworks: YOLOv8, PyTorch
    •    Computer Vision Tools: OpenCV, CVZone
    •    Database: MongoDB (via PyMongo)
    •    Development Environment: PyCharm, Google Colab, Jupyter Notebook

🖥️ System Architecture

    1.    Video Capture Module: Captures live video from a webcam.
    2.    AI Model: Processes video frames to detect poker hands.
    3.    User Interface: Displays detected hands in real-time.
    4.    Database: Stores hand data for later use.

 (Add a link or image here if applicable)

🧠 项目原理解析

    1.    实时视觉流水线（`PokerEye/PokerHandDetector.py`）：OpenCV 以 1280×720 分辨率采集摄像头画面，YOLOv8 自定义权重 `Yolo-Weights/playingCards.pt` 在每帧上推理 52 张牌面；只保留置信度 > 0.8 的检测结果并用 `set()` 去重，凑够 5 张唯一牌后触发后续推理与显示。
    2.    牌型推理（`PokerEye/PokerHandFunction.py`）：将字符串牌面（如 `10H`、`AS`）解析成数值点数与花色，处理 A/K/Q/J 的权重，再依次判断皇家同花顺、同花顺、四条、葫芦、同花、顺子、三条、两对、对子与高牌，并返回文字结果供 UI/数据库使用。
    3.    数据持久化（`PokerEye/MongoDBTest.py`）：默认连接本地 MongoDB（库 `PokerEyeTest`），对 Hand + Combinations 建唯一索引，`mongoDataBaseUpdater` 会把牌型名称、具体组合、分数和时间戳写入数据库，重复组合则更新已有记录；`Database/pkdb1/` 提供了示例数据文件。
    4.    可视化与辅助脚本：主循环用 `cvzone` 绘制品牌信息、检测框、置信度及手牌提示；`RunningYolo/` 与 `WebCamYolo/` 目录内的脚本可用于验证 YOLO 环境与摄像头推理流程；`PokerEye/Check.py` 则演示 MongoDB 的插入/更新逻辑。

🚀 Installation

Prerequisites

    •    Python 3.10+
    •    A CUDA-compatible GPU for training (optional for inference)
    •    MongoDB installed locally or accessible remotely

Setup Instructions

    1.    Clone the Repository:

git clone [https://github.com/aydiegithub/pokereye.git](https://github.com/aydiegithub/ai_poker_hand_detector/)


    2.    Install Dependencies:

pip install -r requirements.txt


    3.    Set Up MongoDB:
    •    Start your MongoDB server.
    •    Update connection details in MongoDBTest.py if needed.
    4.    Run the Application:

python PokerEyeDetector.py

🧪 Testing and Evaluation

    •    Accuracy: Validated on a dataset of 42,000 poker card images with a high confidence score.
    •    Stress Testing: Evaluated under various lighting conditions, camera angles, and dynamic scenarios.

📚 Future Enhancements

    •    Support for Texas Hold’em and Omaha poker variants.
    •    Mobile application for on-the-go hand recognition.
    •    Multi-player hand tracking and analysis.
    •    Ethical safeguards to prevent misuse in online gaming.

📜 License

This project is licensed under the MIT License.

👨‍💻 Contributors

    •    Aditya Dinesh K - Project Lead

📧 Contact

    •    Website: aydie.in
    •    Email: business@aydie.in

Feel free to reach out with suggestions or contributions!
