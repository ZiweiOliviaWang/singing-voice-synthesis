# 歌声生成应用（MVP）技术规格说明书

| 项目信息 | |
|---------|---|
| **文档级别** | MVP / 可落地 / 可冻结 |
| **目标周期** | 15 天 |
| **目标读者** | 架构师 / AI 工程 / Full-stack |
| **产品角色定位** | AI 产品经理主导 |
| **版本** | v1.1 |
| **更新日期** | 2025-01-02 |
| **文档状态** | 待审核 |

---

## 文档修订历史

| 版本 | 日期 | 修订内容 | 修订人 | 审核人 |
|------|------|----------|--------|--------|
| v1.0 | 2025-01-02 | 初始版本，完善技术细节 | AI | - |
| v1.1 | 2025-01-02 | 补充架构设计、数据模型、安全性设计 | AI | - |

---

## 目录

1. [项目概述](#1-项目概述)
2. [系统架构设计](#2-系统架构设计)
3. [数据模型定义](#3-数据模型定义)
4. [模型集成规范](#4-模型集成规范)
5. [状态管理设计](#5-状态管理设计)
6. [功能需求](#6-功能需求)
7. [非功能需求](#7-非功能需求)
8. [接口定义](#8-接口定义)
9. [安全性设计](#9-安全性设计)
10. [错误码定义](#10-错误码定义)
11. [前端设计规范](#11-前端设计规范)
12. [监控与可观测性](#12-监控与可观测性)
13. [项目结构](#13-项目结构)
14. [环境配置](#14-环境配置)
15. [测试策略](#15-测试策略)
16. [部署方案](#16-部署方案)
17. [验收标准](#17-验收标准)
18. [后续扩展](#18-后续扩展)
19. [附录](#附录)

---

## 1. 项目概述

### 1.1 产品目标

构建一个 Web 应用，使用户能够通过「歌词 + 旋律输入」生成一段可播放的人声演唱音频。

### 1.2 成功标准

| 标准 | 要求 | 验证方式 |
|------|------|----------|
| 用户体验 | 用户能在 3 分钟内完成一次生成 | 计时测试 |
| 输出格式 | 输出为 .wav 格式 | 文件格式验证 |
| 音质要求 | 声音"像人在唱歌"，可识别歌词 | 人工听测 |
| 可用性 | 7 项验收条件全部满足 | 验收清单 |

### 1.3 非目标（Out of Scope）

- 情绪控制（悲伤/激情/等）
- 风格模仿（某歌手声音）
- 多音色切换
- 实时生成
- 商用版权设计
- 用户账户系统
- 历史记录存储

### 1.4 技术约束

| 约束项 | 限制值 | 理由 |
|--------|--------|------|
| 并发支持 | 单任务 | MVP 范围限制 |
| 推理时间 | ≤ 60 秒 | 用户体验可接受范围 |
| 文件大小 | ≤ 10MB | 服务器资源限制 |
| 音色 | 单一固定音色 | 简化实现 |
| 支持格式 | .mid, .wav, .mp3 | 技术栈限制 |

---

## 2. 系统架构设计

### 2.1 系统架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         用户浏览器                               │
│                    (React + TypeScript)                         │
└─────────────────────────────┬───────────────────────────────────┘
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       反向代理 (可选)                            │
│                         Nginx / Caddy                           │
└─────────────────────────────┬───────────────────────────────────┘
                              │ HTTP
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      FastAPI 应用层                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    API 路由层                            │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │   │
│  │  │ /generate    │  │ /health      │  │ /tasks/:id   │  │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    业务逻辑层                            │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │   │
│  │  │ GenerateSvc  │  │ AudioProcess │  │ PitchExtract │  │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   模型推理层                             │   │
│  │  ┌──────────────────────────────────────────────────┐  │   │
│  │  │           SingingModel (So-VITS-SVC)             │  │   │
│  │  │  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐ │  │   │
│  │  │  │ Loader │→ │ Preproc│→ │ Inference│→│Postproc││  │   │
│  │  │  └────────┘  └────────┘  └────────┘  └────────┘ │  │   │
│  │  └──────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                ┌─────────────┼─────────────┐
                ▼             ▼             ▼
         ┌──────────┐  ┌──────────┐  ┌──────────┐
         │ 文件存储 │  │ 日志系统 │  │ 指标系统 │
         │ outputs/ │  │ logging  │  │ metrics  │
         └──────────┘  └──────────┘  └──────────┘
                              ▲
                              │ GPU (可选)
                        ┌──────────┐
                        │  CUDA    │
                        └──────────┘
```

### 2.2 数据流图

```
用户输入                          内部处理                        输出
    │                              │                             │
    ▼                              ▼                             ▼
┌────────┐   歌词文本   ┌─────────────┐   对齐后    ┌──────────┐
│ 歌词   │──────────────►│ TextProcessor│────────────►│          │
│ 输入框 │              │ (对齐/分词)  │             │          │
└────────┘              └─────────────┘             │          │
                                                  ┌─┴────────┐ │
    │                  ┌─────────────┐           │  Model   │ │
┌────────┐  旋律文件   │ PitchExtract │  Pitch    │ Manager  │ │
│ 旋律   │─────────────►│ (音频/MIDI) │──────────►│          │ │
│ 上传   │              └─────────────┘           │          │▼│
└────────┘                                         │ So-VITS  │ │
                                                   │  -SVC    │ │
    │                  ┌─────────────┐           │          │ │
┌────────┐  生成请求   │ GenerateSvc │  Request  │          │ │
│生成按钮│─────────────►│ (编排器)    │──────────►│          │ │
└────────┘              └─────────────┘           └──────────┘ │
                                                          │    │
                                                          ▼    ▼
                                                      ┌──────────┐
                                                      │ .wav 文件│
                                                      └──────────┘
```

### 2.3 组件职责

| 组件 | 职责 | 接口 |
|------|------|------|
| API 路由层 | 处理 HTTP 请求、参数验证、响应封装 | REST API |
| GenerateSvc | 生成任务编排、状态管理 | 内部服务 |
| AudioProcess | 音频文件解析、格式转换 | 内部服务 |
| PitchExtract | Pitch 提取（从音频/MIDI） | 内部服务 |
| TextProcessor | 歌词对齐、预处理 | 内部服务 |
| SingingModel | 模型加载、推理、资源管理 | 内部服务 |
| FileStorage | 临时文件存储、清理 | 文件系统 |

---

## 3. 数据模型定义

### 3.1 内部数据结构

#### 3.1.1 GenerateRequest

```python
class GenerateRequest(BaseModel):
    """生成请求数据模型"""
    lyrics: str                    # 歌词文本，1-2000 字符
    melody_filename: str           # 上传的旋律文件名
    melody_format: MelodyFormat    # 旋律格式枚举
    request_id: str = Field(default_factory=lambda: uuid4().hex)

    class Config:
        schema_extra = {
            "example": {
                "lyrics": "在这里写下你的歌词",
                "melody_filename": "melody.mid",
                "melody_format": "midi"
            }
        }
```

#### 3.1.2 GenerateResponse

```python
class GenerateResponse(BaseModel):
    """生成响应数据模型"""
    code: int                      # 业务状态码
    status: Literal["success", "error", "processing"]
    data: Optional[GenerateData]   # 响应数据
    message: str                   # 提示信息

class GenerateData(BaseModel):
    """生成结果数据"""
    task_id: str                   # 任务 ID
    audio_url: Optional[str]       # 音频文件 URL（完成后）
    duration: Optional[float]      # 音频时长（秒）
    estimated_time: Optional[int]  # 预计剩余时间（秒）
```

#### 3.1.3 TaskInfo

```python
class TaskStatus(str, Enum):
    """任务状态枚举"""
    PENDING = "pending"           # 等待处理
    PROCESSING = "processing"     # 处理中
    COMPLETED = "completed"       # 已完成
    FAILED = "failed"             # 已失败
    CANCELLED = "cancelled"       # 已取消

class TaskInfo(BaseModel):
    """任务信息"""
    task_id: str
    status: TaskStatus
    progress: int = Field(ge=0, le=100)  # 进度百分比
    created_at: datetime
    updated_at: datetime
    error_code: Optional[int] = None
    error_message: Optional[str] = None
    result_url: Optional[str] = None
```

#### 3.1.4 MelodyFormat

```python
class MelodyFormat(str, Enum):
    """旋律文件格式"""
    MIDI = "midi"      # .mid, .midi
    WAV = "wav"        # .wav
    MP3 = "mp3"        # .mp3
```

### 3.2 模型输入输出规格

#### 3.2.1 模型输入

```python
class ModelInput(BaseModel):
    """歌声生成模型输入"""
    # 歌词相关
    text: List[str]                # 分词后的歌词列表
    text_lengths: List[int]        # 每个词的长度

    # 旋律相关
    pitch: np.ndarray              # Pitch 序列 (shape: [T])
    pitch_lengths: int             # Pitch 序列长度

    # 音色参数（固定）
    speaker_id: int = 0            # 说话人 ID（固定值）

    # 其他参数（固定）
    noise_scale: float = 0.667     # 噪声控制
    noise_scale_w: float = 0.8     # 基础噪声
    length_scale: float = 1.0      # 长度缩放
```

#### 3.2.2 模型输出

```python
class ModelOutput(BaseModel):
    """歌声生成模型输出"""
    audio: np.ndarray              # 生成的音频数据 (shape: [T])
    sampling_rate: int = 44100     # 采样率
```

---

## 4. 模型集成规范

### 4.1 模型加载策略

| 策略项 | 说明 |
|--------|------|
| 加载时机 | 应用启动时预加载 |
| 加载方式 | 懒加载（首次请求时）或 预加载（配置项控制） |
| 卸载策略 | 不卸载（常驻内存） |
| 异常处理 | 加载失败时服务不可用，返回 503 |
| 超时设置 | 加载超时 300 秒 |

### 4.2 模型配置

```yaml
# models/config.json
{
  "model_type": "So-VITS-SVC",
  "checkpoint_path": "./models/checkpoint.pth",
  "config_path": "./models/config.json",
  "speaker_id": 0,
  "sampling_rate": 44100,
  "hop_length": 512,
  "win_length": 2048,
  "n_fft": 2048
}
```

### 4.3 推理参数（固定值）

```python
INFERENCE_CONFIG = {
    # 模型参数（不可修改）
    "speaker_id": 0,
    "noise_scale": 0.667,
    "noise_scale_w": 0.8,
    "length_scale": 1.0,

    # 推理配置
    "device": "cuda",  # 或 "cpu"
    "batch_size": 1,

    # 输出配置
    "output_format": "wav",
    "sampling_rate": 44100,
}
```

### 4.4 资源管理

| 资源 | 限制 | 监控指标 |
|------|------|----------|
| GPU 内存 | 预留 4GB | `nvidia-smi` |
| 系统内存 | 预留 8GB | `/proc/meminfo` |
| 磁盘空间 | outputs/ 目录 10GB | `df -h` |
| 临时文件 | 24 小时后清理 | 定时任务 |

---

## 5. 状态管理设计

### 5.1 任务状态机

```
                    ┌─────────────┐
                    │   PENDING   │  接收请求
                    └──────┬──────┘
                           │ 开始处理
                           ▼
                    ┌─────────────┐
                    │ PROCESSING  │  处理中
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌─────────┐  ┌─────────┐  ┌─────────┐
        │COMPLETED│  │ FAILED  │  │CANCELLED│
        └─────────┘  └─────────┘  └─────────┘
```

### 5.2 状态转换规则

| 当前状态 | 目标状态 | 触发条件 | 操作 |
|----------|----------|----------|------|
| PENDING | PROCESSING | 开始处理 | 分配资源 |
| PROCESSING | COMPLETED | 推理成功 | 保存结果 |
| PROCESSING | FAILED | 任何步骤失败 | 记录错误 |
| PROCESSING | CANCELLED | 用户取消 | 释放资源 |
| PENDING | CANCELLED | 用户取消 | 直接终止 |
| FAILED | - | - | 终态，不可转换 |
| COMPLETED | - | - | 终态，不可转换 |

### 5.3 进度计算

| 阶段 | 进度范围 | 说明 |
|------|----------|------|
| 接收请求 | 0% | PENDING |
| 文件解析 | 1-10% | 解析旋律文件 |
| Pitch 提取 | 11-30% | 提取音高信息 |
| 歌词对齐 | 31-40% | 文本预处理 |
| 模型推理 | 41-90% | 核心生成过程 |
| 后处理 | 91-99% | 音频格式转换 |
| 完成 | 100% | COMPLETED |

### 5.4 超时处理

| 阶段 | 超时时间 | 处理方式 |
|------|----------|----------|
| 文件解析 | 10 秒 | 返回 1007 |
| Pitch 提取 | 30 秒 | 返回 1005 |
| 模型推理 | 60 秒 | 返回 1006 |
| 整体流程 | 90 秒 | 返回 1006 |

---

## 6. 功能需求

### FR-1：歌词输入

| 属性 | 值 |
|------|-----|
| 优先级 | P0 |
| 输入格式 | 多行纯文本 |
| 长度限制 | 1 - 2000 字符 |
| 编码 | UTF-8 |
| 验证规则 | 非空检查 |

**验收标准**：
- 空文本 → 返回 1001
- 超过 2000 字符 → 返回 1008
- 包含非法字符 → 返回 1009
- 合法文本 → 进入生成流程

### FR-2：旋律输入

| 属性 | 值 |
|------|-----|
| 优先级 | P0 |
| 支持格式 | .mid, .midi, .wav, .mp3 |
| 文件大小 | ≤ 10MB |
| 时长要求 | ≥ 3 秒，≤ 120 秒 |

**验收标准**：
- 无文件 → 返回 1002
- 不支持的格式 → 返回 1003
- 文件过大 → 返回 1004
- 时长过短/过长 → 返回 1010
- Pitch 提取失败 → 返回 1005

### FR-3：歌声生成

| 属性 | 值 |
|------|-----|
| 优先级 | P0 |
| 处理模式 | 同步（MVP） |
| 超时时间 | 90 秒 |
| 重试策略 | 不重试 |

**内部流程**：
```
1. 文件验证 (1%)
2. 解析旋律文件 (10%)
3. 提取 Pitch (30%)
   ├── MIDI: 解析 note 数据
   └── 音频: 使用 pyin/crepe 提取
4. 歌词对齐 (40%)
5. 模型推理 (90%)
6. 格式转换 (99%)
7. 保存文件 (100%)
```

### FR-4：结果展示

| 属性 | 值 |
|------|-----|
| 优先级 | P0 |
| 输出格式 | WAV (PCM 16-bit, 44.1kHz) |
| 播放方式 | HTML5 Audio |
| 下载方式 | 直接下载链接 |
| 保留时间 | 24 小时后删除 |

---

## 7. 非功能需求

### 7.1 性能要求

| 指标 | 目标值 | 测量方式 |
|------|--------|----------|
| API 响应时间 | P50 < 1s, P95 < 5s | Prometheus |
| 页面加载时间 | < 3s | Lighthouse |
| 推理时间 | ≤ 60s | 日志统计 |
| 内存占用 | ≤ 8GB | 系统监控 |

### 7.2 可用性要求

| 指标 | 目标值 |
|------|--------|
| 服务可用性 | 99% (MVP 阶段) |
| 错误提示 | 用户可理解的中文 |
| 页面容错 | 部分失败不影响整体 |

### 7.3 兼容性要求

| 类别 | 要求 |
|------|------|
| 浏览器 | Chrome 90+, Firefox 88+, Safari 14+ |
| Python | 3.9, 3.10, 3.11 |
| GPU | CUDA 11.8+ (可选) |

### 7.4 安全性要求

| 类别 | 要求 |
|------|------|
| 文件上传 | 魔数验证、类型检查 |
| 输入验证 | 长度限制、格式校验 |
| 资源限制 | 文件大小、并发数 |
| 错误信息 | 不暴露系统内部信息 |

---

## 8. 接口定义

### 8.1 生成接口

**Endpoint**: `POST /api/v1/generate`

**Content-Type**: `multipart/form-data`

**Request**:

```yaml
lyrics: string          # 歌词，1-2000 字符
melody_file: file       # 文件对象
```

**Response (200)**:

```json
{
  "code": 200,
  "status": "success",
  "data": {
    "task_id": "abc123",
    "audio_url": "https://api.example.com/outputs/abc123.wav",
    "duration": 45.2
  },
  "message": "生成成功"
}
```

**Response (错误)**:

```json
{
  "code": 1001,
  "status": "error",
  "data": null,
  "message": "歌词不能为空"
}
```

### 8.2 任务查询接口

**Endpoint**: `GET /api/v1/tasks/{task_id}`

**Response**:

```json
{
  "code": 200,
  "status": "success",
  "data": {
    "task_id": "abc123",
    "status": "processing",
    "progress": 65,
    "created_at": "2025-01-02T10:00:00Z",
    "updated_at": "2025-01-02T10:00:30Z",
    "result_url": null
  }
}
```

### 8.3 健康检查接口

**Endpoint**: `GET /api/v1/health`

**Response**:

```json
{
  "code": 200,
  "status": "healthy",
  "data": {
    "status": "healthy",
    "model_loaded": true,
    "gpu_available": true,
    "gpu_memory_used": "3.2GB",
    "version": "1.0.0"
  }
}
```

### 8.4 请求限制

| 限制项 | 值 |
|--------|-----|
| Content-Type | multipart/form-data |
| 请求体大小 | ≤ 12MB |
| 并发请求数 | 1 |
| 超时时间 | 90 秒 |

---

## 9. 安全性设计

### 9.1 文件上传安全

| 检查项 | 实现方式 |
|--------|----------|
| 文件扩展名 | 白名单验证 |
| 文件类型 | Magic Number 验证 |
| 文件大小 | 10MB 限制 |
| 文件名 | 随机重命名 |
| 存储位置 | 隔离目录 |

**Magic Number 列表**：

```python
MAGIC_NUMBERS = {
    b'MThd': 'midi',      # MIDI
    b'ID3': 'mp3',        # MP3
    b'\xff\xfb': 'mp3',   # MP3
    b'RIFF': 'wav',       # WAV
}
```

### 9.2 输入验证

| 输入项 | 验证规则 |
|--------|----------|
| 歌词 | 1-2000 字符，UTF-8 编码 |
| 文件 | 扩展名、Magic Number、大小 |
| task_id | UUID hex 格式 |

### 9.3 资源限制

| 资源 | 限制 |
|------|------|
| 磁盘空间 | outputs/ 目录 10GB 报警 |
| 内存使用 | 单任务 8GB 上限 |
| CPU 使用 | 单核限制 |
| 临时文件 | 24 小时清理 |

### 9.4 CORS 配置

```python
CORS_ORIGINS = [
    "http://localhost:3000",
    "http://localhost:5173",
]

CORS_METHODS = ["POST", "GET", "OPTIONS"]

CORS_HEADERS = ["Content-Type", "X-Request-ID"]
```

---

## 10. 错误码定义

### 10.1 标准错误码

| 错误码 | HTTP | 说明 | 可重试 |
|--------|------|------|--------|
| 200 | 200 | 成功 | - |
| 1001 | 400 | 歌词为空 | 否 |
| 1002 | 400 | 旋律文件缺失 | 否 |
| 1003 | 415 | 不支持的文件格式 | 否 |
| 1004 | 413 | 文件过大（>10MB） | 否 |
| 1005 | 500 | Pitch 提取失败 | 否 |
| 1006 | 500 | 模型推理失败 | 否 |
| 1007 | 500 | 音频生成失败 | 否 |
| 1008 | 400 | 歌词过长（>2000字符） | 否 |
| 1009 | 400 | 歌词包含非法字符 | 否 |
| 1010 | 400 | 音频时长不符合要求 | 否 |
| 1011 | 404 | 任务不存在 | 否 |
| 1012 | 503 | 服务不可用（模型未加载） | 是 |
| 1013 | 429 | 请求过于频繁 | 是 |
| 1014 | 408 | 请求超时 | 是 |

### 10.2 错误响应格式

```json
{
  "code": 1001,
  "status": "error",
  "data": null,
  "message": "歌词不能为空",
  "details": {
    "field": "lyrics",
    "constraint": "min_length=1"
  },
  "request_id": "abc123",
  "timestamp": "2025-01-02T10:00:00Z"
}
```

---

## 11. 前端设计规范

### 11.1 页面布局

```
┌────────────────────────────────────────────────────────────┐
│  Header: 歌声生成 MVP                                       │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  歌词输入                                            │ │
│  │  ┌────────────────────────────────────────────────┐  │ │
│  │  │                                                │  │ │
│  │  │  在这里输入歌词...                             │  │ │
│  │  │                                                │  │ │
│  │  │                                                │  │ │
│  │  └────────────────────────────────────────────────┘  │ │
│  │  字符数: 0/2000                                     │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  旋律上传                                            │ │
│  │  ┌────────────────────────────────────────────────┐  │ │
│  │  │         📁 拖拽文件到此处 或 点击选择            │  │ │
│  │  │        支持: .mid, .wav, .mp3 (≤10MB)           │  │ │
│  │  └────────────────────────────────────────────────┘  │ │
│  │  已选择: melody.mid (45KB)                          │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │            [ 生成歌声 ]                               │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  进度: ████████████░░░░░░░░ 65% 正在生成...          │ │
│  │  预计剩余时间: 20 秒                                  │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  ▶  播放          00:45 / 00:45                       │ │
│  │  ═══════════════════════════════════════════════════  │ │
│  │              [ ⬇ 下载音频 ]                          │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### 11.2 状态管理

| 状态 | UI 表现 |
|------|---------|
| IDLE | 显示输入表单，生成按钮禁用 |
| READY | 显示输入表单，生成按钮启用 |
| UPLOADING | 上传进度条 |
| GENERATING | 显示进度，禁用所有输入 |
| SUCCESS | 显示播放器和下载按钮 |
| ERROR | 显示错误信息 |

### 11.3 交互规范

| 操作 | 响应时间 | 反馈 |
|------|----------|------|
| 输入歌词 | 实时 | 字符计数更新 |
| 选择文件 | < 100ms | 文件信息显示 |
| 点击生成 | 立即 | 转入 GENERATING 状态 |
| 生成完成 | - | 自动转入 SUCCESS 状态 |

---

## 12. 监控与可观测性

### 12.1 日志规范

**日志级别**：

| 级别 | 用途 | 示例 |
|------|------|------|
| DEBUG | 调试信息 | "Pitch array shape: (1200,)" |
| INFO | 关键流程 | "Task abc123 started processing" |
| WARNING | 可恢复的异常 | "Pitch extraction took 25s" |
| ERROR | 错误但服务继续 | "Model inference failed for task abc123" |
| CRITICAL | 服务不可用 | "Model failed to load" |

**日志格式**：

```json
{
  "timestamp": "2025-01-02T10:00:00Z",
  "level": "INFO",
  "message": "Task started",
  "context": {
    "task_id": "abc123",
    "lyrics_length": 45,
    "file_type": "midi"
  },
  "request_id": "req_123"
}
```

### 12.2 指标收集

| 指标 | 类型 | 标签 |
|------|------|------|
| api_requests_total | Counter | endpoint, status |
| api_duration_seconds | Histogram | endpoint |
| model_inference_duration | Histogram | success |
| task_status | Gauge | status |

### 12.3 告警规则（可选）

| 告警 | 条件 | 级别 |
|------|------|------|
| 错误率过高 | 5xx > 5% | WARNING |
| 推理时间过长 | P95 > 70s | WARNING |
| 内存不足 | < 1GB 可用 | CRITICAL |
| 磁盘空间不足 | < 2GB 可用 | CRITICAL |

---

## 13. 项目结构

### 13.1 目录结构

```
AI_music_genration/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                    # FastAPI 应用入口
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── deps.py                # 依赖注入
│   │   │   └── v1/
│   │   │       ├── __init__.py
│   │   │       ├── generate.py        # 生成接口
│   │   │       ├── tasks.py           # 任务查询
│   │   │       └── health.py          # 健康检查
│   │   ├── core/
│   │   │   ├── __init__.py
│   │   │   ├── config.py              # 配置管理
│   │   │   ├── security.py            # 安全相关
│   │   │   └── logging.py             # 日志配置
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── schemas.py             # Pydantic 模型
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── generate_service.py    # 生成服务
│   │   │   ├── audio_service.py       # 音频处理
│   │   │   ├── pitch_service.py       # Pitch 提取
│   │   │   └── model_service.py       # 模型管理
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── file_utils.py          # 文件工具
│   │       └── validators.py          # 验证器
│   ├── tests/
│   │   ├── __init__.py
│   │   ├── conftest.py
│   │   ├── test_api/
│   │   ├── test_services/
│   │   └── test_utils/
│   ├── models/                        # 预训练模型
│   │   ├── checkpoint.pth
│   │   └── config.json
│   ├── outputs/                       # 生成结果
│   ├── uploads/                       # 临时上传
│   ├── requirements.txt
│   ├── .env.example
│   └── README.md
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── LyricsInput.tsx
│   │   │   ├── MelodyUpload.tsx
│   │   │   ├── AudioPlayer.tsx
│   │   │   └── ProgressBar.tsx
│   │   ├── pages/
│   │   │   └── GeneratePage.tsx
│   │   ├── services/
│   │   │   └── api.ts
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── hooks/
│   │   │   └── useGenerate.ts
│   │   ├── utils/
│   │   │   └── validation.ts
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── public/
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── tailwind.config.js
│
├── docs/
│   ├── requirements.md
│   └── api.md
│
├── .gitignore
└── README.md
```

---

## 14. 环境配置

### 14.1 后端环境

**系统要求**：
- Python 3.9+
- CUDA 11.8+ (GPU 可选)
- 8GB+ RAM

**requirements.txt**：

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

# 日志监控
loguru==0.7.2

# 测试
pytest==7.4.4
pytest-asyncio==0.23.3
httpx==0.26.0
```

### 14.2 环境变量

```bash
# .env.example

# 服务配置
HOST=0.0.0.0
PORT=8000
DEBUG=false
ENVIRONMENT=development

# 模型配置
MODEL_PATH=./models/checkpoint.pth
CONFIG_PATH=./models/config.json
MODEL_PRELOAD=true

# GPU 配置
USE_GPU=true
GPU_DEVICE=0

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

## 15. 测试策略

### 15.1 后端测试

**测试矩阵**：

| 测试类型 | 工具 | 覆盖率目标 |
|----------|------|------------|
| 单元测试 | pytest | ≥ 70% |
| 集成测试 | pytest | ≥ 50% |
| API 测试 | pytest+httpx | 100% |

**关键测试用例**：

```python
# 文件验证测试
def test_upload_invalid_file_format()
def test_upload_file_too_large()
def test_upload_valid_midi_file()

# 服务层测试
def test_pitch_extraction_from_midi()
def test_pitch_extraction_from_audio()
def test_model_inference()

# API 测试
def test_generate_success()
def test_generate_missing_lyrics()
def test_generate_invalid_melody()
def test_task_query()
def test_health_check()
```

### 15.2 前端测试

| 测试类型 | 工具 | 目标 |
|----------|------|------|
| 组件测试 | vitest | ≥ 50% |
| E2E 测试 | Playwright | 核心流程 |

### 15.3 测试数据

| 类型 | 数据 |
|------|------|
| MIDI | 测试旋律文件 (5MB) |
| 音频 | 测试哼唱文件 (3MB) |
| 歌词 | 中英文测试文本 |

---

## 16. 部署方案

### 16.1 本地开发

```bash
# 后端
cd backend && uvicorn app.main:app --reload

# 前端
cd frontend && npm run dev
```

### 16.2 Docker 部署

**docker-compose.yml**：

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - ./backend/models:/app/models
      - ./backend/outputs:/app/outputs
    environment:
      - USE_GPU=false
    deploy:
      resources:
        reservations:
          memory: 4G

  frontend:
    build: ./frontend
    ports:
      - "3000:80"
    depends_on:
      - backend
```

### 16.3 生产检查清单

| 检查项 | 说明 |
|--------|------|
| DEBUG | 设置为 false |
| CORS | 限制允许的源 |
| 日志级别 | 设置为 INFO |
| 文件清理 | 启用定时任务 |
| 健康检查 | 配置 /health 端点 |
| 资源限制 | 配置容器资源 |

---

## 17. 验收标准

### 17.1 MVP 验收清单

| # | 验收项 | 验证方式 | 状态 |
|---|--------|----------|------|
| 1 | 模型可在本地加载并推理 | 启动日志 | ⬜ |
| 2 | API 可正确处理 MIDI 输入 | API 测试 | ⬜ |
| 3 | API 可正确处理音频输入 | API 测试 | ⬜ |
| 4 | Pitch 提取功能正常 | 单元测试 | ⬜ |
| 5 | 生成的音频可播放 | 人工验证 | ⬜ |
| 6 | 前端可完成完整流程 | E2E 测试 | ⬜ |
| 7 | 错误场景有明确提示 | 手动测试 | ⬜ |
| 8 | 可录屏演示 | 人工 | ⬜ |

### 17.2 性能验收

| 指标 | 目标 | 验收方式 |
|------|------|----------|
| MIDI 处理时间 | < 10s | 计时测试 |
| 音频 Pitch 提取 | < 30s | 计时测试 |
| 模型推理时间 | < 60s | 计时测试 |
| 端到端时间 | < 90s | 计时测试 |

---

## 18. 后续扩展

以下功能**不在 MVP 范围内**，严禁实现：

| 功能 | 优先级 | 备注 |
|------|--------|------|
| 多音色模型 | P1 | v1.1 |
| 用户系统 | P1 | v1.2 |
| 历史记录 | P2 | v1.2 |
| 异步任务队列 | P1 | v1.1 |
| 实时进度推送 | P2 | v1.1 |
| 情绪控制 | P3 | v2.0 |
| 风格迁移 | P3 | v2.0 |

---

## 附录

### A. 术语表

| 术语 | 说明 |
|------|------|
| Pitch | 音高，音频的基础频率 |
| MIDI | Musical Instrument Digital Interface |
| VITS | Conditional Variational Autoencoder with Adversarial Learning for End-to-End Text-to-Speech |
| So-VITS-SVC | 基于 VITS 的歌声转换模型 |

### B. 参考资料

| 资源 | 链接 |
|------|------|
| So-VITS-SVC | https://github.com/svc-develop-team/so-vits-svc |
| FastAPI | https://fastapi.tiangolo.com/ |
| React | https://react.dev/ |
| librosa | https://librosa.org/ |

### C. 变更日志

| 日期 | 版本 | 变更内容 |
|------|------|----------|
| 2025-01-02 | v1.1 | 补充架构设计、数据模型、安全性 |
| 2025-01-02 | v1.0 | 初始版本 |

---

**文档状态**: 待架构师审核

**审核签名**:

| 角色 | 姓名 | 签名 | 日期 |
|------|------|------|------|
| 产品经理 | - | - | - |
| 架构师 | - | - | - |
| 技术负责人 | - | - | - |
