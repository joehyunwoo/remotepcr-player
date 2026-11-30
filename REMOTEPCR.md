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
3. `main`에 합친다: `git checkout main && git merge upstream` (충돌은 우리 변경 쪽을 기준으로 정리)
4. 수동 실행(`workflow_dispatch`)으로 CI 빌드를 확인하고, 설치·실행을 손으로 점검한다.
5. 통과하면 새 릴리스 태그를 건다.

## 버전 규칙
- 태그: `v<upstream 버전>-rpcr.<N>` (예: `v6.2.0-rpcr.1`). upstream 버전이 같으면 N만 올린다.
- 릴리스 파일: `remotePCR-Player-<태그에서 v를 뺀 값>-x64.zip`과 `.sha256`. zip 루트에 `remotepcr-version.txt`가 들어간다.
- 수동 실행 빌드의 버전은 `0.0.0-dev.<실행 번호>`이며 산출물(artifact)로만 남는다.
- 휴대용 모드(`portable.dat`)는 넣지 않는다. 설정을 설치 폴더에 쓰는데 Program Files는 손님 권한으로 쓸 수 없기 때문이다.

## 이름·아이콘·설정 위치 (rpcr)

- 실행 파일 `remotePCR-Player.exe`, 표시 이름 「remotePCR Player」.
- 설정은 `HKCU\Software\remotePCR\Player`, 로그는 `%TEMP%\remotePCR-Player-<unix초>.log`. 손님 PC의 Moonlight 설정(`HKCU\Software\Moonlight Game Streaming Project`)은 건드리지 않는다.
- 아이콘(`app/moonlight.ico`)은 임시 "R" 모노그램이다. remotePCR 로고가 정해지면 교체한다.
