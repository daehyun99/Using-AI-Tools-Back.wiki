# ENV
## 디렉토리 구조
```
app
├─common
│  └─config.py
├─errors
│  └─exceptions.py
├─routes
│  ├─VideoManager.py
│  ├─Translater.py
│  └─PipeLine.py
├─services
│  ├─videomanage.py
│  └─llm_models.py
├─temp
│  ├─docs.py
│  └─videos.py
└─main.py
```

## 환경설정
- [FFmpeg 설치 필요](https://www.ffmpeg.org/download.html)
```sh
# 가상환경 생성
conda create -n AI-tools python=3.10

# 가상환경 활성화
conda activate AI-tools

# 패키지 설치
pip install -y python-dotenv uvicorn fastapi pdf2zh openai-whisper python-docx yt_dlp ffmpeg
# (or) pip install -r requirements.txt
```

## .env 생성 및 설정
```
DEEPL_API_KEY = ""

OPENAI_API_KEY = ""

PYTHON_DONT_WRITE_BYTECODE = "True"

ENV = "development"

VIDEO_SAVE_PATH = ""app/tmp/videos/""

DOCS_SAVE_PATH = "app/tmp/docs/"

whisperAI_MODEL_NAME = "tiny"

PYTHON_DONT_WRITE_BYTECODE = "true"
```

### 실행
```cmd
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

- 도커 배포
```cmd
docker build -t [Docker 계정]/fastapi-server:latest --load .

docker run -d -p 8000:8000 [Docker 계정]/fastapi-server:latest
```