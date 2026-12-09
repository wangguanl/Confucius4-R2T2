# Confucius4-R2T2 · 本机运行说明（RUN.md）

> 本文件属 **local-custom 分支的本机制品**，不推回官方默认分支。
> 引擎仓：`E:\AI\local-voice\Confucius4-R2T2` · fork：`wangguanl/Confucius4-R2T2` · upstream：`netease-youdao/Confucius4-R2T2`
> Studio 接入档案：`E:\Pro\voice-studio\docs\engines\confucius4-r2t2.md`
> 接入清单：`E:\Pro\voice-studio\docs\任务清单-2026-10-17-有道Confucius4-R2T2接入.md`

## 0. 先认清平台约束（决定了本仓能跑什么）

| 路径 | 需要什么 | 本机（Windows 原生）可行？ |
|---|---|---|
| **离线整段转写**（Studio Phase 1 用这条） | `transformers` 后端（HF） | ✅ **可行** |
| 流式（Python / WS 服务） | **vLLM**（`r2t2_asr.py` 里各处硬校验 `backend == "vllm"`） | ❌ vLLM 无 Windows 原生支持 |
| llama.cpp 路线（`r2t2_llama`） | 仓内制品是 Linux ELF（`bin/*.so`、`native/*-linux-gnu.so`） | ❌ 不可用 |

→ **Studio Phase 1（离线）走原生 venv；Phase 2（实时）只能在 WSL2 或 Docker（官方镜像 `qwenllm/qwen3-asr`）里跑。**

## 1. Studio 接入点（Phase 1）

- worker：`E:\Pro\voice-studio\backend\scripts\sidecars\r2t2_worker.py`
- adapter：`E:\Pro\voice-studio\backend\src\studio\adapters\asr\r2t2.py`
- 配置：`E:\Pro\voice-studio\backend\configs\{engines,catalog}.yaml` 的 `r2t2`

## 2. 环境（一次性，需自建）

```powershell
& "E:\Pro\blog\docs\AI\skills\script\merge-global-path.ps1"   # 本机 TRAE 终端 PATH 被精简，先合并

cd E:\AI\local-voice\Confucius4-R2T2
uv venv --python 3.12 .venv
.\.venv\Scripts\Activate.ps1

# 1) torch（按本机 CUDA 选轮子；16GB 显存按 fp16 足够）
pip install torch --index-url https://download.pytorch.org/whl/cu126

# 2) 引擎运行时依赖（**故意不带 [vllm] extra** —— 否则会装 vLLM，Windows 上必失败）
pip install qwen-asr librosa soundfile sox transformers

# 3) 只装 r2t2 包本身，跳过它 pyproject 里钉的 qwen-asr[vllm]
pip install -e . --no-deps
```

> `pyproject.toml` 的 `dependencies` 里写着 `qwen-asr[vllm]`，所以**不能**直接 `pip install -e .`
> —— 那一步会把 vLLM 拉下来并失败。用上面 `--no-deps` 的装法。
> `fireredvad` / `sanic` 只有 Phase 2 的 WS 服务用得到，Phase 1 不需要。

**权重**：`netease-youdao/Confucius4-R2T2`（Studio 的 `engines.yaml` 里 `model:` 就是它）。
worker 会**离线优先**解析 HF 快照（`HF_HOME\hub`，本机 `E:\huggingface_cache`），解析不到才交回 hub id 在线拉。

```powershell
$env:HF_ENDPOINT = "https://hf-mirror.com"   # 首次下载走镜像
hf download netease-youdao/Confucius4-R2T2
```

## 3. 手动冒烟（不经 Studio，用于 Step 0′ 实测）

```powershell
cd E:\AI\local-voice\Confucius4-R2T2
.\.venv\Scripts\Activate.ps1
python -c "import r2t2; print(r2t2.R2T2ASRModel)"      # 深探针：近似 Studio is_available()
python example.py --audio resources/test.wav --model_path netease-youdao/Confucius4-R2T2 \
       --infer_mode onetime_vllm --language Chinese
```

> 注意：上游 `run_example.sh` 的 `onetime_vllm` **名带 vllm 但走的是 `R2T2ASRModel.LLM`**
> ——原生环境请改用 Python API，或直接跑 Studio 侧 worker。Studio 的 worker 用的是
> 等价且不需要 vLLM 的 `R2T2ASRModel.from_pretrained(...)`（transformers 后端）。

**要记录的实测值**：单条音频耗时、显存峰值、离线精度（与 faster-whisper / Qwen3-ASR 对同一段音频的差异）。

## 4. Phase 2（实时）——宿主与启动

上游提供了 WS 服务（`ws_server.py` + `run_start_server.sh`），但启动脚本是 **bash**，
且依赖 vLLM + `sanic` + FireRedVAD。本机做法（按既有先例择一）：

- **WSL2**：参考 `E:\Pro\voice-studio\docs\方案-FunASR实时服务WSL-vLLM部署.md` 的同款流程；
- **Docker**：官方镜像 `qwenllm/qwen3-asr:latest`（需 NVIDIA Container Toolkit），把仓与权重挂进容器。

| 项 | 值 |
|---|---|
| 端口 | **8272**（与本机现有服务均不冲突：8000 funasr / 6006 sherpa / 10095 funasr 实时 / 47833·47834·47840 Studio 听写网关 / 9880 gpt_sovits / 7860 breeze） |
| 端点 | `/asr_stream_api_v1` |
| 入站 | raw **int16 PCM** 二进制帧（参考客户端 ≈160ms/帧，即 2560 样本 × 2 字节） |
| 收尾 | 发送字符串 `YOUDAO_ONETIME_ASR_STREAM_EOS` |
| 出站 | JSON：`{"status":"success","msg":{"text":"…","reset":false,"asr_cost_ms":…}}`，`text` 是**增量**（客户端自行拼接） |
| VAD 模型 | FireRedVAD `Stream-VAD`，落 `checkpoints/vad/Stream-VAD`（`FireRedTeam/FireRedVAD`，`--include "Stream-VAD/*"`） |
| 联调工具 | 仓内 `ws_client.py` |

## 5. 关键事实（排障用）

- 模型基于 Qwen3-ASR 架构；**中英为优化目标**，其余语种（法德意日韩葡俄西阿…）为「可用但非最强」。
- 离线 `transcribe()` **不校验后端**；只有流式校验（这便是 Phase 1 能在 Windows 原生跑的原因）。
- 引擎仓**零写入**：venv、权重、VAD 都放仓外或缓存；`checkpoints/` 仅放 VAD（Phase 2）。
- 生成长度：Studio 侧通过 `engines.yaml` 的 `env_R2T2_MAX_NEW_TOKENS=4096` 调大（引擎默认 512 会截断长音频）。
