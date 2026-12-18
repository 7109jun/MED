MED — Music Encoding Data
MED는 Rust로 구현한 이벤트 기반 음악 컨테이너, 독립 코덱, 절차적 합성기 및 CLI입니다. `.med` 파일은 PCM 음원이 아니라 이벤트, 악기 파라미터와 신호 그래프를 보관하며 외부 사운드폰트나 음원 파일 없이 재생·렌더합니다.
빌드 및 검증
필요한 도구는 Rust stable/Cargo입니다.
```sh
cargo fmt --all -- --check
cargo test --all-targets
cargo clippy --all-targets -- -D warnings
cargo build --release
```
Linux x64와 Windows x64 GNU 대상은 Linux 호스트에서 교차 빌드할 수 있습니다.
```sh
rustup target add x86_64-unknown-linux-gnu x86_64-pc-windows-gnu
CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER=x86_64-linux-gnu-gcc \
  cargo build --release --target x86_64-unknown-linux-gnu
CARGO_TARGET_X86_64_PC_WINDOWS_GNU_LINKER=x86_64-w64-mingw32-gcc \
  cargo build --release --target x86_64-pc-windows-gnu
```
Windows 결과물은 PE x64 바이너리로 교차 빌드·검사합니다. 이 검증은 Windows 실기기/사운드 장치에서의 재생 시험과 동일하지 않습니다.
CLI
```text
med create <output.med>
med info <file.med>
med validate <file.med>
med render <input.med> <output.wav> [--rate HZ] [--mono] [--format 16|24|float]
med encode <input.mid> <output.med>
med decode <input.med> <output.mid>
med play <input.med>
```
`render`는 8,000–192,000 Hz, 모노/스테레오, PCM 16-bit·24-bit와 IEEE float 32-bit WAV를 지원합니다. `play`는 고정 크기 블록 스트리밍을 사용합니다. Linux에서는 `aplay` 또는 `ffplay`가 필요하고, Windows에서는 WinMM waveOut을 사용합니다. 재생 중 표준입력에서 다음 명령을 입력할 수 있습니다(트랙은 1부터 셉니다).
```text
gain TRACK VALUE       # 0..4
pan TRACK VALUE        # -1..1
fm TRACK VALUE         # 0..100
am TRACK VALUE         # 0..1
distortion TRACK VALUE # 0..1
cutoff TRACK VALUE     # 20..192000 Hz
clear TARGET TRACK
help
```
이 제어는 트랙별 원자적 override입니다. OS 실시간 우선순위나 hard real-time deadline, 특정 장치 지연시간을 보장하지 않습니다.
MED v6 파일 구조
시그니처는 `MEDF`입니다. 헤더는 버전(u16), 파일 플래그(u16), 섹션 수(u32)를 저장합니다. 각 섹션은 4-byte ID, 플래그(u32), 저장 payload 길이(u64), 저장 payload CRC-32(u32), payload로 구성됩니다. `END!` footer는 footer 앞까지의 CRC-32를 담습니다. 알 수 없는 선택 섹션은 건너뛰고 알 수 없는 필수 섹션은 거부합니다.
섹션은 `META`, `INST`, 반복되는 `TRAK`, `TMAP`, `TSIG`, `AUTO`, `GRPH`입니다. 악기 사전 `INST`는 바이너리 정의가 완전히 같은 악기를 한 번만 저장하고 `TRAK`에서 참조합니다. `TRAK`은 ULEB128 tick delta와 v6 이벤트 스트림을 사용합니다. 이벤트 스트림의 반복 구간은 최대 130바이트 back-reference token과 u16 거리로 압축되며, 압축 해제가 최대 크기·거리·누적 길이를 검증합니다. 섹션별 PackBits 계열 RLE도 저장 크기가 줄어드는 경우 적용됩니다. 구버전 v1–v5 컨테이너도 읽습니다. 체크섬은 손상 검출용이며 암호학적 인증이 아닙니다.
입력 안전 한도는 파일 256 MiB, 트랙 4,096개, 전체 이벤트 10,000,000개, 그래프 노드 4,096개, 렌더 voice 100,000개와 렌더 workspace 512 MiB입니다. 렌더 길이는 최대 3시간입니다.
이벤트, MIDI 및 합성
노트 on/off, velocity, 16개 채널, pitch bend, program change, CC, tempo map, time signature, automation, 트랙 및 악기 할당을 처리합니다. CC64 sustain, CC7 volume, CC10 pan, CC11 expression과 pitch bend는 렌더에 적용됩니다. MIDI program change는 GM 128개 번호에 대응하는 결정론적 절차 악기 설정을 선택하며, 이는 사운드폰트 샘플이나 실제 GM 악기 음색의 정확한 모사가 아니라 합성 파라미터 기반 근사입니다. 같은 MIDI 채널의 program change, sustain, controller 및 pitch bend 상태는 곡 전체 트랙에 공유됩니다. `decode`는 MED 전용 합성 설정·그래프·효과 및 MIDI 비표현 자동화가 손실됨을 알립니다.
악기는 복수 sine/square/saw/triangle/white-noise/pink-noise oscillator, detune, ADSR, FM/AM, pan, filter, delay, feedback reverb, chorus, distortion 설정을 담을 수 있습니다. Pink noise는 seed 기반 결정론 generator입니다. 합성 그래프는 oscillator, phase-mod oscillator, LFO, velocity, constant, add, multiply, gain, envelope, 1차 LP/HP/BP filter 및 delay 노드를 지원하고 직렬·병렬 결합이 가능합니다. 명시적 delay 없는 순환 그래프는 거부합니다. 그래프 계산 모델은 단일 샘플 출력이며 graph 포트별 타입·여러 출력 포트는 정의하지 않습니다. 악기 효과는 그래프 노드와 별개인 후단 처리입니다.
오프라인 renderer와 실시간 `RealtimeEngine`은 샘플 합성·믹싱 경로를 공유하며 블록 경계 결과, 결정론, MIDI 컨트롤러, 압축 왕복, 체크섬 및 잘못된 입력 제한 등을 테스트합니다. 오프라인 renderer는 결과 PCM을 메모리에 구성하며 안전 한도를 넘는 요청은 오류 처리합니다. 실시간 엔진은 재생 전에 voice/event 상태를 준비하고 렌더 블록에서 버퍼를 재사용합니다.
호환성 및 검증 범위
MIDI importer는 SMF format 0/1 및 PPQ 타이밍을 지원하며 MIDI가 표현하지 않는 사운드 디자인 데이터는 왕복 보존할 수 없습니다. Linux x64/Windows x64 교차 릴리스 빌드가 포함됩니다. Windows 실행 파일의 실기기/오디오 장치 검증은 별도입니다. 테스트 및 빌드 결과는 배포 패키지의 `BUILD-INFO.txt`에 기록합니다.
