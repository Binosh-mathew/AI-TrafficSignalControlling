# Advanced Traffic Monitoring System

An intelligent traffic management system using computer vision and AI for real-time vehicle detection and traffic signal optimization.

## 🚀 Features

- **Real-time Vehicle Detection**: Uses YOLOv8n for fast and accurate vehicle counting
- **Intelligent Traffic Signals**: Dynamic signal timing based on traffic density
- **Web Interface**: User-friendly dashboard for monitoring traffic
- **Multi-direction Support**: Monitors North, South, East, and West traffic flows
- **Image Processing**: Advanced preprocessing for better detection accuracy

## 🛠️ Technology Stack

- **Backend**: Python Flask
- **AI/ML**: YOLOv8 (Ultralytics)
- **Computer Vision**: OpenCV
- **Frontend**: HTML, CSS, JavaScript
- **Deep Learning**: PyTorch

## 📋 Prerequisites

- Python 3.10+
- Virtual Environment
- Webcam or Traffic Camera Images

## 🚀 Quick Start (Easy Setup)

### **Option 1: Automated Setup (Recommended for beginners)**

1. **Clone the repository**:
   ```bash
   git clone https://github.com/aromal0708/Advanced-Driver-Assistance-System.git
   cd AdvancedTrafficMonitoringSystem
   ```

2. **Run automated setup**:
   ```bash
   # For Command Prompt users:
   setup.bat
   
   # For PowerShell users:
   .\setup.ps1
   ```

3. **Start the server**:
   ```bash
   # For Command Prompt users:
   start_server.bat
   
   # For PowerShell users:
   .\start_server.ps1
   ```

4. **Access the application**:
   Open your browser and go to `http://localhost:5000`

### **Option 2: Manual Setup (For experienced users)**

1. **Clone and navigate**:
   ```bash
   git clone https://github.com/aromal0708/Advanced-Driver-Assistance-System.git
   cd AdvancedTrafficMonitoringSystem
   ```

2. **Create virtual environment**:
   ```bash
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Install dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Run the application**:
   ```bash
   .\venv\Scripts\python.exe backend\main.py
   ```

### **🔧 Troubleshooting Setup**

- **Check system requirements**: Run `check_requirements.bat`
- **Python not found**: Install Python 3.10+ from [python.org](https://python.org)
- **Permission issues**: Run as Administrator
- **Port 5000 busy**: Change port in `backend/main.py`

## 📁 Project Structure

```
AdvancedTrafficMonitoringSystem/
├── backend/
│   ├── main.py              # Flask server
│   ├── image_processing.py  # YOLO vehicle detection
│   └── signal_control.py    # Traffic signal logic
├── frontend/
│   ├── index.html          # Main web interface
│   ├── styles.css          # Styling
│   └── app.js              # Frontend logic
├── model/
│   └── yolov8n.pt          # YOLOv8 nano model
├── images/
│   ├── north.jpg           # Sample traffic images
│   ├── south.jpg
│   ├── east.jpg
│   └── west.jpg
├── docs/                   # Documentation
├── tests/                  # Test files
├── venv/                   # Virtual environment
├── setup.bat              # 🚀 Windows setup script
├── setup.ps1              # 🚀 PowerShell setup script
├── start_server.bat        # 🚀 Windows start script
├── start_server.ps1        # 🚀 PowerShell start script
├── check_requirements.bat  # 🔧 System check script
├── requirements.txt        # Python dependencies
├── .gitignore             # Git ignore rules
└── README.md              # This file
```

## 🎯 Usage

1. **Start the server** using the run command above
2. **Upload traffic images** through the web interface
3. **View real-time results**:
   - Vehicle counts for each direction
   - Traffic signal status
   - Processing time and statistics

## 🔧 Configuration

- **Model**: YOLOv8n (optimized for speed and accuracy)
- **Detection Classes**: Cars, Trucks, Buses, Motorcycles, Bicycles
- **Confidence Threshold**: 0.25
- **Image Size**: 640x640 (auto-resized)

## 📊 Performance

- **Speed**: ~150+ FPS on modern hardware
- **Accuracy**: 95%+ vehicle detection rate
- **Memory**: ~6MB model size
- **Latency**: <100ms per image

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Ultralytics for YOLOv8
- OpenCV community
- Flask framework
