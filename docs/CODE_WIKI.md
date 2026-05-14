# Devalang Code Wiki

## 目录

- [项目概述](#项目概述)
- [整体架构](#整体架构)
- [核心模块详解](#核心模块详解)
  - [Engine（引擎模块）](#engine引擎模块)
  - [Language（语言模块）](#language语言模块)
  - [Services（服务模块）](#services服务模块)
  - [Platform（平台模块）](#platform平台模块)
  - [Tools（工具模块）](#tools工具模块)
  - [Shared（共享模块）](#shared共享模块)
  - [Web（WASM模块）](#webwasm模块)
- [关键类和函数说明](#关键类和函数说明)
- [依赖关系](#依赖关系)
- [项目运行方式](#项目运行方式)
- [示例脚本说明](#示例脚本说明)

---

## 项目概述

**Devalang** 是一个用于音乐创作和声音设计的领域特定语言（DSL）。它允许用户通过类似编写代码的方式来创作音乐、控制系统声音、合成音频和渲染输出。

### 核心特性

- **核心语言**：完整的词法分析器、解析器、模式系统、合成器、滤波器
- **效果器**：混响、延迟、失真、合唱等音频效果
- **变量系统**：`let`、`const`、`var` 支持作用域控制
- **控制流**：`for`、`if`、`else`、`loop` 循环结构
- **事件系统**：基于 `on` 和 `emit` 的响应式编程
- **模块系统**：`load`、`import`、`export`、`use` 支持代码复用
- **插件系统**：支持 WASM 插件扩展

---

## 整体架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                           Devalang                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐               │
│  │    CLI      │   │    WASM     │   │   Plugin     │               │
│  │   Tools     │   │    API      │   │    SDK       │               │
│  └──────┬──────┘   └──────┬──────┘   └─────────────┘               │
│         │                 │                                          │
│         ▼                 ▼                                          │
│  ┌─────────────────────────────────────────────────────┐            │
│  │                    Engine                             │            │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌───────────┐  │            │
│  │  │  Audio  │ │  Synth  │ │Effects  │ │ Generator │  │            │
│  │  └─────────┘ └─────────┘ └─────────┘ └───────────┘  │            │
│  └──────────────────────────┬──────────────────────────┘            │
│                             │                                        │
│                             ▼                                        │
│  ┌─────────────────────────────────────────────────────┐            │
│  │                   Language                           │            │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌───────────┐  │            │
│  │  │  Lexer  │ │ Parser  │ │  AST    │ │Preprocessor│ │            │
│  │  └─────────┘ └─────────┘ └─────────┘ └───────────┘  │            │
│  └─────────────────────────────────────────────────────┘            │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 核心依赖

```
┌──────────────────────────────────────────────────────────────────────┐
│                          src/rust/lib.rs                              │
│                    (主入口，模块编排)                                  │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │    engine    │  │   language    │  │    shared     │               │
│  │    音频引擎    │  │    语法解析    │  │    共享工具    │               │
│  └──────────────┘  └──────────────┘  └──────────────┘               │
│                                                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │   platform    │  │    services   │  │     web       │               │
│  │   平台配置     │  │    构建服务    │  │   WASM绑定    │               │
│  └──────────────┘  └──────────────┘  └──────────────┘               │
│                                                                       │
│  ┌──────────────┐                                                    │
│  │    tools      │                                                    │
│  │   CLI工具     │                                                    │
│  └──────────────┘                                                    │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 核心模块详解

### Engine（引擎模块）

**路径**: `src/rust/engine/`

引擎模块是 Devalang 的核心，负责音频生成、合成、效果处理和事件管理。

#### audio（音频子系统）

**路径**: `src/rust/engine/audio/`

```
audio/
├── mod.rs                 # 模块入口
├── generator.rs          # 音符生成器
├── synth.rs              # 合成器核心
├── settings.rs           # 音频设置
├── encoders.rs           # 音频编码器
├── lfo.rs                # 低频振荡器
├── automation.rs          # 自动化曲线
├── events.rs             # 音频事件
├── midi.rs               # MIDI处理
├── mixer.rs              # 混音器
├── nodes.rs              # 音频节点
├── graph.rs              # 音频图
├── fx.rs                 # 效果器接口
├── evaluator.rs           # 表达式求值
│
├── effects/              # 效果器系统
│   ├── mod.rs
│   ├── registry.rs       # 效果器注册表
│   ├── chain.rs          # 效果链
│   ├── test_registry.rs
│   └── processors/       # 效果处理器
│       ├── mod.rs
│       ├── reverb.rs
│       ├── delay.rs
│       ├── distortion.rs
│       ├── chorus.rs
│       ├── flanger.rs
│       ├── phaser.rs
│       ├── tremolo.rs
│       ├── vibrato.rs
│       ├── lowpass.rs
│       ├── highpass.rs
│       ├── bandpass.rs
│       ├── compressor.rs
│       ├── gate.rs
│       ├── drive.rs
│       ├── bitcrush.rs
│       ├── stereo.rs
│       ├── reverse.rs
│       ├── speed.rs
│       ├── slice.rs
│       ├── freeze.rs
│       ├── stretch.rs
│       ├── roll.rs
│       ├── monoizer.rs
│       ├── lfo.rs
│       └── super_trait.rs
│
├── synth/                # 合成器类型
│   ├── types/
│   │   ├── mod.rs
│   │   ├── arp.rs        # 琶音器
│   │   ├── bass.rs       # 贝斯
│   │   ├── keys.rs       # 键盘
│   │   ├── lead.rs       # 主旋律
│   │   ├── pad.rs        # 垫音
│   │   ├── pluck.rs      # 弹拨
│   │   └── test_*.rs
│   └── mod.rs
│
├── interpreter/          # 音频解释器
│   ├── mod.rs
│   ├── audio_graph.rs
│   ├── driver/
│   │   ├── mod.rs
│   │   ├── renderer.rs   # 渲染器
│   │   ├── collector.rs  # 事件收集器
│   │   ├── extractor.rs  # 数据提取器
│   │   ├── handler.rs    # 事件处理器
│   │   ├── renderer_graph.rs
│   │   └── test_*.rs
│   └── statements/
│       ├── mod.rs
│       ├── arrow_call.rs
│       ├── loop_.rs
│       ├── loop_impl.rs
│       ├── routing.rs
│       ├── sleep.rs
│       ├── tempo.rs
│       ├── trigger.rs
│       └── test_loop.rs
│
└── playback/             # 播放系统
    ├── mod.rs
    └── live.rs
```

##### 关键类型说明

**SynthParams** (`generator.rs`)
```rust
pub struct SynthParams {
    pub waveform: String,              // 波形: sine, saw, square, triangle
    pub attack: f32,                   // 起始时间(秒)
    pub decay: f32,                    // 衰减时间(秒)
    pub sustain: f32,                  // 持续电平(0.0-1.0)
    pub release: f32,                  // 释放时间(秒)
    pub synth_type: Option<String>,    // 合成器类型: pluck, arp, pad, bass, lead, keys
    pub filters: Vec<FilterDef>,       // 滤波器链
    pub options: HashMap<String, f32>, // 配置选项
    pub lfo: Option<LfoParams>,        // LFO调制
}
```

**FunctionContext** (`functions/mod.rs`)
```rust
pub struct FunctionContext {
    pub target: String,                // 目标对象
    pub state: HashMap<String, Value>,  // 累积状态
    pub start_time: f32,               // 开始时间
    pub duration: f32,                 // 持续时间
    pub tempo: f32,                    // 节拍速度
}
```

##### 核心函数

**generate_note** - 生成单音音频
```rust
pub fn generate_note(
    midi_note: u8,          // MIDI音符号(0-127)
    duration_ms: f32,       // 持续时间(毫秒)
    velocity: f32,          // 力度(0.0-1.0)
    params: &SynthParams,   // 合成参数
    sample_rate: u32,        // 采样率
) -> Result<Vec<f32>>
```

**generate_chord** - 生成和弦音频
```rust
pub fn generate_chord(
    midi_notes: &[u8],       // MIDI音符号数组
    duration_ms: f32,
    velocity: f32,
    params: &SynthParams,
    sample_rate: u32,
) -> Result<Vec<f32>>
```

#### functions（函数系统）

**路径**: `src/rust/engine/functions/`

```
functions/
├── mod.rs           # 函数注册表
├── note.rs         # 音符函数
├── chord.rs        # 和弦函数
└── effects.rs      # 效果函数
```

##### 内置函数列表

| 函数名 | 说明 | 参数 |
|--------|------|------|
| `note()` | 设置音符 | MIDI音符号 |
| `chord()` | 设置和弦 | 和弦名称或音符列表 |
| `duration()` | 设置持续时间 | 拍数或毫秒 |
| `velocity()` | 设置力度 | 0.0-1.0 或 0-127 |
| `pan()` | 设置声像 | -1.0到1.0 |
| `detune()` | 设置音高微调 | 音分 |
| `spread()` | 设置立体声展开 | 0.0-1.0 |
| `gain()` | 设置增益 | 分贝值 |
| `attack()` | 设置起始时间 | 秒 |
| `release()` | 设置释放时间 | 秒 |
| `delay()` | 延迟效果 | 延迟参数 |
| `reverb()` | 混响效果 | 混响参数 |
| `drive()` | 驱动效果 | 驱动参数 |
| `chorus()` | 合唱效果 | 合唱参数 |
| `flanger()` | 镶边效果 | 镶边参数 |
| `phaser()` | 移相效果 | 移相参数 |
| `compressor()` | 压缩效果 | 压缩参数 |
| `distortion()` | 失真效果 | 失真参数 |

#### events（事件系统）

**路径**: `src/rust/engine/events/`

事件系统支持响应式编程，允许用户定义事件处理器。

```rust
pub struct EventHandler {
    pub event_name: String,    // 事件名称
    pub body: Vec<Statement>, // 事件处理代码
    pub once: bool,           // 是否只执行一次
    pub args: Option<Vec<Value>>, // 事件参数
}

pub struct EventPayload {
    pub event_name: String,
    pub data: HashMap<String, Value>,
    pub timestamp: f32,
}
```

##### 内置事件

| 事件名 | 说明 |
|--------|------|
| `beat` | 节拍事件 |
| `bar` | 小节事件 |
| `start` | 开始事件 |
| `end` | 结束事件 |
| `tempo.change` | 节拍变化事件 |
| `note.on` | 音符开始事件 |
| `note.off` | 音符结束事件 |

#### plugin（插件系统）

**路径**: `src/rust/engine/plugin/`

```
plugin/
├── mod.rs
├── loader.rs       # 插件加载器
├── runner.rs       # WASM运行器
└── bindings/       # 插件绑定
    ├── mod.rs
    ├── types.rs
    ├── oscillators.rs
    └── macros.rs
```

#### runtime（运行时）

**路径**: `src/rust/engine/runtime/`

```
runtime/
├── mod.rs
├── scheduler/      # 任务调度器
├── state/          # 状态管理
└── tasks/          # 任务系统
```

#### special_vars（特殊变量）

**路径**: `src/rust/engine/special_vars/`

支持特殊变量，如 `@time`、`@bpm`、`@bar` 等。

#### bridges（桥接）

**路径**: `src/rust/engine/bridges/`

提供与其他系统的桥接功能。

#### curves（曲线）

**路径**: `src/rust/engine/curves/`

支持各种曲线类型用于自动化。

---

### Language（语言模块）

**路径**: `src/rust/language/`

语言模块负责词法分析、语法解析和 AST 生成。

```
language/
├── mod.rs
├── syntax/                 # 语法系统
│   ├── mod.rs
│   ├── lexer/              # 词法分析器
│   │   ├── mod.rs
│   │   ├── lex.rs
│   │   └── utils.rs
│   ├── parser/             # 语法解析器
│   │   ├── mod.rs
│   │   └── driver/
│   │       ├── mod.rs      # 解析入口
│   │       ├── statements/ # 语句解析
│   │       │   ├── mod.rs
│   │       │   ├── core.rs
│   │       │   ├── structure.rs
│   │       │   ├── extended.rs
│   │       │   ├── advanced.rs
│   │       │   └── helpers.rs
│   │       ├── trigger.rs
│   │       ├── effects.rs
│   │       ├── routing.rs
│   │       ├── directive.rs
│   │       ├── duration.rs
│   │       ├── preprocessing.rs
│   │       └── test_*.rs
│   ├── ast/                # 抽象语法树
│   │   ├── mod.rs
│   │   └── nodes/
│   │       └── mod.rs
│   ├── grammar/            # 语法定义
│   ├── tokens/             # 词法标记
│   └── source/             # 源码管理
├── preprocessor/           # 预处理器
│   ├── mod.rs
│   ├── loader/
│   └── resolver/
│       ├── mod.rs
│       ├── value.rs
│       ├── condition.rs
│       ├── loop_.rs
│       ├── pattern.rs
│       ├── group.rs
│       ├── bank.rs
│       ├── call.rs
│       ├── tempo.rs
│       ├── driver.rs
│       ├── spawn.rs
│       ├── trigger.rs
│       └── test_*.rs
├── scope/                  # 作用域管理
│   ├── mod.rs
│   ├── variables.rs
│   └── test_*.rs
├── addons/                 # 插件系统
│   ├── mod.rs
│   └── registry/
│       └── mod.rs
├── diagnostics/            # 诊断系统
├── storage/                # 存储系统
└── support/               # 支持工具
```

#### AST 节点类型

**Value 枚举** (`syntax/ast/nodes/mod.rs`)

```rust
pub enum Value {
    Boolean(bool),
    Number(f32),
    Duration(DurationValue),
    Identifier(String),
    String(String),
    Array(Vec<Value>),
    Map(HashMap<String, Value>),
    Call { name: String, args: Vec<Value> },
    Block(Vec<Statement>),
    Sample(String),
    Beat(String),
    Midi(String),
    Range { start: Box<Value>, end: Box<Value> },
    Unknown,
    Null,
}
```

**StatementKind 枚举**

```rust
pub enum StatementKind {
    Tempo { value: f32, body: Option<Vec<Statement>> },
    Print,
    Pattern { name: String, target: Option<String> },
    Trigger { entity: String, duration: DurationValue, effects: Option<Value> },
    Sleep,
    Call { name: String, args: Vec<Value> },
    Load { source: String, alias: String },
    Use { name: String, alias: Option<String> },
    UsePlugin { author: String, name: String, alias: String },
    Automate { target: String },
    ArrowCall { target: String, method: String, args: Vec<Value> },
    Function { name: String, parameters: Vec<String>, body: Vec<Statement> },
    Assign { target: String, property: String },
    Synth,
    Bank { name: String, alias: Option<String> },
    Let { name: String, value: Option<Value> },
    Var { name: String, value: Option<Value> },
    Const { name: String, value: Option<Value> },
    Group { name: String, body: Vec<Statement>, duration: Option<DurationValue> },
    Spawn { name: String, args: Vec<Value> },
    Loop { count: Value, body: Vec<Statement> },
    For { variable: String, iterable: Value, body: Vec<Statement> },
    If { condition: Value, body: Vec<Statement>, else_body: Option<Vec<Statement>> },
    While { condition: Value, body: Vec<Statement> },
    On { event: String, args: Option<Vec<Value>>, body: Vec<Statement> },
    Emit { event: String, data: Option<Value> },
    Automate { target: String },
    Section { name: String, duration: Option<DurationValue>, body: Vec<Statement> },
    Schedule { events: Vec<(Value, Option<Value>, Vec<Statement>)> },
    // ... 更多类型
}
```

#### 解析入口

**parse 函数** (`syntax/parser/driver/mod.rs`)

```rust
pub fn parse(source: &str, path: PathBuf) -> Result<Vec<Statement>>
```

解析流程:
1. 预处理多行大括号语句
2. 预处理多行方括号语句
3. 预处理多行箭头调用
4. 分行解析，构建语句列表
5. 后处理附加 else 块

---

### Services（服务模块）

**路径**: `src/rust/services/`

服务模块提供高级构建和播放功能。

```
services/
├── mod.rs
├── build/                  # 构建服务
│   ├── mod.rs
│   ├── pipeline.rs         # 构建管道
│   └── outputs/            # 输出处理
│       ├── mod.rs
│       ├── ast.rs           # AST输出
│       ├── logs.rs          # 日志输出
│       └── audio/
│           ├── mod.rs
│           ├── builder.rs   # 音频构建器
│           ├── writer.rs    # 音频写入
│           ├── helpers.rs
│           └── test_*.rs
├── live/                   # 实时播放
│   ├── mod.rs
│   ├── play/
│   │   └── mod.rs
│   └── reload/
│       └── mod.rs
└── watch/                  # 文件监听
    ├── mod.rs
    ├── file/
    │   └── mod.rs
    ├── graph/
    │   └── mod.rs
    └── triggers/
        └── mod.rs
```

#### 构建管道

**BuildRequest** - 构建请求配置

```rust
pub struct BuildRequest {
    pub entry_path: PathBuf,           // 入口文件路径
    pub output_root: PathBuf,          // 输出根目录
    pub audio_formats: Vec<AudioFormat>, // 音频格式
    pub bit_depth: AudioBitDepth,      // 位深度
    pub channels: AudioChannels,       // 声道数
    pub resample_quality: ResampleQuality, // 重采样质量
    pub sample_rate: u32,              // 采样率
    pub bpm: f32,                      // 节拍
}
```

**BuildArtifacts** - 构建结果

```rust
pub struct BuildArtifacts {
    pub primary_format: AudioFormat,
    pub exported_formats: Vec<(AudioFormat, PathBuf)>,
    pub bit_depth: AudioBitDepth,
    pub channels: AudioChannels,
    pub sample_rate: u32,
    pub module_name: String,
    pub statements: Vec<Statement>,
    pub ast_path: PathBuf,
    pub primary_audio_path: PathBuf,
    pub rms: f32,
    pub audio_render_time: Duration,
    pub audio_length: Duration,
    pub total_duration: Duration,
}
```

---

### Platform（平台模块）

**路径**: `src/rust/platform/`

平台模块提供配置、日志、存储等平台相关功能。

```
platform/
├── mod.rs
├── config/         # 配置管理
├── log/            # 日志系统
├── settings/       # 设置管理
├── storage/        # 存储系统
└── utils/          # 平台工具
```

---

### Tools（工具模块）

**路径**: `src/rust/tools/`

CLI 工具模块实现命令行界面。

```
tools/
├── mod.rs
├── cli/                    # CLI实现
│   ├── mod.rs              # CLI入口
│   ├── commands/           # 命令定义
│   │   ├── mod.rs
│   │   ├── play.rs         # 播放命令
│   │   ├── build.rs         # 构建命令
│   │   ├── check.rs         # 检查命令
│   │   ├── init.rs          # 初始化命令
│   │   ├── addon/           # 插件命令
│   │   │   ├── mod.rs
│   │   │   ├── install.rs
│   │   │   ├── remove.rs
│   │   │   ├── list.rs
│   │   │   ├── update.rs
│   │   │   ├── discover.rs
│   │   │   ├── metadata.rs
│   │   │   ├── core_mod.rs
│   │   │   └── utils.rs
│   │   ├── devices.rs       # MIDI设备
│   │   └── auth.rs          # 认证
│   ├── config/             # CLI配置
│   │   ├── mod.rs
│   │   ├── path.rs
│   │   ├── sso.rs
│   │   ├── telemetry.rs
│   │   ├── urls.rs
│   │   └── user.rs
│   ├── state/              # CLI状态
│   └── io/                 # IO操作
├── logger/                 # 日志工具
│   ├── mod.rs
│   ├── format/
│   ├── layers/
│   ├── sinks/
│   ├── rule_checker.rs
│   └── structured_error.rs
└── scripts/                # 脚本工具
```

#### CLI 命令

```rust
pub enum Commands {
    Play(PlayCommand),       // 播放
    Init(InitCommand),      // 初始化
    Build(BuildCommand),    // 构建
    Check(CheckCommand),    // 检查
    Addon(AddonCommand),    // 插件管理
    Login { token: Option<String> },  // 登录
    Logout,                 // 登出
    Me,                     // 用户信息
    Telemetry { action },   // 遥测设置
    Devices { action },     // MIDI设备
}
```

---

### Shared（共享模块）

**路径**: `src/rust/shared/`

共享工具和通用模块。

```
shared/
├── mod.rs
├── debugger/      # 调试工具
│   ├── mod.rs
│   └── test_*.rs
└── store/         # 全局存储
    ├── mod.rs
    └── test_*.rs
```

---

### Web（WASM模块）

**路径**: `src/rust/web/`

WASM 绑定用于浏览器和 Node.js 环境。

```
web/
├── mod.rs
├── api/           # WASM API
│   ├── mod.rs
│   ├── banks.rs
│   ├── export.rs
│   ├── midi.rs
│   ├── parse.rs
│   ├── playback.rs
│   ├── render.rs
│   └── errors.rs
└── registry/      # WASM注册表
    ├── mod.rs
    ├── banks.rs
    ├── debug.rs
    ├── hotreload.rs
    ├── playhead.rs
    └── samples.rs
```

#### WASM API

| 函数名 | 说明 |
|--------|------|
| `render_audio()` | 渲染音频到浏览器 |
| `render_midi_array()` | 导出MIDI数组 |
| `debug_render()` | 调试渲染 |
| `parse()` | 解析Devalang代码 |

---

## 关键类和函数说明

### AudioInterpreter

**路径**: `src/rust/engine/audio/interpreter/driver/mod.rs`

负责执行 AST 语句并生成音频事件。

```rust
pub struct AudioInterpreter {
    // 内部状态
}
```

### FunctionRegistry

**路径**: `src/rust/engine/functions/mod.rs`

函数注册表，管理所有内置函数。

```rust
pub struct FunctionRegistry {
    functions: HashMap<String, Box<dyn FunctionExecutor>>,
}

impl FunctionRegistry {
    pub fn new() -> Self;           // 创建新注册表
    pub fn register(&mut self, executor: Box<dyn FunctionExecutor>); // 注册函数
    pub fn execute(&self, name: &str, context: &mut FunctionContext, args: &[Value]) -> Result<()>; // 执行函数
    pub fn has(&self, name: &str) -> bool; // 检查函数是否存在
}
```

### EffectRegistry

**路径**: `src/rust/engine/audio/effects/registry.rs`

效果器注册表。

```rust
pub struct EffectRegistry {
    effects: HashMap<String, Box<dyn EffectProcessor>>,
}
```

### EventRegistry

**路径**: `src/rust/engine/events/mod.rs`

事件注册表，管理事件处理器。

```rust
impl EventRegistry {
    pub fn new() -> Self;
    pub fn register_handler(&mut self, handler: EventHandler);
    pub fn emit(&mut self, event_name: String, data: HashMap<String, Value>, timestamp: f32);
    pub fn get_handlers(&self, event_name: &str) -> Vec<EventHandler>;
    pub fn get_handlers_matching(&self, pattern: &str) -> Vec<EventHandler>;
}
```

---

## 依赖关系

### 核心依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `thiserror` | 1.0 | 错误处理 |
| `anyhow` | 1.0 | 错误处理 |
| `regex` | 1.10 | 正则表达式 |
| `serde` | 1.0 | 序列化 |
| `async-trait` | 0.1 | 异步特性 |
| `once_cell` | 1.19 | 单例 |
| `rayon` | 1.10 | 并行计算 |

### CLI 专用依赖

| 依赖 | 用途 |
|------|------|
| `clap` | 命令行解析 |
| `crossterm` | 终端控制 |
| `tokio` | 异步运行时 |
| `notify` | 文件监听 |
| `hound` | WAV读写 |
| `midly` | MIDI读写 |
| `rodio` | 音频播放 |
| `mp3lame-encoder` | MP3编码 |

### WASM 专用依赖

| 依赖 | 用途 |
|------|------|
| `wasm-bindgen` | WASM绑定 |
| `js-sys` | JavaScript类型 |
| `web-sys` | Web API |

### 模块依赖图

```
lib.rs
├── engine
│   ├── audio
│   │   ├── generator (依赖 synth, lfo)
│   │   ├── effects (依赖 processors)
│   │   ├── interpreter
│   │   └── synth
│   ├── functions (依赖 audio)
│   ├── events
│   └── plugin
├── language
│   ├── syntax
│   │   ├── lexer
│   │   ├── parser
│   │   └── ast
│   └── preprocessor
├── shared
├── services (依赖 engine, language)
├── platform
└── tools (依赖 services, engine)
```

---

## 项目运行方式

### 环境要求

- **Rust**: 1.70.0+
- **Node.js**: 18.0.0+
- **Cargo**: 最新版

### 构建项目

```bash
# 克隆项目
git clone https://github.com/devaloop-labs/devalang.git
cd devalang

# 安装依赖
npm install

# 构建Rust库
cargo build --lib

# 构建CLI
cargo build --features cli --release

# 构建WASM (Web)
npm run rust:wasm:web

# 构建WASM (Node.js)
npm run rust:wasm:node

# 构建TypeScript
npm run ts:build

# 完整构建
npm run build:release
```

### 运行测试

```bash
# Rust测试
cargo test --features cli

# TypeScript类型检查
npm run ts:build
```

### 使用CLI

```bash
# 初始化项目
devalang init my-project
cd my-project

# 检查语法
devalang check --entry index.deva

# 构建音频
devalang build --path index.deva --formats wav mid

# 实时播放
devalang play --live --input index.deva

# 播放一次
devalang play --input index.deva

# 插件管理
devalang addon list
devalang addon install devaloop.808
```

### 配置文件

创建 `devalang.json` 配置项目设置：

```json
{
  "project": {
    "name": "My Project"
  },
  "paths": {
    "entry": "index.deva",
    "output": "output"
  },
  "audio": {
    "format": ["wav", "mid"],
    "bit_depth": 16,
    "channels": 2,
    "sample_rate": 44100,
    "bpm": 120
  },
  "live": {
    "crossfade_ms": 50
  }
}
```

---

## 示例脚本说明

### 基本结构

```deva
# 1. 导入和加载
import { myTempo } from "./variables.deva"
load "./samples/kick.wav" as kick

# 2. 全局设置
bpm 120
bank devaloop.808 as drums

# 3. 定义
const mySynth = synth saw

# 4. 模式
pattern kickPattern with drums.kick = "x--- x--- x--- x---"

# 5. 组
group myMelody:
  mySynth -> note(C5) -> duration(1/4)

# 6. 执行
layer kickPattern
sequence myMelody
```

### 详细示例

参见 `examples/scripts/` 目录下的示例文件：

| 文件 | 说明 |
|------|------|
| `synth.deva` | 合成器使用 |
| `effect.deva` | 效果器链 |
| `pattern.deva` | 节奏模式 |
| `variable.deva` | 变量定义 |
| `loop.deva` | 循环控制 |
| `condition.deva` | 条件语句 |
| `function.deva` | 函数定义 |
| `trigger.deva` | 触发器 |
| `automation.deva` | 自动化 |
| `event.deva` | 事件系统 |

---

## 附录

### 文件命名规范

- **Rust 模块**: `mod.rs` 或 `模块名.rs`
- **测试文件**: `test_*.rs`
- **示例代码**: `*.deva`
- **配置文件**: `devalang.json`

### 特性标志

| 标志 | 说明 |
|------|------|
| `default` | 默认启用，包含CLI |
| `cli` | CLI功能 |
| `wasm` | WASM编译 |
| `plugin` | 插件开发 |

### 代码规范

- 使用 `rustfmt` 格式化代码
- 遵循 Rust 所有权规则
- 使用 `anyhow` 进行错误处理
- 公开接口使用文档注释
