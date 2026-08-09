# Next.js 단일 페이지 포트폴리오 구축 및 GitHub 업로드 과정

## 🎯 오늘의 목표
Next.js를 활용하여 나만의 포트폴리오 웹사이트를 단일 페이지(Single Page)로 디자인하고, 생성된 코드를 로컬 Git으로 버전 관리하여 GitHub 원격 저장소에 업로드(Push)한다.

## 🛠️ 실습 진행 과정

### 1. Next.js 프로젝트 생성
* VS Code 터미널에서 `npx create-next-app@latest my-portfolio` 명령어 실행
* TypeScript, Tailwind CSS 등 기본 설정 적용 완료

### 2. 단일 페이지 디자인 적용
* `app/page.tsx` 파일의 기존 코드를 초기화
* 메인 페이지에 Security Solution Engineer 직무에 맞춘 헤더, 기술 스택, 프로젝트 섹션 디자인 적용
* Tailwind CSS를 활용한 다크 모드 기반의 UI 구성

### 3. Git 및 GitHub 연동 (현재 폴더 기준)
* 로컬 저장소 초기화: `git init`
* 변경 사항 스테이징: `git add .`
* 버전(사진) 기록: `git commit -m "feat: 포트폴리오 초기 세팅 및 디자인 완료"`
* GitHub 원격 저장소 연결: `git remote add origin [레포지토리 주소]`
* 원격 저장소로 업로드: `git push -u origin main`

## 💡 트러블슈팅 및 깨달은 점
* **경로(Path) 에러:** `question-log` 폴더를 생성(`mkdir`)하지 않고 `cd` 명령어로 진입하려다 에러가 발생함. 현재 내가 터미널에서 어느 위치에 있는지 꺾쇠(`>`) 앞의 경로를 정확히 파악하는 것이 중요하다는 것을 깨달음.
* **Git 명령어 에러:** 윈도우 환경에 Git 프로그램이 설치되어 있지 않아 발생한 문제. 공식 홈페이지에서 Git을 설치하고 VS Code를 완전히 재시작하여 해결함.