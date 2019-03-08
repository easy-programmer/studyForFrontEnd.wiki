## 1. 환경 설정

ㄱ) (필수) Visual Studio Code 설치 https://code.visualstudio.com/  
ㄴ) (필수) Git 설치 https://git-scm.com/download/win  
ㄷ) (옵션) Chrome vue.js devtools 설치 - _크롬 개발자도구에 확장프로그램으로 vue 개발자도구를 제공_

### 1.1 Visual Studio Code 실행
ㄱ) 터미널 실행 ( Visual Studio Code > 보기 > 통합터미널 )

#### [참고]
* Visual Studio Code 단축키 https://demun.github.io/vscode-tutorial/shortcuts/  
* Visual Studio Code > '확장' 기능을 통해 편의기능 사용 가능  
ㄱ) 한국어 메뉴 사용 원할 시, "Korean Language Pack for Visual Studio Code" 설치  
ㄴ) Javascript 결과 바로바로 확인 원할 시, "Quokka.js" 설치  

## 2. Git 연동
로컬 Workspace > Git bash 실행

```
$ git config --global user.name "계정명"
$ git config --global user.email "등록한 이메일 주소"
```

### 2.1 Git Repository 생성 > url 
```
$ git init
$ git remote add origin "https://github.com/easy-programmer/studyForFrontEnd.git"
```

### 2.2 Git Commit & Push
Visual Studio Code 에서 Git Repository 소스 관리 가능  
- Commit 
- Push  

#### [참고]  
http://ccambo.gitlab.io/2017/07/09/VSCODE-VSCode%EC%97%90-Git-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0/  
http://gomcine.tistory.com/entry/VS-Code%EC%97%90-Git-%EC%84%B8%ED%8C%85%ED%95%98%EA%B8%B0-Windows?category=624630  