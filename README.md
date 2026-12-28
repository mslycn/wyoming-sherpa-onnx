# wyoming-sherpa-onnx stt server for home assistant

A Wyoming protocol Speech-to-Text (STT) server for the funasr speech to text system.

Wyoming Sherpa ONNX is a lightweight Speech-to-Text (STT) server that bridges FunASR ONNX models with the Wyoming protocol, enabling seamless integration with Home Assistant voice assistant.

## What is wyoming-sherpa-onnx stt server?

It provides fast, local, and privacy-friendly speech recognition powered by FunASR ONNX models.

It consists of two parts:

1. Wyoming protocol server – A lightweight Speech-to-Text (STT) server for Home Assistant

2. Models – FunASR ONNX models for smart home control



## Features

- Full Wyoming protocol compliance

- Non-Streaming WebSocket Server

- ASREngine: CPU-only version of sherpa-onnx

- Models: For Chinese users FunASR ONNX models->SenseVoiceSmall->sherpa-onnx-sense-voice-zh-en-ja-ko-yue2025-09-09

## Environment

- ASREngine
  sherpa-onnx
- Models
  - sherpa-onnx-sense-voice-zh-en-ja-ko-yue2025-09-09
 
~~~

voice（ESP32）
    ↓
Assist Pipeline
    ↓
STT（Whisper / Sherpa）-> i am here.
    ↓
LLM（LiteLLM）
    ├─ Ollama（local）
    └─ GitHub Models（fallback）
    ↓
Agent（）
    ↓
Home Assistant Services
    ↓
excute 
    ↓
TTS（Piper）

~~~
  

## Prerequisites

- A Linux machine  with Docker and Docker Compose installed.
- A static local IP address for the host machine. 


## Voice assistant architecture

Stt server can be connected to Home Assistant using the Wyoming protocol.

~~~
            ┌────────────────────────────────────────────────────────────────┐
            │                                                                │
            │  ┌──────────────────────────────────────────────────────────┐  │
            │  │                 voice assistant Integrations             │  │
            │  │        (Device-specific RF codes and entity types)       │  │
            │  │                                                          │  │
            │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │  │
            │  │  │   STT       │  │   TTS       │  │             │  ...  │  │
            │  │  └─────────────┘  └─────────────┘  └─────────────┘       │  │
            │  └───────────────────────┬──────────────────────────────────┘  │
            │                          │ Use                                 │
            │                          ▼                                     │
            │  ┌──────────────────────────────────────────────────────────┐  │
            │  │               Assist Pipeline domain                     │  │
            │  │                                                          │  │
            │  │  • Esp32-s3-box3b                                        │  │
            │  │  • STT（Whisper/ Sherpa）-> i am here                    │  │
            │  │  • Piper                                                 │  │
            │  └──────────────────────────────────────────────────────────┘  │
            │                          │ Implemented by                      │
            │                          ▼                                     │
            │  ┌──────────────────────────────────────────────────────────┐  │
            │  │              Wyoming Integrations                        │  │
            │  │          (Hardware-specific implementations)             │  │
            │  │                                                          │  │
            │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │  │
            │  │  │   ESPHome   │  │  STT        │  │   TTS       │  ...  │  │
            │  │  └─────────────┘  └─────────────┘  └─────────────┘       │  │
            │  └──────────────────────────────────────────────────────────┘  │
            └────────────────────────────────────────────────────────────────┘


~~~
STT and TTS connected in HA via Wyoming Protocol Integration.

## System Architecture

~~~
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│                 │    │  Wyoming protocol│    │   sherpa-onnx   │
│  HA Client      │◄──►│  ASR   Server    │◄──►│   Engine        │
│                 │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │ HA connection    │    │  Model Files    │
                       │  Manager         │    │  • SenseVoice   │
                       │                  │    │  • Silero VAD   │
                       └──────────────────┘    └─────────────────┘

~~~

~~~
User speaks → ESP32 (INMP441 mic) → WiFi → HA Server → Wyoming Sherpa ONNX Server (STT)
    → LLM → TTS → HA Server →Piper(TTS）→ WiFi → ESP32 (MAX98357A) → Speaker
~~~

## Project structre
~~~
wyoming-sherpa-onnx/
├── Dockerfile
├── requirements.txt
├── server.py
├── entrypoint.sh
├── models/
│   └── sherpa-onnx-sense-voice-zh-en-ja-ko-yue2025-09-09
└── .github/
    └── workflows/
        └── docker-publish.yml


Model Hosting & Distribution
   ├── ModelScope
   └── Hugging Face

Inference  Framework
   └──  sherpa

~~~

## How to use

Start using wyoming-funasr-onnx stt server in your home assistant.

Because Home Assistant Container (the Docker version) lacks the Add-on（app） store found in HA OS, you must deploy it as its own standalone Docker container alongside your HA container.

step 1. Pull the Docker Image 
~~~
docker pull ghcr.io/mslycn/wyoming-sherpa-onnx:latest
~~~

step 2. download pre-trained  model(SenseVoice)

Create Necessary Folders 

~~~
mkdir -p funasr-wyoming-sherpa-onnx
~~~

~~~
cd /funasr-wyoming-sherpa-onnx

wget https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2025-09-09.tar.bz2
tar xvf sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2025-09-09.tar.bz2
rm sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2025-09-09.tar.bz2

~~~

step 3.  Run the Container 

Docker run

~~~
docker run -d \
  --name wyoming-sherpa-onnx \
  -p 10300:10300 \
  ghcr.io/mslycn/wyoming-sherpa-onnx:latest

~~~

Start  the server to expose an endpoint, for example, http://127.0.0.1:10300, for Home Assistant to connect to.

step 4. Integration Method

Wyoming protocol Integration with Home Assistant 

step 5. Voice Assistant

##  put it all together, here is what I have, which seems to work:

voice assistant
~~~
ASR Client : Esp32-s3-box3b
stt        :
tts        : piper
wakeupword :  on device Esp32-s3-box3b

~~~


## Docker Image  Debug

~~~
docker pull ghcr.io/mslycn/wyoming-sherpa-onnx:main
~~~

~~~
docker run -it -p 10300:10300 -v /path/to/local/data:/data ghcr.io/mslycn/wyoming-sherpa-onnx:main \
    --model SenseVoiceSmall --language zh
~~~

~~~
docker run -d \
  --name "funasr" \
  -v /funasr-wyoming-sherpa-onnx/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2025-09-09:/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2025-09-09 \
  -p 10900:10900 \
  ghcr.io/mslycn/wyoming-sherpa-onnx:main
~~~

## Developer Documentation

Please view the [documentation guide](https://github.com/mslycn/wyoming-sherpa-onnx/tree/main/docs) for details.

### Dockerfile

Install system dependencies

~~~
# install the Python package sherpa-onnx
pip3 install sherpa-onnx sherpa-onnx-bin

# Wyoming Protocol
pip3 install wyoming==1.8.0

# Audio Processing
pip3 install numpy==2.4.2
~~~

### changelog

20260605
~~~

2026-06-13 23:34:04.746 - INFO - wyoming-funasr-onnx - Sherpa-ONNX Version: 1.12.23
2026-06-13 23:34:04.746 - INFO - wyoming-funasr-onnx - 2026-06-13 23:34:04.746 - start excute sherpa-onnx
2026-06-13 23:34:04.746 - INFO - wyoming-funasr-onnx - Loading Sherpa-ONNX model from /sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2025-09-09
加载模型SenseVoiceSmall耗时 7688.25 毫秒
2026-06-13 23:34:12.435 - INFO - wyoming-funasr-onnx - Wyoming Sherpa-ONNX Server started on port 10900


~~~~


useful links

**ASR Engine**

Install the Python package sherpa-onnx 

https://k2-fsa.github.io/sherpa/onnx/python/install.html#method-1-from-pre-compiled-wheels-cpu-only

- sherpa-onnx version

https://github.com/k2-fsa/sherpa-onnx/releases

**ASR Model**

- download model (sense-voice small)

https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models

https://k2-fsa.github.io/sherpa/onnx/sense-voice/index.html

Qwen Audio Model repositories

https://github.com/QwenAudio/SenseVoice

- download sherpa-onnx » VAD » silero-vad model

https://k2-fsa.github.io/sherpa/onnx/vad/silero-vad.html#download-models-files

**Wyoming protocol**

https://github.com/mawwalker/stt-server

AudioChunk Event

https://github.com/ptbsare/sherpa-onnx-tts-stt

- Wyoming protocol server and client examples

https://julianbei.github.io/wyoming/07-examples/#intent-recognition

