# 🎮 보카랜드 (VocaLand)

> 게임처럼 즐기며 반복하는 영어 단어 학습 & 퀴즈 프로그램  
> 객체지향프로그래밍 팀 프로젝트 · K조

영단어 학습의 핵심은 반복이지만, 단어장을 넘기는 방식은 쉽게 지루해집니다.  
보카랜드는 게임 요소와 즉각적인 보상을 활용해 학습 → 퀴즈 → 결과 확인 → 복습이 자연스럽게 이어지도록 만든 영어 단어 학습 프로그램입니다.

<br>

## 📌 주요 기능

| 화면 | 설명 |
|---|---|
| 메인화면 | 단어 학습, 게임, 스코어보드, 상점 등 주요 기능으로 이동 |
| 단어 학습 | 테마별 영어와 뜻을 확인하고, 뜻을 가리며 반복 암기 |
| 카드 짝 맞추기 | 카드를 뒤집어 단어와 뜻의 짝을 찾는 복습 게임 |
| 산성비 게임 | 떨어지는 단어의 뜻을 입력해 점수와 코인 획득 |
| 농구 게임 | 단어 뜻에 해당하는 골대로 공을 던져 점수와 코인 획득 |
| 상점 | 게임으로 모은 코인으로 캐릭터, 농구공, 배경 구매 |
| 스코어보드 | 같은 PC에 저장된 사용자별 최고 점수를 게임별로 비교 |

<br>

## 🛠 기술 스택

- **Language** : Java (JDK 17)
- **GUI** : Java Swing
- **Data** : 텍스트 파일 입출력 (`|` 구분자)
- **IDE** : Visual Studio Code
- **Collaboration** : Git, GitHub

<br>

## 📁 프로젝트 구조

```
vocaland/
├── data/                  # 텍스트 데이터 파일
├── docs/                  # 기능별 상세 문서 (BE_STUDY_README.md)
├── images/                # 캐릭터, 농구공, 배경, 로고 등 이미지
├── tests/vocaland/        # 자동 검증 테스트
└── src/vocaland/
    ├── Main.java          # 프로그램 시작점
    ├── model/             # 데이터 클래스 (Word, User, StudyRecord, WordCard)
    ├── repository/        # 파일 읽기 / 쓰기
    ├── service/           # 단어 출제, 점수·코인, 랭킹, 구매 로직
    └── ui/                # Swing 화면
        ├── MainFrame.java # 화면 전환
        ├── login/         # 프로필 입력·생성
        ├── lobby/         # 메인 화면
        ├── study/         # 단어 학습, 카드 짝 맞추기
        ├── rain/          # 산성비 게임
        ├── basketball/    # 농구 게임
        ├── store/         # 상점
        ├── scoreboard/    # 스코어보드
        ├── components/    # 공통 UI 컴포넌트
        ├── theme/         # 색상·폰트
        └── util/          # 이미지 로딩·크기 조절
```

<br>

## 🗂 데이터 구성

| 파일 | 내용 | 예시 |
|---|---|---|
| `words.txt` | 단어 ID, 영어, 뜻, 테마, 난이도 | `W001\|apple\|사과\|음식\|초급` |
| `records.txt` | 사용자 ID, 단어 ID, 정답 여부, 날짜 | `U001\|W001\|오답\|2026-11-01` |
| `users.txt` | 사용자 ID, 닉네임, 누적 경험치, 코인 | `U001\|조용현\|120\|350` |
| `scores.txt` | 사용자 ID, 게임(`RAIN`/`BASKETBALL`), 난이도, 점수, 플레이 일시 | `U001\|RAIN\|NORMAL\|300\|2026-11-22T23:54:13` |
| `items.txt` | 아이템 ID, 이름, 종류(`CHARACTER`/`BALL`/`HOOP`/`BACKGROUND`), 가격, 이미지 경로 | `C04\|산타 기룡이\|CHARACTER\|1200\|images/store/character/giryong_santa.png` |
| `inventory.txt` | 사용자 ID, 보유 아이템 ID, 장착 여부 | `U001\|B01\|true` |
| `review_words.txt` | 사용자가 ‘다시 볼 단어’로 표시한 목록 (사용자 ID, 단어 ID) | `U001\|W001` |
| `session.txt` | 현재 로그인한 사용자 ID (로그아웃 시 비움) | `U001` |

> 모든 파일은 **UTF-8** 인코딩, **상대경로(`data/...`)** 로 접근합니다.  
> `#`으로 시작하는 줄은 설명(주석)이라 읽을 때 건너뜁니다.  
> 단어는 총 600개이며 `초급`·`중급`·`고급` 난이도별로 200개씩 들어 있습니다.  
> 파일 읽기/쓰기는 `repository/TextFileStore`를 사용해 형식을 통일합니다. 사용 예시는 `UserRepository`를 참고하세요.

<br>

## ▶ 실행 방법

1. 레포지토리 클론
   ```bash
   git clone https://github.com/gksqkf0824-commits/vocaland.git
   ```
2. VS Code에서 `vocaland` 폴더 열기  
   (확장 프로그램 **Extension Pack for Java** 설치 필요)
3. `src/vocaland/Main.java` 열고 `Run` 클릭

> 인코딩, 소스 경로 등 공통 설정은 `.vscode/settings.json`에 포함되어 있어 별도 설정이 필요 없습니다.

<br>

## 👥 팀원 및 역할

| 이름 | 역할 |
|---|---|
| 권소윤 | 팀장, 백엔드 |
| 고희건 | 백엔드 |
| 백재현 | 백엔드 |
| 양준혁 | 프론트엔드, 발표 |
| 이의준 | 프론트엔드 |
| 조용현 | 제안서 작성, 프론트엔드, PPT 제작 |
| 박지환 | 프론트엔드, 발표 |

<br>

## 🤝 협업 규칙

### 브랜치
- `main` : 최종 제출용, 항상 실행 가능한 상태 유지, **직접 push 금지**
- `develop` : 기능 브랜치를 모아 통합·테스트하는 브랜치
- `feature/기능명` : 기능별 작업 브랜치  
  예) `feature/be-core`, `feature/be-study`, `feature/basketball`

### 프론트엔드 브랜치별 작업 범위

| 브랜치 | 작업 범위 |
|---|---|
| `feature/main_ui` | 메인 화면, 화면 전환 |
| `feature/study` | 단어 학습 및 카드 짝 맞추기 복습 |
| `feature/game` | 산성비 게임 |
| `feature/basketball` | 농구 게임 |
| `feature/store` | 상점 및 스킨 선택·적용 |
| `feature/scoreboard` | 게임별 최고 점수 및 사용자 순위 표시 |

### 작업 흐름
1. 작업 전 `git pull origin develop` 으로 최신화
2. `git checkout -b feature/기능명` 으로 브랜치 생성
3. 작업 후 커밋 → `git push origin feature/기능명`
4. GitHub에서 `develop`으로 Pull Request 생성 → 리뷰 후 merge
5. 통합 테스트가 끝나면 `develop` → `main`으로 Pull Request 후 merge

### 커밋 메시지
| 태그 | 의미 |
|---|---|
| `feat` | 새 기능 추가 |
| `fix` | 버그 수정 |
| `refactor` | 코드 구조 개선 |
| `design` | UI 수정 |
| `docs` | 문서 수정 |
| `chore` | 설정, 기타 |

예) `feat: 농구 게임 골대 판정 구현`

<br>

## 💾 로컬 프로필과 저장 데이터

프로젝트 루트에서 `src/vocaland/Main.java`를 실행하면 이름 입력 화면이 열립니다.
기존 이름은 해당 프로필을 불러오고, 새 이름은 프로필을 만듭니다. 로그인 상태는
`data/session.txt`에 저장되므로 앱을 종료했다 켜도 유지됩니다. 메인의 로그아웃 버튼은
로그인 상태만 해제하며 기록은 삭제하지 않습니다. 비밀번호가 없는 로컬 프로필 방식입니다.

- 학습·짝 맞추기·산성비·농구는 `data/words.txt`의 단어를 사용합니다.
- 게임 오버 시 게임 점수를 저장하고 점수만큼 경험치, 점수 10점당 코인 1개를 지급합니다.
  중도 이탈한 판은 점수와 보상을 저장하지 않습니다.
- 랭킹은 게임별 사용자 최고 점수로 계산합니다. 현재는 난이도를 합쳐 비교합니다.
- 새 프로필은 코인 0개와 기본 캐릭터·농구공·배경으로 시작합니다.
- 구매와 장착 상태, 사용자별 복습 목록은 재실행 후에도 유지됩니다.
- 파일별 형식은 위의 [데이터 구성](#-데이터-구성) 표를 참고하세요.

<br>

## ✅ 자동 검증

`tests/vocaland/`의 테스트는 실제 사용자 파일을 수정하지 않고 임시 디렉터리에서 실행합니다.

| 테스트 | 검증 내용 |
|---|---|
| `LocalDataIntegrationTest` | 로그인·세션, 사용자별 데이터 분리, 보상, 랭킹, 인벤토리, 저장 유지 |
| `LearningFlowTest` | 복습 목록 저장, 20단어 학습, 6쌍 짝 맞추기 |
| `SharedAssetsTest` | 단어 파일 읽기, 난이도별 단어 수, 이미지 크기 조절 |
| `StorePerformanceTest` | 상점 이미지 캐시, 탭 전환 속도, 미리보기 |

프로젝트 루트에서 실행합니다 (Git Bash 또는 macOS/Linux 터미널).

```bash
build_dir=$(mktemp -d)
javac -encoding UTF-8 --release 17 -d "$build_dir" $(find src tests -name '*.java')
for t in LocalDataIntegrationTest LearningFlowTest SharedAssetsTest StorePerformanceTest; do
  java -Djava.awt.headless=true -cp "$build_dir" vocaland.$t
done
```

모든 테스트가 통과하면 각각 `PASS: ...`가 출력됩니다.
