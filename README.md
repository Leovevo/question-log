# 🚨 Trouble Shooting: Git & Next.js 에러 해결 기록

## 1. Git Push 권한 에러 (Repository not found)
* **문제 상황:** `git push -u origin main` 실행 시 저장소를 찾을 수 없다는 에러 발생. 깃허브 주소를 입력할 때 대괄호(`[]`)가 포함된 잘못된 주소로 연결되었음.
* **해결 방법:** 기존 원격 저장소 연결을 끊고 올바른 주소로 재연결하여 해결함.
  ```bash
  git remote remove origin
  git remote add origin [https://github.com/Leovevo/question-log.git](https://github.com/Leovevo/question-log.git)
  git push -u origin main

  # 🚨 Trouble Shooting: Git & Next.js 실습 에러 해결 기록

## 1. Git 명령어 인식 불가 에러
* **에러 메시지:** `git : 'git' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이름으로 인식되지 않습니다.`
* **원인:** Git 프로그램이 설치되지 않았거나, 설치 후 터미널이 환경 변수를 새로고침하지 못해 발생.
* **해결 방법:** VS Code를 완전히 종료한 후 재실행하고 새 터미널을 열어 해결 (`git --version`으로 정상 인식 확인).

## 2. Git 저장소 미생성 에러
* **에러 메시지:** `fatal: not a git repository (or any of the parent directories): .git`
* **원인:** 해당 폴더에 로컬 저장소를 생성하는 초기화 명령어를 실행하지 않아 타임머신(.git)이 켜지지 않음.
* **해결 방법:** 아래 명령어로 Git 저장소를 초기화.
  ```bash
## 
