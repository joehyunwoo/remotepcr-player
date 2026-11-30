# remotePCR Player (moonlight-qt 포크)

## 목적
원격 PC 대여 서비스 remotePCR의 손님용 클라이언트. [moonlight-qt](https://github.com/moonlight-stream/moonlight-qt)를 포크해 이름·기본 동작만 손님 환경에 맞춘다.

## 포크에는 사업 로직을 넣지 않는다
요금, 결제, 세션 관리, 사업자 정보 등 사업 로직은 이 저장소에 넣지 않는다. 이 포크는 스트리밍 클라이언트 변경만 담고, 사업 로직은 remotePCR 본 저장소에서 다룬다. 포크 diff를 작게 유지해야 upstream 반영이 쉽다.

## 브랜치 규칙
- `upstream`: moonlight-qt 태그 그대로(현재 `v6.2.0`). 우리 변경을 넣지 않는다.
- `main`: `upstream` 위에 우리 변경을 쌓는 브랜치. 릴리스는 여기서 만든다.

## 원래 프로젝트 새 버전 반영 순서
1. `git remote add upstream-src https://github.com/moonlight-stream/moonlight-qt.git` (최초 1회) 후 `git fetch upstream-src --tags`
2. `upstream` 브랜치를 새 태그로 옮긴다: `git checkout upstream && git reset --hard vX.Y.Z && git submodule update --init --recursive && git push -f origin upstream`
3. `main`의 작은 관심사별 커밋을 새 태그 위로 리베이스한다: `git checkout main && git rebase upstream` (충돌은 우리 변경 쪽을 기준으로 정리, 푸시는 `--force-with-lease`)
4. 수동 실행(`workflow_dispatch`)으로 CI 빌드를 확인하고, 설치·실행을 손으로 점검한다.
5. 통과하면 새 릴리스 태그를 건다.

`upstream` 브랜치에는 upstream의 워크플로(`on: push`)가 그대로 들어 있다. `upstream`을 푸시해도 돌지 않게 이 저장소 Actions에서는 해당 워크플로를 등록·실행하지 않는다. 푸시 뒤 Actions 탭에 upstream 워크플로가 보이면 `gh workflow disable <이름>`으로 끈다.

## 버전 규칙
- 태그: `v<upstream 버전>-rpcr.<N>` (예: `v6.2.0-rpcr.1`). upstream 버전이 같으면 N만 올린다.
- 릴리스 파일: `remotePCR-Player-<태그에서 v를 뺀 값>-x64.zip`과 `.sha256`. zip 루트에 `remotepcr-version.txt`가 들어간다.
- 수동 실행 빌드의 버전은 `0.0.0-dev.<실행 번호>`이며 산출물(artifact)로만 남는다.
- 휴대용 모드(`portable.dat`)는 넣지 않는다. 설정을 설치 폴더에 쓰는데 Program Files는 손님 권한으로 쓸 수 없기 때문이다.

## 이름·아이콘·설정 위치 (rpcr)

- 실행 파일 `remotePCR-Player.exe`, 표시 이름 「remotePCR Player」.
- 설정은 `HKCU\Software\remotePCR\Player`, 로그는 `%TEMP%\remotePCR-Player-<unix초>.log`. 손님 PC의 Moonlight 설정(`HKCU\Software\Moonlight Game Streaming Project`)은 건드리지 않는다.
- 아이콘(`app/moonlight.ico`)은 임시 "R" 모노그램이다. remotePCR 로고가 정해지면 교체한다.
- 스트림 창 아이콘도 Windows에서는 exe 아이콘(`IDI_ICON1`)을 쓴다(`app/streaming/session.cpp`).

## 스트림 창과 마우스 (rpcr)

- 설정이 없으면 창 모드(`WM_WINDOWED`)와 원격 데스크톱 마우스(`absoluteMouseMode = true`)가 기본이다. 실행기는 `--display-mode windowed --absolute-mouse`를 넘기며, CLI 옵션이 설정보다 우선한다(upstream 동작).
- 창 모드 스트림 창은 항상 최대화 상태로 열린다. 제목 표시줄의 최소화·최대화·닫기를 그대로 쓴다.
- 기본(원격 데스크톱 마우스)에서는 마우스가 창 밖으로 자유롭게 나간다.
- 게임 모드: 제목 표시줄 오른쪽 클릭(또는 창 아이콘 클릭, Alt+Space)으로 여는 시스템 메뉴의 체크 항목 「게임 모드(마우스 가두기)」. 켜면 마우스를 창 안에 가둔다(상대 마우스, FPS용). 기존 단축키 Ctrl+Alt+Shift+M과 같은 전환이며 체크 표시는 현재 모드를 따른다.
  - 메뉴 선택은 창 프로시저(subclass)에서 SDL 사용자 이벤트만 넣고, 실제 전환은 단축키와 같은 SDL 이벤트 루프(main 스레드)에서 한다.
- 게임 모드에서 빠져나오기: 다른 창으로 가면(Alt+Tab, Windows 키) 가두기가 풀리고 모드는 게임 모드 그대로다. 스트림 화면을 다시 클릭하면 다시 갇힌다. 이 동작은 upstream(`SdlInputHandler::notifyFocusLost`, 창 모드 + 상대 마우스일 때)에 이미 있어 바꾸지 않았다. 전체 화면에서는 upstream이 풀지 않는다.
- 창 없는 `pair --pin`은 90초 안에 끝나지 않으면 "Pairing timed out"을 남기고 로그를 비운 뒤 그 자리에서 프로세스를 코드 1로 끝낸다(`std::_Exit`). 페어링 작업이 시간 제한 없는 요청에 걸려 있을 수 있어 일반 종료 경로(스레드 풀 대기, ComputerManager 삭제)를 타지 않는다. 시간 초과된 pair는 아무 상태(인증서·호스트 정보)도 저장하지 않는다.

## 우리 커밋 목록 (upstream v6.2.0 대비)

- `ci: remotePCR Windows 릴리스 워크플로 추가, upstream 워크플로 제거`: 태그 `v*-rpcr.*` 푸시로 Windows x64 zip을 빌드하고 릴리스를 만든다.
- `rpcr: 이름·아이콘·설정 위치`: 실행 파일·표시 이름 변경, 설정을 `HKCU\Software\remotePCR\Player`로 분리, 임시 아이콘.
- `rpcr: 표시 이름은 QGuiApplication 생성 뒤에 설정`: 표시 이름 설정 시점 수정.
- `rpcr: MSI 소스 경로의 exe 이름 오타 수정`: WiX 경로의 exe 이름 정정.
- `rpcr: 명령 허용 목록`: 실행기에서 쓰는 CLI 명령만 허용한다.
- `rpcr: PIN 창 제거`: 페어링 PIN 창 대신 CLI로 PIN을 받는다.
- `rpcr: 연결 중 창`: 연결 중 안내 창.
- `rpcr: 바깥 연결 끔`: 업데이트 확인·Discord 등 바깥 연결 제거.
- `rpcr: 최대화 창·자유 마우스 기본`: 창 모드 최대화, 원격 데스크톱 마우스 기본.
- `rpcr: 게임 모드 메뉴`: 시스템 메뉴의 게임 모드(마우스 가두기) 전환.
- `rpcr: 스트림 창 아이콘`: 스트림 창에 exe 아이콘 사용.
- `rpcr: 창 없는 pair 시간 제한`, `rpcr: pair 시간 초과 시 즉시 종료`: pair가 90초 안에 안 끝나면 정리하고 종료.
- `docs: 스트림 창·게임 모드 동작 정리`: 위 동작 문서화.
- `ci: 빌드 잡은 읽기 권한만, 릴리스 잡만 쓰기 권한(태그 전용), 릴리스 액션 SHA 고정`: 워크플로 최소 권한.
- `ci: .sha256 파일을 LF 줄바꿈으로 기록`: `<소문자 해시>  <zip 이름>` 형식, LF.
- `rpcr: upstream MSI/번들 빌드 생략(Moonlight 설정 삭제 방지)`: upstream MSI 제거 동작이 Moonlight 설정을 지우고 번들이 Moonlight.exe를 실행하므로 zip만 배포한다. `wix/` 소스는 upstream 리베이스 편의를 위해 남긴다.
- `rpcr: mDNS 기본 끔 (실행기가 주소를 직접 넘김)`: `enableMdns` 기본값 false. pair·스트림 중 UDP 5353을 열지 않는다.
- `rpcr: 손님에게 보이는 Moonlight 문구·F1 도움말 제거`: 미페어 안내·게임패드 경고 문구 정리, F1 도움말 단축키 비활성.
- `ci: 모든 액션 SHA 고정`: checkout·install-qt-action·upload/download-artifact도 커밋 SHA로 고정(버전은 주석).
- `rpcr: build-arch 주석 정리 (WiX harvesting 없음)`, `docs: upstream 반영은 리베이스`.
