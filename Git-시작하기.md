# Git
Git은 분산 버전 관리 시스템입니다.

## 시작하기
1. [Git 공식 다운로드](https://git-scm.com/downloads/win)에서 윈도우용 설치 파일을 다운로드 받습니다.
2. 터미널에 아래 명령을 입력하여 설정합니다.
```
git config --global user.name "사용자이름"
git config --global user.email "이메일"
git config --global core.autocrlf input  # 줄바꿈 설정 (권장)
git config --global init.defaultBranch main  # 기본 브랜치 이름 변경 (권장)
```
3. 작업 디렉토리로 이동합니다.
```
cd "디렉토리 경로"
```
4. 터미널에 아래 명령을 입력하여 현재 디렉토리를 Git 저장소로 초기화합니다.
```
git init
(옵션) git clone "url"
```
5. 터미널에 아래 명령을 입력하여 파일을 스테이징합니다.
```
git add <파일명>  # 특정 파일 스테이징
git add .  # 모든 변경된 파일 스테이징
```
6. 터미널에 아래 명령을 입력하여 스테이징된 파일을 커밋합니다.
```
git commit -m "커밋 메시지"  # 커밋 생성
```
## 브랜치
`git branch`  # 현재 브랜치 확인
`git branch` <브랜치명>  # 새 브랜치 생성
`git switch` <브랜치명>  # 브랜치 이동
`git merge` <브랜치명>  # 현재 브랜치에 다른 브랜치 병합
`git rebase` <브랜치명>  # 커밋을 다른 브랜치 기반으로 재정렬