# QA (자주 묻는 질문)

## flash-attn 설치 오류: `ModuleNotFoundError: No module named 'setuptools'`

### 문제 상황

```bash
uv pip install -U flash-attn --no-build-isolation
```

위 명령 실행 시 다음 오류 발생:

```
ModuleNotFoundError: No module named 'setuptools'
```

### 원인

`--no-build-isolation` 플래그를 사용하면 빌드 시 격리된 가상환경을 생성하지 않고 **현재 환경의 패키지를 직접 사용**합니다. `flash-attn`은 빌드에 `setuptools`가 필요하지만 이를 `build-system.requires`에 명시하지 않은 패키지이므로, 현재 환경에 `setuptools`가 없으면 빌드가 실패합니다.

### 해결책

**방법 1: 빌드 의존성 먼저 설치 (권장)**

```bash
# 1. setuptools 설치
uv pip install setuptools

# 2. PyTorch 설치 (CUDA 12.1 버전)
uv pip install --no-cache --index-url https://download.pytorch.org/whl/cu121 torch torchaudio

# 3. numpy 설치
uv pip install numpy

# 4. flash-attn 설치
uv pip install -U flash-attn --no-build-isolation

# 5. Hugging Face Hub 설치 (모델 다운로드용)
uv pip install -U huggingface_hub
```

**모델 다운로드 방법:**

최신 `huggingface_hub`에서는 `[cli]` extra가 필요 없고, 명령어가 `hf`로 변경되었습니다:

```bash
hf download Qwen/Qwen3-TTS-Tokenizer-12Hz --local-dir ./Qwen3-TTS-Tokenizer-12Hz
hf download Qwen/Qwen3-TTS-Tokenizer-12Hz --local-dir ./Qwen3-TTS-Tokenizer-12Hz
hf download Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice --local-dir ./Qwen3-TTS-12Hz-1.7B-CustomVoice
hf Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign --local-dir ./Qwen3-TTS-12Hz-1.7B-VoiceDesign
hf download Qwen/Qwen3-TTS-12Hz-1.7B-Base --local-dir ./Qwen3-TTS-12Hz-1.7B-Base
hf download Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice --local-dir ./Qwen3-TTS-12Hz-0.6B-CustomVoice
hf download Qwen/Qwen3-TTS-12Hz-0.6B-Base --local-dir ./Qwen3-TTS-12Hz-0.6B-Base
```

또는 Python 모듈로 실행:

```bash
python -m huggingface_hub download Qwen/Qwen3-TTS-Tokenizer-12Hz --local-dir ./Qwen3-TTS-Tokenizer-12Hz
```

**방법 2: pyproject.toml에 설정 추가**

프로젝트의 `pyproject.toml`에 다음을 추가:

```toml
[tool.uv.extra-build-dependencies]
flash-attn = ["setuptools"]
```

그 후 다시 설치 명령 실행.

### 참고

`--no-build-isolation`을 사용할 때는 빌드 의존성을 수동으로 설치해야 합니다.

---

## uv.lock 파일이 없는 프로젝트

### 문제 상황

이 프로젝트는 `uv.lock` 파일이 없어서 `uv sync`로 환경을 복제할 수 없습니다. 원저자가 의존성 관리를 제대로 하지 않아 git clone 후 누락된 패키지들이 있습니다.

### 문제점

1. 다른 시스템에서 동일한 환경 재현이 어려움
2. 버전 불일치 발생 가능
3. 사용자가 직접 누락된 패키지를 찾아 설치해야 함

### 해결책: 현재 환경 기반으로 lock 파일 생성

```bash
# 1. 현재 설치된 패키지 확인
uv pip freeze > requirements.txt

# 2. pyproject.toml에 의존성 추가 후 lock 파일 생성
uv lock
```

다른 시스템에서 환경 복제:

```bash
uv sync
```

### 참고

`uv.lock` 파일이 있으면 `uv sync` 명령어로 동일한 환경을 재현할 수 있습니다. 재현 가능한 개발환경을 위해 lock 파일을 생성해두는 것이 좋습니다.
