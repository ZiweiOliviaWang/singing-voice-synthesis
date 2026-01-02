# 歌声生成应用（MVP）技术实现规格说明书

| 项目信息 | |
|---------|---|
| **文档类型** | 技术实现规格 (Implementation SPEC) |
| **关联需求文档** | requirements.md v1.1 |
| **目标读者** | 后端工程师 / 前端工程师 / DevOps |
| **版本** | v1.0 |
| **创建日期** | 2025-01-02 |
| **文档状态** | 待开发 |

---

## 文档说明

本文档基于《requirements.md v1.1》编写，为开发团队提供详细的技术实现指南。包含：
- 后端实现规范与代码示例
- 前端实现规范与代码示例
- API 接口实现细节
- 数据存储设计
- 开发工作流程

---

## 目录

1. [技术架构实现](#1-技术架构实现)
2. [后端实现规范](#2-后端实现规范)
3. [前端实现规范](#3-前端实现规范)
4. [API 接口实现](#4-api-接口实现)
5. [数据存储设计](#5-数据存储设计)
6. [配置管理](#6-配置管理)
7. [开发工作流程](#7-开发工作流程)
8. [测试实现](#8-测试实现)
9. [部署实施](#9-部署实施)

---

## 1. 技术架构实现

### 1.1 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                      Presentation Layer                      │
│                         (API Routes)                         │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────┴────────────────────────────────┐
│                      Business Logic Layer                    │
│                    (Services / Use Cases)                    │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────┴────────────────────────────────┐
│                       Infrastructure Layer                    │
│              (Model / Audio / File / Logging)                │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 目录结构实现

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                          # 应用入口
│   │
│   ├── api/                             # API 路由层
│   │   ├── __init__.py
│   │   ├── deps.py                      # 依赖注入
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── router.py                # 路由聚合
│   │       ├── generate.py              # 生成接口
│   │       ├── tasks.py                 # 任务查询
│   │       └── health.py                # 健康检查
│   │
│   ├── core/                            # 核心配置
│   │   ├── __init__.py
│   │   ├── config.py                    # 配置类
│   │   ├── security.py                  # 安全相关
│   │   └── logging.py                   # 日志配置
│   │
│   ├── models/                          # 数据模型
│   │   ├── __init__.py
│   │   └── schemas.py                   # Pydantic 模型
│   │
│   ├── services/                        # 业务逻辑层
│   │   ├── __init__.py
│   │   ├── generate_service.py          # 生成服务（编排器）
│   │   ├── audio_service.py             # 音频处理
│   │   ├── pitch_service.py             # Pitch 提取
│   │   ├── text_service.py              # 文本处理
│   │   └── model_service.py             # 模型管理
│   │
│   ├── infrastructure/                  # 基础设施层
│   │   ├── __init__.py
│   │   ├── audio.py                     # 音频 I/O
│   │   ├── midi.py                      # MIDI 解析
│   │   ├── storage.py                   # 文件存储
│   │   └── model_loader.py              # 模型加载器
│   │
│   └── utils/                           # 工具函数
│       ├── __init__.py
│       ├── file_utils.py                # 文件工具
│       ├── validators.py                # 验证器
│       └── constants.py                 # 常量定义
│
├── tests/                               # 测试
│   ├── __init__.py
│   ├── conftest.py                      # pytest 配置
│   ├── unit/                            # 单元测试
│   ├── integration/                     # 集成测试
│   └── fixtures/                        # 测试数据
│
├── models/                              # 模型文件
│   └── .gitkeep
│
├── outputs/                             # 输出目录
│   └── .gitkeep
│
├── uploads/                             # 上传临时目录
│   └── .gitkeep
│
├── requirements.txt
├── .env.example
└── README.md
```

---

## 2. 后端实现规范

### 2.1 核心配置实现

**文件**: `app/core/config.py`

```python
from pydantic_settings import BaseSettings
from typing import List
import os

class Settings(BaseSettings):
    """应用配置"""

    # 服务配置
    APP_NAME: str = "歌声生成应用 MVP"
    APP_VERSION: str = "1.0.0"
    HOST: str = "0.0.0.0"
    PORT: int = 8000
    DEBUG: bool = False
    ENVIRONMENT: str = "development"

    # 模型配置
    MODEL_PATH: str = "./models/checkpoint.pth"
    CONFIG_PATH: str = "./models/config.json"
    MODEL_PRELOAD: bool = True
    MODEL_DEVICE: str = "cuda"  # 或 "cpu"

    # 推理参数（固定）
    SPEAKER_ID: int = 0
    NOISE_SCALE: float = 0.667
    NOISE_SCALE_W: float = 0.8
    LENGTH_SCALE: float = 1.0
    SAMPLING_RATE: int = 44100

    # 文件配置
    UPLOAD_DIR: str = "./uploads"
    OUTPUT_DIR: str = "./outputs"
    MAX_FILE_SIZE: int = 10485760  # 10MB
    ALLOWED_EXTENSIONS: List[str] = [".mid", ".midi", ".wav", ".mp3"]
    FILE_RETENTION_HOURS: int = 24

    # 任务配置
    TASK_TIMEOUT: int = 90  # 秒
    MAX_CONCURRENT_TASKS: int = 1

    # 日志配置
    LOG_LEVEL: str = "INFO"
    LOG_FORMAT: str = "json"  # 或 "text"

    # CORS 配置
    CORS_ORIGINS: List[str] = [
        "http://localhost:3000",
        "http://localhost:5173",
    ]

    class Config:
        env_file = ".env"
        case_sensitive = True

# 全局配置实例
settings = Settings()
```

### 2.2 数据模型实现

**文件**: `app/models/schemas.py`

```python
from pydantic import BaseModel, Field, field_validator
from typing import Optional, List
from enum import Enum
from datetime import datetime
import uuid

# ============================================================================
# 枚举定义
# ============================================================================

class TaskStatus(str, Enum):
    """任务状态枚举"""
    PENDING = "pending"
    PROCESSING = "processing"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"

class MelodyFormat(str, Enum):
    """旋律文件格式"""
    MIDI = "midi"
    WAV = "wav"
    MP3 = "mp3"

# ============================================================================
# 请求模型
# ============================================================================

class GenerateRequest(BaseModel):
    """生成请求"""
    lyrics: str = Field(
        ...,
        min_length=1,
        max_length=2000,
        description="歌词文本，1-2000字符"
    )
    melody_format: MelodyFormat
    melody_filename: str

    @field_validator('lyrics')
    @classmethod
    def validate_lyrics(cls, v: str) -> str:
        """验证歌词"""
        if not v or not v.strip():
            raise ValueError("歌词不能为空")
        # 移除首尾空白
        return v.strip()

# ============================================================================
# 响应模型
# ============================================================================

class GenerateData(BaseModel):
    """生成结果数据"""
    task_id: str
    audio_url: Optional[str] = None
    duration: Optional[float] = None
    estimated_time: Optional[int] = None

class ResponseModel(BaseModel):
    """统一响应模型"""
    code: int
    status: str
    data: Optional[dict] = None
    message: str
    details: Optional[dict] = None
    request_id: Optional[str] = None
    timestamp: datetime = Field(default_factory=datetime.utcnow)

class TaskData(BaseModel):
    """任务数据"""
    task_id: str
    status: TaskStatus
    progress: int = Field(ge=0, le=100)
    created_at: datetime
    updated_at: datetime
    error_code: Optional[int] = None
    error_message: Optional[str] = None
    result_url: Optional[str] = None

class HealthData(BaseModel):
    """健康检查数据"""
    status: str
    model_loaded: bool
    gpu_available: bool
    gpu_memory_used: Optional[str] = None
    version: str

# ============================================================================
# 内部模型
# ============================================================================

class ModelInput(BaseModel):
    """模型输入（内部使用）"""
    text: List[str]
    text_lengths: List[int]
    pitch: List[float]  # 简化，实际是 numpy array
    pitch_lengths: int
    speaker_id: int = 0

class TaskInfo(BaseModel):
    """任务信息（内部使用）"""
    task_id: str
    status: TaskStatus
    progress: int
    lyrics: str
    melody_path: str
    melody_format: MelodyFormat
    created_at: datetime
    updated_at: datetime
    error_code: Optional[int] = None
    error_message: Optional[str] = None
    result_path: Optional[str] = None
```

### 2.3 错误处理实现

**文件**: `app/core/exceptions.py`

```python
from typing import Optional, Dict, Any

class AppException(Exception):
    """应用异常基类"""

    def __init__(
        self,
        code: int,
        message: str,
        http_status: int = 400,
        details: Optional[Dict[str, Any]] = None
    ):
        self.code = code
        self.message = message
        self.http_status = http_status
        self.details = details
        super().__init__(self.message)

# ============================================================================
# 业务异常
# ============================================================================

class LyricsEmptyException(AppException):
    """歌词为空"""
    def __init__(self, details: Optional[Dict] = None):
        super().__init__(
            code=1001,
            message="歌词不能为空",
            http_status=400,
            details=details
        )

class LyricsTooLongException(AppException):
    """歌词过长"""
    def __init__(self, length: int):
        super().__init__(
            code=1008,
            message=f"歌词过长，当前{length}字符，最多2000字符",
            http_status=400,
            details={"current_length": length, "max_length": 2000}
        )

class MelodyMissingException(AppException):
    """旋律文件缺失"""
    def __init__(self):
        super().__init__(
            code=1002,
            message="请上传旋律文件",
            http_status=400
        )

class InvalidFormatException(AppException):
    """不支持的文件格式"""
    def __init__(self, filename: str):
        super().__init__(
            code=1003,
            message=f"不支持的文件格式: {filename}",
            http_status=415,
            details={"allowed_formats": [".mid", ".midi", ".wav", ".mp3"]}
        )

class FileTooLargeException(AppException):
    """文件过大"""
    def __init__(self, size: int):
        super().__init__(
            code=1004,
            message=f"文件过大，当前{size//1024//1024}MB，最多10MB",
            http_status=413,
            details={"current_size_mb": size//1024//1024, "max_size_mb": 10}
        )

class PitchExtractionException(AppException):
    """Pitch 提取失败"""
    def __init__(self, reason: str = "无法从音频中提取音高信息"):
        super().__init__(
            code=1005,
            message=reason,
            http_status=500
        )

class ModelInferenceException(AppException):
    """模型推理失败"""
    def __init__(self, reason: str = "模型推理失败"):
        super().__init__(
            code=1006,
            message=reason,
            http_status=500
        )

class AudioGenerationException(AppException):
    """音频生成失败"""
    def __init__(self, reason: str = "音频生成失败"):
        super().__init__(
            code=1007,
            message=reason,
            http_status=500
        )

class TaskNotFoundException(AppException):
    """任务不存在"""
    def __init__(self, task_id: str):
        super().__init__(
            code=1011,
            message=f"任务不存在: {task_id}",
            http_status=404
        )

class ServiceUnavailableException(AppException):
    """服务不可用"""
    def __init__(self, reason: str = "服务暂时不可用"):
        super().__init__(
            code=1012,
            message=reason,
            http_status=503
        )
```

### 2.4 服务层实现

**文件**: `app/services/generate_service.py`

```python
import asyncio
from datetime import datetime
from typing import Optional
import uuid

from app.models.schemas import TaskInfo, TaskStatus, GenerateRequest, MelodyFormat
from app.services.audio_service import AudioService
from app.services.pitch_service import PitchService
from app.services.text_service import TextService
from app.services.model_service import ModelService
from app.infrastructure.storage import FileStorage
from app.core.exceptions import (
    PitchExtractionException,
    ModelInferenceException,
    AudioGenerationException,
)
from app.core.logging import get_logger
from app.core.config import settings

logger = get_logger(__name__)

class GenerateService:
    """生成服务 - 核心业务编排"""

    def __init__(
        self,
        audio_service: AudioService,
        pitch_service: PitchService,
        text_service: TextService,
        model_service: ModelService,
        storage: FileStorage,
    ):
        self.audio_service = audio_service
        self.pitch_service = pitch_service
        self.text_service = text_service
        self.model_service = model_service
        self.storage = storage
        # 内存中的任务存储（MVP 阶段）
        self._tasks: dict[str, TaskInfo] = {}
        # 锁，确保单任务执行
        self._lock = asyncio.Lock()

    async def generate(self, request: GenerateRequest) -> TaskInfo:
        """
        执行生成任务

        流程：
        1. 验证请求
        2. 创建任务
        3. 提取 Pitch
        4. 处理歌词
        5. 模型推理
        6. 保存结果
        """
        # 检查并发
        if self._has_running_task():
            raise ServiceUnavailableException("有任务正在执行，请稍后再试")

        async with self._lock:
            # 创建任务
            task_id = uuid.uuid4().hex
            task = TaskInfo(
                task_id=task_id,
                status=TaskStatus.PENDING,
                progress=0,
                lyrics=request.lyrics,
                melody_path="",  # 稍后设置
                melody_format=request.melody_format,
                created_at=datetime.utcnow(),
                updated_at=datetime.utcnow(),
            )
            self._tasks[task_id] = task

            try:
                # 更新状态为处理中
                task.status = TaskStatus.PROCESSING
                task.progress = 1
                task.updated_at = datetime.utcnow()
                logger.info(f"Task {task_id} started")

                # 步骤1: 验证并保存上传文件
                task.progress = 5
                melody_path = await self._save_melody_file(
                    request.melody_filename,
                    request.melody_format,
                    task_id
                )
                task.melody_path = melody_path

                # 步骤2: 提取 Pitch (5-30%)
                task.progress = 10
                pitch = await self._extract_pitch(task)

                # 步骤3: 处理歌词 (30-40%)
                task.progress = 31
                processed_text = await self._process_text(request.lyrics)

                # 步骤4: 模型推理 (40-90%)
                task.progress = 41
                audio_data = await self._run_inference(
                    processed_text,
                    pitch,
                    task
                )

                # 步骤5: 保存结果 (90-99%)
                task.progress = 91
                result_path = await self._save_result(audio_data, task_id)

                # 完成
                task.status = TaskStatus.COMPLETED
                task.progress = 100
                task.result_path = result_path
                task.updated_at = datetime.utcnow()
                logger.info(f"Task {task_id} completed")

                return task

            except Exception as e:
                task.status = TaskStatus.FAILED
                task.progress = 0
                task.updated_at = datetime.utcnow()

                # 解析异常类型
                if isinstance(e, PitchExtractionException):
                    task.error_code = 1005
                elif isinstance(e, ModelInferenceException):
                    task.error_code = 1006
                elif isinstance(e, AudioGenerationException):
                    task.error_code = 1007
                else:
                    task.error_code = 1006  # 默认

                task.error_message = str(e)
                logger.error(f"Task {task_id} failed: {e}")
                raise

    async def _extract_pitch(self, task: TaskInfo) -> list[float]:
        """提取 Pitch"""
        task.progress = 11
        logger.info(f"Extracting pitch from {task.melody_path}")

        try:
            if task.melody_format == MelodyFormat.MIDI:
                pitch = await self.pitch_service.extract_from_midi(task.melody_path)
            else:  # WAV or MP3
                pitch = await self.pitch_service.extract_from_audio(task.melody_path)

            task.progress = 30
            return pitch

        except Exception as e:
            logger.error(f"Pitch extraction failed: {e}")
            raise PitchExtractionException(f"Pitch 提取失败: {str(e)}")

    async def _process_text(self, lyrics: str) -> list[str]:
        """处理歌词"""
        task.progress = 31
        logger.info("Processing lyrics")

        # 简单分词（实际需要更复杂的处理）
        processed = await self.text_service.tokenize(lyrics)

        task.progress = 40
        return processed

    async def _run_inference(
        self,
        text: list[str],
        pitch: list[float],
        task: TaskInfo
    ) -> list[float]:
        """运行模型推理"""
        task.progress = 41
        logger.info("Starting model inference")

        try:
            # 调用模型服务
            audio = await self.model_service.generate(
                text=text,
                pitch=pitch,
                progress_callback=lambda p: setattr(task, 'progress', 41 + p * 49)
            )

            task.progress = 90
            return audio

        except Exception as e:
            logger.error(f"Model inference failed: {e}")
            raise ModelInferenceException(f"模型推理失败: {str(e)}")

    async def _save_melody_file(
        self,
        filename: str,
        format: MelodyFormat,
        task_id: str
    ) -> str:
        """保存上传的旋律文件"""
        # 实际实现中，这里处理上传的文件
        # MVP 阶段假设文件已上传到 uploads/ 目录
        return f"{settings.UPLOAD_DIR}/{task_id}_{filename}"

    async def _save_result(self, audio_data: list[float], task_id: str) -> str:
        """保存生成的音频"""
        output_path = f"{settings.OUTPUT_DIR}/{task_id}.wav"
        await self.audio_service.save_wav(audio_data, output_path)
        return output_path

    def _has_running_task(self) -> bool:
        """检查是否有正在运行的任务"""
        return any(
            t.status == TaskStatus.PROCESSING
            for t in self._tasks.values()
        )

    def get_task(self, task_id: str) -> Optional[TaskInfo]:
        """获取任务信息"""
        return self._tasks.get(task_id)
```

### 2.5 Pitch 服务实现

**文件**: `app/services/pitch_service.py`

```python
from typing import List
import numpy as np

from app.infrastructure.midi import MidiParser
from app.infrastructure.audio import AudioProcessor
from app.core.logging import get_logger

logger = get_logger(__name__)

class PitchService:
    """Pitch 提取服务"""

    def __init__(
        self,
        midi_parser: MidiParser,
        audio_processor: AudioProcessor,
    ):
        self.midi_parser = midi_parser
        self.audio_processor = audio_processor

    async def extract_from_midi(self, midi_path: str) -> List[float]:
        """
        从 MIDI 文件提取 Pitch

        Returns:
            List[float]: Pitch 序列（Hz）
        """
        logger.info(f"Extracting pitch from MIDI: {midi_path}")

        try:
            # 解析 MIDI
            midi_data = await self.midi_parser.parse(midi_path)

            # 提取 note 数据
            # MIDI note number to frequency: f = 440 * 2^((n-69)/12)
            pitch_sequence = []
            for note in midi_data.notes:
                frequency = 440.0 * (2.0 ** ((note.pitch - 69) / 12.0))
                # 根据持续时间扩展
                duration_samples = int(note.duration * 44100 / 480)  # 粗略估算
                pitch_sequence.extend([frequency] * duration_samples)

            logger.info(f"Extracted {len(pitch_sequence)} pitch points from MIDI")
            return pitch_sequence

        except Exception as e:
            logger.error(f"MIDI parsing failed: {e}")
            raise

    async def extract_from_audio(self, audio_path: str) -> List[float]:
        """
        从音频文件提取 Pitch

        使用 librosa 的 pyin 算法

        Returns:
            List[float]: Pitch 序列（Hz）
        """
        logger.info(f"Extracting pitch from audio: {audio_path}")

        try:
            # 加载音频
            audio, sr = await self.audio_processor.load(audio_path)

            # 使用 pyin 提取 pitch
            pitch, voiced_mask, voiced_probs = await self.audio_processor.extract_pitch(
                audio,
                sr,
                fmin=librosa.note_to_hz('C2'),
                fmax=librosa.note_to_hz('C7')
            )

            # 过滤非 voiced 部分
            pitch_sequence = []
            for i, p in enumerate(pitch):
                if voiced_mask[i] and voiced_probs[i] > 0.5:
                    pitch_sequence.append(float(p))
                else:
                    # 使用前一帧的 pitch 或 0
                    if pitch_sequence:
                        pitch_sequence.append(pitch_sequence[-1])
                    else:
                        pitch_sequence.append(0.0)

            logger.info(f"Extracted {len(pitch_sequence)} pitch points from audio")
            return pitch_sequence

        except Exception as e:
            logger.error(f"Audio pitch extraction failed: {e}")
            raise
```

### 2.6 模型服务实现

**文件**: `app/services/model_service.py`

```python
import asyncio
from typing import List, Callable, Optional
import torch
import numpy as np

from app.infrastructure.model_loader import ModelLoader
from app.core.config import settings
from app.core.logging import get_logger

logger = get_logger(__name__)

class ModelService:
    """歌声生成模型服务"""

    def __init__(self, model_loader: ModelLoader):
        self.model_loader = model_loader
        self._model = None
        self._device = settings.MODEL_DEVICE

    async def initialize(self):
        """初始化模型"""
        logger.info("Initializing model service")
        self._model = await self.model_loader.load()
        logger.info("Model loaded successfully")

    async def generate(
        self,
        text: List[str],
        pitch: List[float],
        progress_callback: Optional[Callable[[int], None]] = None
    ) -> List[float]:
        """
        生成歌声

        Args:
            text: 分词后的歌词列表
            pitch: Pitch 序列
            progress_callback: 进度回调 (0-100)

        Returns:
            List[float]: 生成的音频数据
        """
        if self._model is None:
            raise RuntimeError("Model not initialized")

        logger.info(f"Starting generation: {len(text)} tokens, {len(pitch)} pitch points")

        try:
            # 准备输入
            if progress_callback:
                progress_callback(10)

            # 转换为张量
            text_tensor = self._prepare_text(text)
            pitch_tensor = self._prepare_pitch(pitch)

            if progress_callback:
                progress_callback(20)

            # 运行推理
            with torch.no_grad():
                audio = await self._infer(
                    text_tensor,
                    pitch_tensor,
                    progress_callback
                )

            # 转换为列表
            audio_list = audio.cpu().numpy().tolist()

            logger.info(f"Generated {len(audio_list)} audio samples")
            return audio_list

        except Exception as e:
            logger.error(f"Generation failed: {e}")
            raise

    def _prepare_text(self, text: List[str]) -> torch.Tensor:
        """准备文本输入"""
        # 简化实现：实际需要文本编码器
        # 这里假设文本已经转换为 token IDs
        return torch.tensor([self._text_to_ids(text)], dtype=torch.long)

    def _prepare_pitch(self, pitch: List[float]) -> torch.Tensor:
        """准备 pitch 输入"""
        return torch.tensor([pitch], dtype=torch.float32)

    async def _infer(
        self,
        text: torch.Tensor,
        pitch: torch.Tensor,
        progress_callback: Optional[Callable[[int], None]] = None
    ) -> torch.Tensor:
        """执行推理"""
        # 移动到设备
        text = text.to(self._device)
        pitch = pitch.to(self._device)

        if progress_callback:
            progress_callback(30)

        # 调用模型（简化）
        # 实际 So-VITS-SVC 的调用会更复杂
        with torch.cuda.amp.autocast(enabled=(self._device == "cuda")):
            output = self._model(
                text,
                pitch,
                speaker_id=settings.SPEAKER_ID,
                noise_scale=settings.NOISE_SCALE,
                noise_scale_w=settings.NOISE_SCALE_W,
                length_scale=settings.LENGTH_SCALE,
            )

        if progress_callback:
            progress_callback(90)

        return output.squeeze(0)

    def _text_to_ids(self, text: List[str]) -> List[int]:
        """将文本转换为 token IDs（简化）"""
        # 实际需要使用 tokenizer
        # 这里返回示例数据
        return [ord(c) % 1000 for c in " ".join(text)]
```

### 2.7 API 路由实现

**文件**: `app/api/v1/generate.py`

```python
from fastapi import APIRouter, UploadFile, File, Form, Depends, HTTPException
from fastapi.responses import JSONResponse
from typing import Optional

from app.models.schemas import GenerateRequest, ResponseModel, GenerateData, TaskData
from app.services.generate_service import GenerateService
from app.core.exceptions import AppException
from app.api.deps import get_generate_service
from app.utils.validators import validate_file_upload
from app.utils.constants import MAGIC_NUMBERS
from app.core.logging import get_logger

router = APIRouter()
logger = get_logger(__name__)

@router.post("/generate", response_model=ResponseModel)
async def generate(
    lyrics: str = Form(...),
    melody_file: UploadFile = File(...),
    service: GenerateService = Depends(get_generate_service),
):
    """
    生成歌声接口

    Args:
        lyrics: 歌词文本
        melody_file: 旋律文件

    Returns:
        ResponseModel: 生成结果
    """
    request_id = None

    try:
        # 验证歌词
        if not lyrics or not lyrics.strip():
            from app.core.exceptions import LyricsEmptyException
            raise LyricsEmptyException()

        if len(lyrics) > 2000:
            from app.core.exceptions import LyricsTooLongException
            raise LyricsTooLongException(len(lyrics))

        # 验证文件
        file_info = await validate_file_upload(melody_file)

        # 创建请求
        request = GenerateRequest(
            lyrics=lyrics,
            melody_format=file_info["format"],
            melody_filename=file_info["filename"]
        )

        # 保存文件
        from app.infrastructure.storage import FileStorage
        storage = FileStorage()
        saved_path = await storage.save_upload(melody_file, request_id)

        # 调用服务
        task = await service.generate(request)

        # 构建响应
        data = GenerateData(
            task_id=task.task_id,
            audio_url=f"/api/v1/outputs/{task.task_id}.wav" if task.result_path else None,
            duration=None,  # 稍后计算
        )

        return ResponseModel(
            code=200,
            status="success",
            data=data.dict(),
            message="生成成功",
            request_id=request_id,
        )

    except AppException as e:
        logger.error(f"Generate failed: {e.message}")
        raise HTTPException(
            status_code=e.http_status,
            detail={
                "code": e.code,
                "message": e.message,
                "details": e.details,
            }
        )
    except Exception as e:
        logger.error(f"Unexpected error: {e}")
        raise HTTPException(
            status_code=500,
            detail={
                "code": 1006,
                "message": "服务器内部错误",
            }
        )

@router.get("/tasks/{task_id}", response_model=ResponseModel)
async def get_task(
    task_id: str,
    service: GenerateService = Depends(get_generate_service),
):
    """
    查询任务状态

    Args:
        task_id: 任务 ID

    Returns:
        ResponseModel: 任务信息
    """
    task = service.get_task(task_id)

    if task is None:
        from app.core.exceptions import TaskNotFoundException
        raise TaskNotFoundException(task_id)

    data = TaskData(
        task_id=task.task_id,
        status=task.status,
        progress=task.progress,
        created_at=task.created_at,
        updated_at=task.updated_at,
        error_code=task.error_code,
        error_message=task.error_message,
        result_url=f"/api/v1/outputs/{task.task_id}.wav" if task.result_path else None,
    )

    return ResponseModel(
        code=200,
        status="success",
        data=data.dict(),
        message="查询成功",
    )
```

### 2.8 应用入口实现

**文件**: `app/main.py`

```python
from fastapi import FastAPI, Request, status
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
from fastapi.staticfiles import StaticFiles
import contextlib

from app.core.config import settings
from app.core.logging import setup_logging, get_logger
from app.core.exceptions import AppException
from app.api.v1.router import api_router
from app.services.model_service import ModelService
from app.infrastructure.model_loader import ModelLoader

# 设置日志
setup_logging()
logger = get_logger(__name__)

# 创建应用
app = FastAPI(
    title=settings.APP_NAME,
    version=settings.APP_VERSION,
    docs_url="/api/docs",
    redoc_url="/api/redoc",
)

# 配置 CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["GET", "POST", "OPTIONS"],
    allow_headers=["Content-Type", "X-Request-ID"],
)

# 挂载静态文件
app.mount("/outputs", StaticFiles(directory=settings.OUTPUT_DIR), name="outputs")

# 注册路由
app.include_router(api_router, prefix="/api/v1")

# ============================================================================
# 生命周期事件
# ============================================================================

@app.on_event("startup")
async def startup_event():
    """应用启动时的初始化"""
    logger.info(f"Starting {settings.APP_NAME} v{settings.APP_VERSION}")

    # 初始化模型服务
    if settings.MODEL_PRELOAD:
        try:
            model_loader = ModelLoader(
                checkpoint_path=settings.MODEL_PATH,
                config_path=settings.CONFIG_PATH,
                device=settings.MODEL_DEVICE,
            )
            model_service = ModelService(model_loader)
            await model_service.initialize()

            # 存储到 app.state
            app.state.model_service = model_service

            logger.info("Model preloaded successfully")
        except Exception as e:
            logger.error(f"Failed to preload model: {e}")
            # 不阻止应用启动，但健康检查会返回错误
            app.state.model_service = None

@app.on_event("shutdown")
async def shutdown_event():
    """应用关闭时的清理"""
    logger.info("Shutting down application")

    # 清理资源
    if hasattr(app.state, "model_service"):
        app.state.model_service = None

# ============================================================================
# 全局异常处理
# ============================================================================

@app.exception_handler(AppException)
async def app_exception_handler(request: Request, exc: AppException):
    """处理应用异常"""
    return JSONResponse(
        status_code=exc.http_status,
        content={
            "code": exc.code,
            "status": "error",
            "data": None,
            "message": exc.message,
            "details": exc.details,
            "timestamp": datetime.utcnow().isoformat(),
        }
    )

@app.exception_handler(Exception)
async def general_exception_handler(request: Request, exc: Exception):
    """处理未捕获的异常"""
    logger.error(f"Unhandled exception: {exc}")
    return JSONResponse(
        status_code=500,
        content={
            "code": 1006,
            "status": "error",
            "data": None,
            "message": "服务器内部错误",
            "timestamp": datetime.utcnow().isoformat(),
        }
    )

# ============================================================================
# 根路径
# ============================================================================

@app.get("/")
async def root():
    """根路径"""
    return {
        "name": settings.APP_NAME,
        "version": settings.APP_VERSION,
        "status": "running",
    }

@app.get("/health")
async def health():
    """健康检查（简化版）"""
    model_loaded = hasattr(app.state, "model_service") and app.state.model_service is not None

    return {
        "status": "healthy" if model_loaded else "degraded",
        "model_loaded": model_loaded,
        "version": settings.APP_VERSION,
    }
```

---

## 3. 前端实现规范

### 3.1 项目结构

```
frontend/
├── src/
│   ├── components/                    # 组件
│   │   ├── LyricsInput.tsx            # 歌词输入
│   │   ├── MelodyUpload.tsx           # 旋律上传
│   │   ├── ProgressBar.tsx            # 进度条
│   │   ├── AudioPlayer.tsx            # 音频播放器
│   │   └── ErrorAlert.tsx             # 错误提示
│   │
│   ├── pages/                         # 页面
│   │   └── GeneratePage.tsx           # 生成页面
│   │
│   ├── services/                      # 服务层
│   │   └── api.ts                     # API 调用
│   │
│   ├── hooks/                         # 自定义 Hooks
│   │   ├── useGenerate.ts             # 生成逻辑
│   │   └── useTaskPoll.ts             # 任务轮询
│   │
│   ├── types/                         # 类型定义
│   │   └── index.ts
│   │
│   ├── utils/                         # 工具函数
│   │   ├── validation.ts              # 验证
│   │   └── constants.ts               # 常量
│   │
│   ├── styles/                        # 样式
│   │   └── globals.css
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts
│
├── public/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

### 3.2 类型定义

**文件**: `src/types/index.ts`

```typescript
// ============================================================================
// 枚举
// ============================================================================

export enum TaskStatus {
  PENDING = "pending",
  PROCESSING = "processing",
  COMPLETED = "completed",
  FAILED = "failed",
  CANCELLED = "cancelled",
}

export enum MelodyFormat {
  MIDI = "midi",
  WAV = "wav",
  MP3 = "mp3",
}

// ============================================================================
// API 类型
// ============================================================================

export interface ApiResponse<T = unknown> {
  code: number;
  status: "success" | "error" | "processing";
  data: T | null;
  message: string;
  details?: Record<string, unknown>;
  request_id?: string;
  timestamp: string;
}

export interface GenerateData {
  task_id: string;
  audio_url: string | null;
  duration: number | null;
  estimated_time: number | null;
}

export interface TaskData {
  task_id: string;
  status: TaskStatus;
  progress: number;
  created_at: string;
  updated_at: string;
  error_code: number | null;
  error_message: string | null;
  result_url: string | null;
}

export interface HealthData {
  status: string;
  model_loaded: boolean;
  gpu_available: boolean;
  gpu_memory_used: string | null;
  version: string;
}

// ============================================================================
// 表单类型
// ============================================================================

export interface GenerateFormData {
  lyrics: string;
  melodyFile: File | null;
}

export interface ValidationError {
  field: keyof GenerateFormData;
  message: string;
}

// ============================================================================
// 组件状态类型
// ============================================================================

export type UiState =
  | "IDLE"        // 初始状态
  | "READY"       // 可以生成
  | "UPLOADING"   // 上传中
  | "GENERATING"  // 生成中
  | "SUCCESS"     // 成功
  | "ERROR";      // 错误

export interface GenerateState {
  uiState: UiState;
  taskId: string | null;
  progress: number;
  audioUrl: string | null;
  error: string | null;
}
```

### 3.3 API 服务实现

**文件**: `src/services/api.ts`

```typescript
import axios, { AxiosError } from "axios";
import type {
  ApiResponse,
  GenerateData,
  TaskData,
  HealthData,
} from "@/types";

const API_BASE_URL = import.meta.env.VITE_API_URL || "http://localhost:8000";

// 创建 axios 实例
const apiClient = axios.create({
  baseURL: API_BASE_URL,
  timeout: 120000, // 2 分钟
  headers: {
    "Content-Type": "multipart/form-data",
  },
});

// 请求拦截器
apiClient.interceptors.request.use(
  (config) => {
    // 添加请求 ID
    config.headers["X-Request-ID"] = crypto.randomUUID();
    return config;
  },
  (error) => Promise.reject(error)
);

// 响应拦截器
apiClient.interceptors.response.use(
  (response) => response,
  (error: AxiosError<ApiResponse>) => {
    // 统一处理错误
    if (error.response?.data) {
      return Promise.reject(error.response.data);
    }
    return Promise.reject(error);
  }
);

// ============================================================================
// API 方法
// ============================================================================

export const api = {
  /**
   * 生成歌声
   */
  async generate(
    lyrics: string,
    melodyFile: File
  ): Promise<ApiResponse<GenerateData>> {
    const formData = new FormData();
    formData.append("lyrics", lyrics);
    formData.append("melody_file", melodyFile);

    const response = await apiClient.post<ApiResponse<GenerateData>>(
      "/api/v1/generate",
      formData
    );
    return response.data;
  },

  /**
   * 查询任务状态
   */
  async getTask(taskId: string): Promise<ApiResponse<TaskData>> {
    const response = await apiClient.get<ApiResponse<TaskData>>(
      `/api/v1/tasks/${taskId}`
    );
    return response.data;
  },

  /**
   * 健康检查
   */
  async health(): Promise<ApiResponse<HealthData>> {
    const response = await apiClient.get<ApiResponse<HealthData>>(
      "/api/v1/health"
    );
    return response.data;
  },

  /**
   * 获取音频 URL（完整路径）
   */
  getAudioUrl(filename: string): string {
    return `${API_BASE_URL}/outputs/${filename}`;
  },
};
```

### 3.4 自定义 Hook 实现

**文件**: `src/hooks/useGenerate.ts`

```typescript
import { useState, useCallback } from "react";
import { api } from "@/services/api";
import type { GenerateFormData, UiState, GenerateState } from "@/types";

const INITIAL_STATE: GenerateState = {
  uiState: "IDLE",
  taskId: null,
  progress: 0,
  audioUrl: null,
  error: null,
};

export function useGenerate() {
  const [state, setState] = useState<GenerateState>(INITIAL_STATE);

  // 重置状态
  const reset = useCallback(() => {
    setState(INITIAL_STATE);
  }, []);

  // 验证表单
  const validateForm = useCallback(
    (data: GenerateFormData): string[] => {
      const errors: string[] = [];

      // 验证歌词
      if (!data.lyrics.trim()) {
        errors.push("请输入歌词");
      } else if (data.lyrics.length > 2000) {
        errors.push("歌词过长，最多 2000 字符");
      }

      // 验证文件
      if (!data.melodyFile) {
        errors.push("请上传旋律文件");
      } else {
        const validExtensions = [".mid", ".midi", ".wav", ".mp3"];
        const fileName = data.melodyFile.name.toLowerCase();
        const hasValidExtension = validExtensions.some((ext) =>
          fileName.endsWith(ext)
        );

        if (!hasValidExtension) {
          errors.push("不支持的文件格式，请上传 .mid, .wav 或 .mp3 文件");
        }

        if (data.melodyFile.size > 10 * 1024 * 1024) {
          errors.push("文件过大，最多 10MB");
        }
      }

      return errors;
    },
    []
  );

  // 生成歌声
  const generate = useCallback(async (data: GenerateFormData) => {
    // 验证
    const errors = validateForm(data);
    if (errors.length > 0) {
      setState({
        ...INITIAL_STATE,
        uiState: "ERROR",
        error: errors.join("; "),
      });
      return;
    }

    try {
      // 开始生成
      setState({
        ...INITIAL_STATE,
        uiState: "GENERATING",
        progress: 0,
      });

      // 调用 API
      const response = await api.generate(data.lyrics, data.melodyFile);

      if (response.code === 200 && response.data) {
        setState({
          uiState: "SUCCESS",
          taskId: response.data.task_id,
          progress: 100,
          audioUrl: response.data.audio_url,
          error: null,
        });
      } else {
        throw new Error(response.message || "生成失败");
      }
    } catch (error: unknown) {
      const errorMessage =
        (error as { message?: string })?.message || "生成失败，请重试";

      setState({
        ...INITIAL_STATE,
        uiState: "ERROR",
        error: errorMessage,
      });
    }
  }, [validateForm]);

  return {
    state,
    generate,
    reset,
  };
}
```

**文件**: `src/hooks/useTaskPoll.ts`

```typescript
import { useState, useEffect, useCallback, useRef } from "react";
import { api } from "@/services/api";
import type { TaskData } from "@/types";

interface UseTaskPollOptions {
  interval?: number;      // 轮询间隔（毫秒）
  maxAttempts?: number;   // 最大尝试次数
  onComplete?: (data: TaskData) => void;
  onError?: (error: string) => void;
}

export function useTaskPoll(taskId: string | null, options: UseTaskPollOptions = {}) {
  const {
    interval = 1000,
    maxAttempts = 90,  // 90 秒
    onComplete,
    onError,
  } = options;

  const [task, setTask] = useState<TaskData | null>(null);
  const [isPolling, setIsPolling] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const attemptsRef = useRef(0);

  // 开始轮询
  const startPolling = useCallback(() => {
    if (!taskId) return;

    setIsPolling(true);
    setError(null);
    attemptsRef.current = 0;
  }, [taskId]);

  // 停止轮询
  const stopPolling = useCallback(() => {
    setIsPolling(false);
  }, []);

  // 轮询逻辑
  useEffect(() => {
    if (!isPolling || !taskId) return;

    const poll = async () => {
      try {
        const response = await api.getTask(taskId);

        if (response.code === 200 && response.data) {
          setTask(response.data);

          // 检查是否完成
          if (
            response.data.status === "completed" ||
            response.data.status === "failed" ||
            response.data.status === "cancelled"
          ) {
            stopPolling();

            if (response.data.status === "completed" && onComplete) {
              onComplete(response.data);
            } else if (response.data.status === "failed" && onError) {
              onError(response.data.error_message || "任务失败");
            }
            return;
          }

          // 继续轮询
          attemptsRef.current++;
          if (attemptsRef.current >= maxAttempts) {
            stopPolling();
            onError?.("任务超时");
          }
        }
      } catch (err) {
        stopPolling();
        const errorMessage =
          (err as { message?: string })?.message || "查询失败";
        setError(errorMessage);
        onError?.(errorMessage);
      }
    };

    const intervalId = setInterval(poll, interval);
    return () => clearInterval(intervalId);
  }, [isPolling, taskId, interval, maxAttempts, stopPolling, onComplete, onError]);

  return {
    task,
    isPolling,
    error,
    startPolling,
    stopPolling,
  };
}
```

### 3.5 组件实现

**文件**: `src/components/LyricsInput.tsx`

```typescript
import { useFormContext } from "react-hook-form";
import { useFormState } from "react-hook-form";

interface LyricsInputProps {
  register: any;
  errors: any;
}

export function LyricsInput({ register, errors }: LyricsInputProps) {
  const watchedLyrics = useFormState().watchLyrics;

  return (
    <div className="flex flex-col gap-2">
      <label htmlFor="lyrics" className="text-sm font-medium text-gray-700">
        歌词输入
      </label>
      <textarea
        id="lyrics"
        rows={6}
        className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none"
        placeholder="在这里输入歌词..."
        {...register("lyrics", {
          required: "请输入歌词",
          maxLength: {
            value: 2000,
            message: "歌词过长，最多 2000 字符",
          },
        })}
      />
      <div className="flex justify-between items-center">
        <span className="text-xs text-gray-500">
          支持中文、英文、数字和标点符号
        </span>
        <span className={`text-xs ${
          (watchedLyrics?.length || 0) > 2000 ? "text-red-500" : "text-gray-500"
        }`}>
          {(watchedLyrics?.length || 0)} / 2000
        </span>
      </div>
      {errors.lyrics && (
        <span className="text-sm text-red-500">{errors.lyrics.message}</span>
      )}
    </div>
  );
}
```

**文件**: `src/components/MelodyUpload.tsx`

```typescript
import { useCallback, useState } from "react";

interface MelodyUploadProps {
  onFileSelect: (file: File) => void;
  disabled?: boolean;
}

export function MelodyUpload({ onFileSelect, disabled }: MelodyUploadProps) {
  const [dragActive, setDragActive] = useState(false);
  const [selectedFile, setSelectedFile] = useState<File | null>(null);

  const handleDrag = useCallback((e: React.DragEvent) => {
    e.preventDefault();
    e.stopPropagation();
    if (e.type === "dragenter" || e.type === "dragover") {
      setDragActive(true);
    } else if (e.type === "dragleave") {
      setDragActive(false);
    }
  }, []);

  const handleDrop = useCallback(
    (e: React.DragEvent) => {
      e.preventDefault();
      e.stopPropagation();
      setDragActive(false);

      if (disabled) return;

      const files = Array.from(e.dataTransfer.files);
      if (files.length > 0) {
        const file = files[0];
        validateAndSelectFile(file);
      }
    },
    [disabled]
  );

  const handleChange = useCallback(
    (e: React.ChangeEvent<HTMLInputElement>) => {
      e.preventDefault();
      if (disabled || !e.target.files) return;

      const file = e.target.files[0];
      if (file) {
        validateAndSelectFile(file);
      }
    },
    [disabled]
  );

  const validateAndSelectFile = (file: File) => {
    const validExtensions = [".mid", ".midi", ".wav", ".mp3"];
    const fileName = file.name.toLowerCase();
    const hasValidExtension = validExtensions.some((ext) =>
      fileName.endsWith(ext)
    );

    if (!hasValidExtension) {
      alert("不支持的文件格式，请上传 .mid, .wav 或 .mp3 文件");
      return;
    }

    if (file.size > 10 * 1024 * 1024) {
      alert("文件过大，最多 10MB");
      return;
    }

    setSelectedFile(file);
    onFileSelect(file);
  };

  const formatFileSize = (bytes: number): string => {
    if (bytes < 1024) return bytes + " B";
    if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + " KB";
    return (bytes / (1024 * 1024)).toFixed(1) + " MB";
  };

  return (
    <div className="flex flex-col gap-2">
      <label className="text-sm font-medium text-gray-700">
        旋律上传
      </label>
      <div
        className={`
          relative border-2 border-dashed rounded-lg p-6 text-center cursor-pointer transition-colors
          ${
            dragActive
              ? "border-blue-500 bg-blue-50"
              : "border-gray-300 hover:border-gray-400"
          }
          ${disabled ? "opacity-50 cursor-not-allowed" : ""}
        `}
        onDragEnter={handleDrag}
        onDragLeave={handleDrag}
        onDragOver={handleDrag}
        onDrop={handleDrop}
      >
        <input
          type="file"
          id="melody-file"
          className="absolute inset-0 w-full h-full opacity-0 cursor-pointer"
          accept=".mid,.midi,.wav,.mp3"
          onChange={handleChange}
          disabled={disabled}
        />
        <div className="space-y-2">
          <svg
            className="mx-auto h-12 w-12 text-gray-400"
            stroke="currentColor"
            fill="none"
            viewBox="0 0 48 48"
          >
            <path
              d="M28 8H12a4 4 0 00-4 4v20m32-12v8m0 0v8a4 4 0 01-4 4H12a4 4 0 01-4-4v-4m32-4l-3.172-3.172a4 4 0 00-5.656 0L28 28M8 32l9.172-9.172a4 4 0 015.656 0L28 28m0 0l4 4m4-24h8m-4-4v8m-12 4h.02"
              strokeWidth={2}
              strokeLinecap="round"
              strokeLinejoin="round"
            />
          </svg>
          <div className="text-sm text-gray-600">
            {selectedFile ? (
              <div className="space-y-1">
                <p className="font-medium text-gray-900">{selectedFile.name}</p>
                <p className="text-xs text-gray-500">
                  {formatFileSize(selectedFile.size)}
                </p>
              </div>
            ) : (
              <>
                <p className="font-medium">
                  拖拽文件到此处 或 点击选择
                </p>
                <p className="text-xs text-gray-500">
                  支持: .mid, .wav, .mp3 (≤10MB)
                </p>
              </>
            )}
          </div>
        </div>
      </div>
    </div>
  );
}
```

**文件**: `src/components/ProgressBar.tsx`

```typescript
interface ProgressBarProps {
  progress: number;
  message?: string;
  estimatedTime?: number;
}

export function ProgressBar({ progress, message, estimatedTime }: ProgressBarProps) {
  return (
    <div className="flex flex-col gap-2">
      <div className="flex justify-between items-center">
        <span className="text-sm font-medium text-gray-700">
          {message || "正在生成..."}
        </span>
        <span className="text-sm text-gray-500">{progress}%</span>
      </div>
      <div className="w-full bg-gray-200 rounded-full h-2 overflow-hidden">
        <div
          className="h-full bg-blue-500 transition-all duration-300 ease-out"
          style={{ width: `${progress}%` }}
        />
      </div>
      {estimatedTime !== undefined && estimatedTime > 0 && (
        <span className="text-xs text-gray-500">
          预计剩余时间: {estimatedTime} 秒
        </span>
      )}
    </div>
  );
}
```

**文件**: `src/components/AudioPlayer.tsx`

```typescript
import { useRef, useState, useEffect } from "react";

interface AudioPlayerProps {
  src: string;
  onEnded?: () => void;
}

export function AudioPlayer({ src, onEnded }: AudioPlayerProps) {
  const audioRef = useRef<HTMLAudioElement>(null);
  const [isPlaying, setIsPlaying] = useState(false);
  const [currentTime, setCurrentTime] = useState(0);
  const [duration, setDuration] = useState(0);

  const togglePlay = () => {
    if (audioRef.current) {
      if (isPlaying) {
        audioRef.current.pause();
      } else {
        audioRef.current.play();
      }
      setIsPlaying(!isPlaying);
    }
  };

  const handleTimeUpdate = () => {
    if (audioRef.current) {
      setCurrentTime(audioRef.current.currentTime);
    }
  };

  const handleLoadedMetadata = () => {
    if (audioRef.current) {
      setDuration(audioRef.current.duration);
    }
  };

  const handleEnded = () => {
    setIsPlaying(false);
    onEnded?.();
  };

  const formatTime = (seconds: number): string => {
    const mins = Math.floor(seconds / 60);
    const secs = Math.floor(seconds % 60);
    return `${mins.toString().padStart(2, "0")}:${secs.toString().padStart(2, "0")}`;
  };

  const progress = duration > 0 ? (currentTime / duration) * 100 : 0;

  return (
    <div className="flex flex-col gap-3 p-4 bg-gray-50 rounded-lg">
      <audio
        ref={audioRef}
        src={src}
        onTimeUpdate={handleTimeUpdate}
        onLoadedMetadata={handleLoadedMetadata}
        onEnded={handleEnded}
      />

      <div className="flex items-center gap-4">
        <button
          onClick={togglePlay}
          className="flex-shrink-0 w-12 h-12 flex items-center justify-center bg-blue-500 text-white rounded-full hover:bg-blue-600 transition-colors"
          aria-label={isPlaying ? "暂停" : "播放"}
        >
          {isPlaying ? (
            <svg className="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
              <path
                fillRule="evenodd"
                d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zM7 8a1 1 0 012 0v4a1 1 0 11-2 0V8zm5-1a1 1 0 00-1 1v4a1 1 0 102 0V8a1 1 0 00-1-1z"
                clipRule="evenodd"
              />
            </svg>
          ) : (
            <svg className="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
              <path
                fillRule="evenodd"
                d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z"
                clipRule="evenodd"
              />
            </svg>
          )}
        </button>

        <div className="flex-1 space-y-1">
          <div className="w-full bg-gray-200 rounded-full h-2">
            <div
              className="bg-blue-500 h-2 rounded-full transition-all"
              style={{ width: `${progress}%` }}
            />
          </div>
          <div className="flex justify-between text-xs text-gray-500">
            <span>{formatTime(currentTime)}</span>
            <span>{formatTime(duration)}</span>
          </div>
        </div>
      </div>
    </div>
  );
}
```

### 3.6 页面组件实现

**文件**: `src/pages/GeneratePage.tsx`

```typescript
import { useForm } from "react-hook-form";
import { useGenerate } from "@/hooks/useGenerate";
import { LyricsInput } from "@/components/LyricsInput";
import { MelodyUpload } from "@/components/MelodyUpload";
import { ProgressBar } from "@/components/ProgressBar";
import { AudioPlayer } from "@/components/AudioPlayer";
import type { GenerateFormData } from "@/types";

export function GeneratePage() {
  const { state, generate, reset } = useGenerate();
  const {
    register,
    handleSubmit,
    formState: { errors },
    setValue,
  } = useForm<GenerateFormData>({
    defaultValues: {
      lyrics: "",
      melodyFile: null,
    },
  });

  const isDisabled = state.uiState === "GENERATING";
  const showProgress = state.uiState === "GENERATING";
  const showResult = state.uiState === "SUCCESS";
  const showError = state.uiState === "ERROR";

  const onSubmit = async (data: GenerateFormData) => {
    await generate(data);
  };

  const handleFileSelect = (file: File) => {
    setValue("melodyFile", file, { shouldValidate: true });
  };

  const handleReset = () => {
    reset();
    // 重置表单
    setValue("lyrics", "");
    setValue("melodyFile", null);
  };

  return (
    <div className="min-h-screen bg-gray-50 py-12 px-4">
      <div className="max-w-2xl mx-auto">
        {/* 标题 */}
        <div className="text-center mb-8">
          <h1 className="text-3xl font-bold text-gray-900">歌声生成 MVP</h1>
          <p className="mt-2 text-sm text-gray-600">
            输入歌词和旋律，生成 AI 演唱音频
          </p>
        </div>

        {/* 主表单 */}
        <form onSubmit={handleSubmit(onSubmit)} className="space-y-6">
          <div className="bg-white rounded-xl shadow-sm p-6 space-y-6">
            {/* 歌词输入 */}
            <LyricsInput register={register} errors={errors} />

            {/* 旋律上传 */}
            <MelodyUpload
              onFileSelect={handleFileSelect}
              disabled={isDisabled}
            />

            {/* 生成按钮 */}
            <button
              type="submit"
              disabled={isDisabled}
              className="w-full py-3 px-4 bg-blue-500 text-white font-medium rounded-lg hover:bg-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500 disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
            >
              {isDisabled ? "生成中..." : "生成歌声"}
            </button>
          </div>
        </form>

        {/* 进度条 */}
        {showProgress && (
          <div className="mt-6 bg-white rounded-xl shadow-sm p-6">
            <ProgressBar
              progress={state.progress}
              message="正在生成音频..."
            />
          </div>
        )}

        {/* 错误提示 */}
        {showError && (
          <div className="mt-6 bg-red-50 border border-red-200 rounded-xl p-6">
            <div className="flex items-start gap-3">
              <svg
                className="w-6 h-6 text-red-500 flex-shrink-0"
                fill="currentColor"
                viewBox="0 0 20 20"
              >
                <path
                  fillRule="evenodd"
                  d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z"
                  clipRule="evenodd"
                />
              </svg>
              <div className="flex-1">
                <h3 className="font-medium text-red-800">生成失败</h3>
                <p className="mt-1 text-sm text-red-700">{state.error}</p>
              </div>
              <button
                onClick={handleReset}
                className="text-red-600 hover:text-red-800 text-sm font-medium"
              >
                重试
              </button>
            </div>
          </div>
        )}

        {/* 结果展示 */}
        {showResult && state.audioUrl && (
          <div className="mt-6 bg-white rounded-xl shadow-sm p-6 space-y-4">
            <div className="flex items-center justify-between">
              <h3 className="text-lg font-medium text-gray-900">生成完成</h3>
              <button
                onClick={handleReset}
                className="text-sm text-blue-600 hover:text-blue-800 font-medium"
              >
                重新生成
              </button>
            </div>

            <AudioPlayer src={state.audioUrl} />

            <a
              href={state.audioUrl}
              download={`singing_${state.taskId}.wav`}
              className="flex items-center justify-center gap-2 w-full py-3 px-4 bg-gray-100 text-gray-700 font-medium rounded-lg hover:bg-gray-200 transition-colors"
            >
              <svg
                className="w-5 h-5"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  strokeLinecap="round"
                  strokeLinejoin="round"
                  strokeWidth={2}
                  d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"
                />
              </svg>
              下载音频
            </a>
          </div>
        )}
      </div>
    </div>
  );
}
```

### 3.7 应用入口

**文件**: `src/App.tsx`

```typescript
import { GeneratePage } from "@/pages/GeneratePage";

function App() {
  return <GeneratePage />;
}

export default App;
```

**文件**: `src/main.tsx`

```typescript
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./styles/globals.css";

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

---

## 4. API 接口实现

### 4.1 路由聚合

**文件**: `app/api/v1/router.py`

```python
from fastapi import APIRouter

from app.api.v1 import generate, health

router = APIRouter()

# 注册路由
router.include_router(generate.router, tags=["生成"])
router.include_router(health.router, tags=["系统"])
```

### 4.2 依赖注入

**文件**: `app/api/deps.py`

```python
from functools import lru_cache
from fastapi import Depends

from app.services.generate_service import GenerateService
from app.services.audio_service import AudioService
from app.services.pitch_service import PitchService
from app.services.text_service import TextService
from app.services.model_service import ModelService
from app.infrastructure.storage import FileStorage
from app.infrastructure.audio import AudioProcessor
from app.infrastructure.midi import MidiParser
from app.infrastructure.model_loader import ModelLoader
from app.core.config import settings

# ============================================================================
# 服务实例（单例）
# ============================================================================

@lru_cache()
def get_model_loader() -> ModelLoader:
    """获取模型加载器"""
    return ModelLoader(
        checkpoint_path=settings.MODEL_PATH,
        config_path=settings.CONFIG_PATH,
        device=settings.MODEL_DEVICE,
    )

@lru_cache()
def get_model_service(
    loader: ModelLoader = Depends(get_model_loader)
) -> ModelService:
    """获取模型服务"""
    return ModelService(loader)

@lru_cache()
def get_audio_processor() -> AudioProcessor:
    """获取音频处理器"""
    return AudioProcessor()

@lru_cache()
def get_midi_parser() -> MidiParser:
    """获取 MIDI 解析器"""
    return MidiParser()

@lru_cache()
def get_pitch_service(
    audio_processor: AudioProcessor = Depends(get_audio_processor),
    midi_parser: MidiParser = Depends(get_midi_parser),
) -> PitchService:
    """获取 Pitch 服务"""
    return PitchService(midi_parser, audio_processor)

@lru_cache()
def get_text_service() -> TextService:
    """获取文本服务"""
    return TextService()

@lru_cache()
def get_audio_service(
    processor: AudioProcessor = Depends(get_audio_processor),
) -> AudioService:
    """获取音频服务"""
    return AudioService(processor)

@lru_cache()
def get_storage() -> FileStorage:
    """获取文件存储"""
    return FileStorage(
        upload_dir=settings.UPLOAD_DIR,
        output_dir=settings.OUTPUT_DIR,
    )

@lru_cache()
def get_generate_service(
    audio_service: AudioService = Depends(get_audio_service),
    pitch_service: PitchService = Depends(get_pitch_service),
    text_service: TextService = Depends(get_text_service),
    model_service: ModelService = Depends(get_model_service),
    storage: FileStorage = Depends(get_storage),
) -> GenerateService:
    """获取生成服务"""
    return GenerateService(
        audio_service=audio_service,
        pitch_service=pitch_service,
        text_service=text_service,
        model_service=model_service,
        storage=storage,
    )
```

---

## 5. 数据存储设计

### 5.1 文件存储

**文件**: `app/infrastructure/storage.py`

```python
import os
import aiofiles
from pathlib import Path
from typing import Optional
from fastapi import UploadFile

from app.core.logging import get_logger

logger = get_logger(__name__)

class FileStorage:
    """文件存储服务"""

    def __init__(self, upload_dir: str, output_dir: str):
        self.upload_dir = Path(upload_dir)
        self.output_dir = Path(output_dir)

        # 确保目录存在
        self.upload_dir.mkdir(parents=True, exist_ok=True)
        self.output_dir.mkdir(parents=True, exist_ok=True)

    async def save_upload(
        self,
        file: UploadFile,
        task_id: str
    ) -> str:
        """
        保存上传文件

        Args:
            file: 上传的文件
            task_id: 任务 ID

        Returns:
            str: 保存的文件路径
        """
        # 生成文件名
        filename = f"{task_id}_{file.filename}"
        file_path = self.upload_dir / filename

        # 保存文件
        async with aiofiles.open(file_path, "wb") as f:
            content = await file.read()
            await f.write(content)

        logger.info(f"Saved upload file: {file_path}")
        return str(file_path)

    async def save_output(
        self,
        task_id: str,
        audio_data: bytes,
        format: str = "wav"
    ) -> str:
        """
        保存生成的音频

        Args:
            task_id: 任务 ID
            audio_data: 音频数据
            format: 音频格式

        Returns:
            str: 保存的文件路径
        """
        filename = f"{task_id}.{format}"
        file_path = self.output_dir / filename

        async with aiofiles.open(file_path, "wb") as f:
            await f.write(audio_data)

        logger.info(f"Saved output file: {file_path}")
        return str(file_path)

    def get_output_url(self, task_id: str, format: str = "wav") -> str:
        """获取输出文件的 URL"""
        filename = f"{task_id}.{format}"
        return f"/outputs/{filename}"

    async def delete_file(self, file_path: str) -> bool:
        """删除文件"""
        try:
            path = Path(file_path)
            if path.exists():
                path.unlink()
                logger.info(f"Deleted file: {file_path}")
                return True
        except Exception as e:
            logger.error(f"Failed to delete file {file_path}: {e}")
        return False

    async def cleanup_old_files(self, max_age_hours: int = 24):
        """清理旧文件"""
        import time

        now = time.time()
        max_age_seconds = max_age_hours * 3600

        # 清理上传目录
        for file_path in self.upload_dir.iterdir():
            if file_path.is_file():
                if now - file_path.stat().st_mtime > max_age_seconds:
                    await self.delete_file(str(file_path))

        # 清理输出目录
        for file_path in self.output_dir.iterdir():
            if file_path.is_file():
                if now - file_path.stat().st_mtime > max_age_seconds:
                    await self.delete_file(str(file_path))

        logger.info("Cleanup completed")
```

### 5.2 内存存储（MVP 阶段）

```python
# 在 GenerateService 中使用内存字典存储任务
self._tasks: dict[str, TaskInfo] = {}
```

---

## 6. 配置管理

### 6.1 requirements.txt

```txt
# Web 框架
fastapi==0.109.0
uvicorn[standard]==0.27.0
python-multipart==0.0.6

# 数据验证
pydantic==2.5.3
pydantic-settings==2.1.0

# 音频处理
librosa==0.10.1
soundfile==0.12.1
numpy==1.26.3

# 深度学习
torch==2.1.2
torchaudio==2.1.2

# MIDI 处理
mido==1.3.0

# 工具
python-dotenv==1.0.0
aiofiles==23.2.1

# 日志
loguru==0.7.2

# 测试
pytest==7.4.4
pytest-asyncio==0.23.3
httpx==0.26.0
```

### 6.2 .env.example

```bash
# 服务配置
HOST=0.0.0.0
PORT=8000
DEBUG=false
ENVIRONMENT=development

# 模型配置
MODEL_PATH=./models/checkpoint.pth
CONFIG_PATH=./models/config.json
MODEL_PRELOAD=true
MODEL_DEVICE=cuda

# 推理参数
SPEAKER_ID=0
NOISE_SCALE=0.667
NOISE_SCALE_W=0.8
LENGTH_SCALE=1.0
SAMPLING_RATE=44100

# 文件配置
UPLOAD_DIR=./uploads
OUTPUT_DIR=./outputs
MAX_FILE_SIZE=10485760
ALLOWED_EXTENSIONS=.mid,.midi,.wav,.mp3
FILE_RETENTION_HOURS=24

# 任务配置
TASK_TIMEOUT=90
MAX_CONCURRENT_TASKS=1

# 日志配置
LOG_LEVEL=INFO
LOG_FORMAT=json

# CORS 配置
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

---

## 7. 开发工作流程

### 7.1 本地开发

```bash
# 1. 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 或 venv\Scripts\activate  # Windows

# 2. 安装依赖
pip install -r requirements.txt

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env 文件

# 4. 启动后端
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# 5. 启动前端（另一个终端）
cd frontend
npm install
npm run dev
```

### 7.2 代码规范

**Python 规范**：

- 遵循 PEP 8
- 使用 black 格式化
- 使用 isort 排序 import
- 使用 pylint 检查
- 类型注解使用 typing 模块

**TypeScript 规范**：

- 遵循 ESLint 配置
- 使用 Prettier 格式化
- 优先使用 const
- 避免使用 any

### 7.3 Git 工作流

```bash
# 功能开发
git checkout -b feature/generate-service
# ... 开发 ...
git add .
git commit -m "feat: implement generate service"
git push origin feature/generate-service
# 创建 PR

# 热修复
git checkout -b hotfix/pitch-extraction
# ... 修复 ...
git add .
git commit -m "fix: pitch extraction crash on empty audio"
git push origin hotfix/pitch-extraction
# 创建 PR
```

---

## 8. 测试实现

### 8.1 pytest 配置

**文件**: `tests/conftest.py`

```python
import pytest
import asyncio
from typing import AsyncGenerator, Generator

from app.core.config import settings
from app.main import app
from httpx import AsyncClient

@pytest.fixture(scope="session")
def event_loop() -> Generator:
    """创建事件循环"""
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()

@pytest.fixture
async def client() -> AsyncGenerator:
    """创建测试客户端"""
    async with AsyncClient(app=app, base_url="http://test") as ac:
        yield ac

@pytest.fixture
def sample_lyrics() -> str:
    """示例歌词"""
    return "在这里写下你的歌词"

@pytest.fixture
def sample_midi_path() -> str:
    """示例 MIDI 文件路径"""
    return "tests/fixtures/sample.mid"
```

### 8.2 API 测试

**文件**: `tests/test_api/test_generate.py`

```python
import pytest
from io import BytesIO

from app.core.exceptions import LyricsEmptyException

@pytest.mark.asyncio
class TestGenerateEndpoint:
    """测试生成接口"""

    async def test_generate_success(self, client: AsyncClient):
        """测试成功生成"""
        # 准备数据
        lyrics = "测试歌词"
        midi_content = b"MThd\x00\x00\x00\x06\x00\x00\x00\x01\x00\x60"  # 简化的 MIDI

        files = {"melody_file": ("test.mid", BytesIO(midi_content), "audio/midi")}
        data = {"lyrics": lyrics}

        # 发送请求
        response = await client.post("/api/v1/generate", data=data, files=files)

        # 验证
        assert response.status_code == 200
        result = response.json()
        assert result["code"] == 200
        assert result["data"]["task_id"] is not None

    async def test_generate_missing_lyrics(self, client: AsyncClient):
        """测试缺少歌词"""
        files = {"melody_file": ("test.mid", BytesIO(b"MThd"), "audio/midi")}
        data = {"lyrics": ""}

        response = await client.post("/api/v1/generate", data=data, files=files)

        assert response.status_code == 400

    async def test_generate_missing_file(self, client: AsyncClient):
        """测试缺少文件"""
        data = {"lyrics": "测试"}

        response = await client.post("/api/v1/generate", data=data)

        assert response.status_code == 400
```

---

## 9. 部署实施

### 9.1 Dockerfile

**文件**: `backend/Dockerfile`

```dockerfile
FROM python:3.9-slim

WORKDIR /app

# 安装系统依赖
RUN apt-get update && apt-get install -y \
    libsndfile1 \
    && rm -rf /var/lib/apt/lists/*

# 复制依赖文件
COPY requirements.txt .

# 安装 Python 依赖
RUN pip install --no-cache-dir -r requirements.txt

# 复制应用代码
COPY . .

# 创建必要的目录
RUN mkdir -p uploads outputs models

# 暴露端口
EXPOSE 8000

# 启动命令
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 9.2 docker-compose.yml

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - ./backend/models:/app/models:ro
      - ./backend/outputs:/app/outputs
    environment:
      - MODEL_DEVICE=cuda
      - MODEL_PRELOAD=true
    deploy:
      resources:
        reservations:
          memory: 4G
        limits:
          memory: 8G
    restart: unless-stopped

  frontend:
    build: ./frontend
    ports:
      - "3000:80"
    depends_on:
      - backend
    environment:
      - VITE_API_URL=http://localhost:8000
    restart: unless-stopped
```

---

## 附录

### A. 开发检查清单

- [ ] 后端环境搭建完成
- [ ] 前端环境搭建完成
- [ ] 模型文件准备就绪
- [ ] 数据库/文件存储配置
- [ ] API 开发完成
- [ ] 前端页面开发完成
- [ ] 单元测试编写
- [ ] 集成测试编写
- [ ] 本地测试通过
- [ ] Docker 镜像构建
- [ ] 部署脚本准备

### B. 依赖版本锁定

| 包名 | 版本 | 用途 |
|------|------|------|
| fastapi | 0.109.0 | Web 框架 |
| pydantic | 2.5.3 | 数据验证 |
| torch | 2.1.2 | 深度学习 |
| librosa | 0.10.1 | 音频处理 |
| react | 18.2.0 | 前端框架 |
| typescript | 5.3.3 | 类型系统 |

---

**文档结束**

本文档随《requirements.md v1.1》冻结，如有变更需更新关联文档。
