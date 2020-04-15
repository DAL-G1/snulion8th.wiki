Welcome to the snulion8th wiki!
# 첫번째 세미나 내용정리

## 웹의 기초

* 웹페이지들이 hyperlink을 통해 연결되어 하나의 웹사이트가 된다.

* HTML이랑 HyperTextMarkupLanguage의 약자. 

* 웹 브라우저는 사용자가 웹 사이트에 접근할 수 있도록 해줌.

* client는 요청자, Server는 제공자. client가 request를 보내면 Server는 그 request에 맞는 response를 보낸다. 



* URL은 Uniform Resource Identifier의 약자로, 접근방식을 나타내는 부분과 네트워크 상의 위치로 나누어져 있다.

* http와 https는 보안접근이냐 아니냐의 차이. s는 Secure을 의미하여, https는 보안 연결을 의미함. 

* Front-end는 이용자 눈에 보이는 부분(디자인,구조)를 담당, Back-end는 이용자 눈에 보이지 않는 서버(데이터 베이스) 쪽을 담당.

* 데이터 베이스는 데이터를 서로 엮어서 관리함.

* 프레임워크는 웹프로밍에서의 뼈대 역할. 프로그래밍 언어는 프레임 워크를 따라감.

* 다양한 프레임 워크와 프로그래밍 언어가 존재함. 멋사에서는 프론트 엔드 개발은 html,css,js 사용, 백엔드는 django사용.

## Github 세미나

* git은 규모가 큰 프로젝트 등을 진행할 때, 작업자들이 서로 협업할 수 있도록 만들어주는 소프트웨어. 크게 세가지로 나누면 다음과 같다.

1. 버전관리 -> git을 이용하면 언제,어떻게,무엇을 수정했는지 자동으로 기록됨.

2. 백업 -> 내 컴퓨터 안의 로컬 저장소 뿐만 아니라 git을 이용한 원격저장소에도 저장할 수 있어 파일 보호 가능.

3. 협업 -> 누가 어떤 부분을 수정했는지 알 수 있음.

### 리눅스 명령어

* cd -> 디렉터리 이동

* mkdir -> 디렉터리 만들기

* ls -> 현재 디렉터리의 파일,디렉터리 목록

* rm -r -> 디렉터리 지우기

* vim (파일명) -> 파일 편집기로 파일열기(만약 없다면 만들고 연다) 이후 :wq치면 write 후 quite

* cat (파일명) -> 파일 내 텍스트 간단히 확인 가능

### 깃의 버전관리

1. working tree ->우리 눈에 보이는 작업 디렉터리

2. stage -> 버전으로 만들고 싶은 파일이 대기하는 곳

3. repository -> 대기 중인 파일들을 버전으로 만들어 저장.

#### 파일 스테이징하기

1. git status

2. git add (파일명)

3. git commit -m "(변경사항메세지)"

4. git log -> (파일의 수정사항 볼 수 있음)

* git commit -am (파일명) -> add와 commit-m을 동시에 수행하는 코드

* git reset HEAD^ ->마지막에 한 커밋 취소

* git restore (파일명) -> 작업 트리에서의 수정내역도 지움

### 브랜치

* 브랜치는 새로운 기능을 만드는 등, 새로운 시도를 할 때 잘 동작하던 버전은 그대로 둔 채 새로운 기능을 추가할 떄 용이

* git branch (branch이름) -> branch 만들기

* git checkout (branch이름) -> 다른 branch로 넘어감

* git log --oneline --branches --graph ->branch에 따른 버전 상태 확인가능

* git merge (A branch) -> 현재 위치한 branch와 A branch를 병합. 병합할때는 충돌이 일어남으로 vim을 이용해 충돌을 직접 수정해 주어야 함.