# MED — Music Encoding Data

MED는 Rust 기반의 이벤트 음악 파일 형식, 코덱, 절차적 합성기 및 CLI입니다. `.med` 파일에는 PCM 녹음 대신 노트 이벤트, 악기 설정, 자동화 및 합성 그래프가 저장됩니다. 외부 사운드폰트나 음원 파일 없이 재생·렌더할 수 있습니다.

## 빠른 시작

```sh
med --version
med --help
med create song.med
med info song.med
med validate song.med
```

`create`는 기본 템포 120 BPM, PPQ 480, 4/4 박자와 빈 트랙 하나가 있는 새 MED 파일을 만듭니다. CLI에는 노트를 직접 입력하거나 악기를 편집하는 명령은 없습니다. MIDI 파일을 가져오려면 `encode`를 사용하고, 직접 데이터를 만들려면 Rust API를 사용합니다.

## 설치 및 실행

배포된 실행 파일을 사용하거나 Cargo로 빌드합니다.

```sh
cargo build --release
```

Linux에서는 바이너리를 `med`라는 이름으로 실행 경로에 두거나, 현재 디렉터리의 파일이면 다음처럼 실행합니다.

```sh
./med-linux-x86_64 --help
```

Windows PowerShell에서는 다음처럼 실행합니다.

```powershell
.\med.exe --help
```

경로에 공백이 있으면 따옴표로 감쌉니다. 잘못된 옵션, 파일 또는 인수는 오류 메시지를 출력하고 종료 코드 2를 반환합니다.

## 명령어

### 도움말과 버전

```sh
med --help
med --version
```

`--version`은 CLI 버전과 읽기·쓰기 MED 포맷 버전을 표시합니다. 도움말은 모든 명령의 인수 형식을 보여줍니다.

### 새 프로젝트 만들기

```sh
med create <출력.med>
med create song.med
```

기본 설정의 빈 프로젝트를 생성합니다. 기존 파일을 덮어쓸 수 있으니 출력 경로를 확인하세요.

### 파일 정보 보기

```sh
med info <파일.med>
med info song.med
```

제목, 포맷, 템포, PPQ, 트랙 수, 각 트랙의 이벤트 수와 오실레이터 수, 템포 변경·박자표·자동화·그래프 수를 표시합니다.

### 파일 검사

```sh
med validate <파일.med>
med validate song.med
```

MED 컨테이너 구조, 섹션 체크섬, 이벤트 및 파라미터 유효성을 확인합니다. 문제가 없으면 트랙 수와 전체 이벤트 수를 출력합니다.

### WAV 렌더링

```sh
med render <입력.med> <출력.wav> [옵션]
med render song.med song.wav
med render song.med mix-48k.wav --rate 48000 --format 24
med render song.med mono-float.wav --rate 44100 --mono --format float
```

옵션은 다음과 같습니다.

| 옵션 | 설명 |
|---|---|
| `--rate HZ` | 샘플레이트. 8,000–192,000 Hz. 기본값은 44,100 Hz입니다. |
| `--mono` | 모노 출력. 기본 출력은 스테레오입니다. |
| `--format 16` | PCM 16-bit WAV. 기본값입니다. |
| `--format 24` | PCM 24-bit WAV. |
| `--format float` | IEEE float 32-bit WAV. |

### MIDI 가져오기

```sh
med encode <입력.mid> <출력.med>
med encode song.mid song.med
```

MIDI SMF format 0/1 파일을 읽어 MED로 변환합니다. Note On/Off, 채널, velocity, program change, pitch bend, 컨트롤러, tempo 및 time signature 이벤트를 가져옵니다. 같은 MIDI 채널의 상태는 트랙을 넘어 공유됩니다. program change는 대응하는 절차적 GM 음색을 선택하지만, 실제 GM 사운드폰트 샘플과 동일한 음색을 뜻하지는 않습니다.

### MIDI 내보내기

```sh
med decode <입력.med> <출력.mid>
med decode song.med exported.mid
```

MIDI가 표현할 수 있는 이벤트를 내보냅니다. MED 전용 악기 설정, 합성 그래프, 효과 및 일부 자동화는 MIDI에 담기지 않으며, CLI가 손실 가능성을 알립니다.

### 실시간 재생

```sh
med play <파일.med>
med play song.med
```

재생은 44,100 Hz 스테레오로 고정 크기 블록을 스트리밍합니다. 전체 곡의 PCM을 메모리에 먼저 저장하지 않습니다. Linux에서는 `aplay`를 우선 사용하고, 실행할 수 없으면 `ffplay`를 시도합니다. 둘 중 하나가 설치되어 있어야 합니다. Windows에서는 WinMM `waveOut`을 사용합니다.

재생 중 터미널 표준입력에 트랙별 실시간 제어 명령을 입력할 수 있습니다. 트랙 번호는 1부터 시작합니다.

```text
gain TRACK VALUE       # 트랙 게인: 0..4
pan TRACK VALUE        # 좌우 위치: -1..1
fm TRACK VALUE         # FM 인덱스: 0..100
am TRACK VALUE         # AM 깊이: 0..1
distortion TRACK VALUE # 디스토션: 0..1
cutoff TRACK VALUE     # 필터 컷오프: 20..192000 Hz
clear TARGET TRACK     # 해당 실시간 override 해제
help                   # 재생 제어 도움말
```

예를 들어 첫 번째 트랙의 음량을 낮추고 중앙에서 오른쪽으로 이동하려면 다음을 입력합니다.

```text
gain 1 0.5
pan 1 0.4
clear pan 1
```

`clear`의 대상 이름은 `gain`, `pan`, `fm`, `am`, `distortion`, `cutoff`입니다. 값이 범위를 벗어나거나 트랙 번호가 없으면 명령을 거부하고 재생은 계속합니다.

## 포맷 및 기능 요약

현재 CLI는 MED v6를 쓰고 MED v1–v6를 읽습니다. 파일 시그니처는 `MEDF`입니다. v6에는 악기 정의 공유, 반복 이벤트 back-reference 압축, ULEB128 tick delta, 선택적 섹션 RLE 및 CRC-32 검사가 포함됩니다. 체크섬은 손상 검출용이며 암호학적 인증은 아닙니다.

악기는 복수 oscillator, ADSR, FM/AM, 필터, 스테레오 패닝, delay, reverb, chorus 및 distortion 파라미터를 가질 수 있습니다. 합성 그래프는 직렬·병렬 연결과 명시적 delay를 이용한 feedback을 지원합니다. delay 없는 순환 그래프는 허용하지 않습니다. 그래프는 단일 scalar 출력 모델이며, 명시적 포트 타입이나 다중 출력 포트는 정의되어 있지 않습니다.

파일 크기, 트랙·이벤트 수, 그래프 크기, 렌더 음성 수와 메모리 사용량에는 안전 한도가 있습니다. 한도를 넘는 입력은 오류 처리됩니다. Linux x64 및 Windows x64 빌드가 제공되며, Windows의 실제 오디오 장치 재생은 해당 PC에서 확인해야 합니다.
