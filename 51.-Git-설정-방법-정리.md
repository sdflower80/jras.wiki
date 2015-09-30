# 이클립스에서 Git 으로 프로젝트 설정하기

### 1. 이클립스 설치 및 Workspace 지정
먼저 eclipse.org 에서 이클립스를 받는다. 현재 나온 최신 버전인 Mars 버전을 받는다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%205.09.22.png)

***

이클립스는 워크스페이스 디렉토리를 요구하므로, 우선 개발하기 위한 적당한 디렉토리를 만들어 워크스페이스로 잡는다.
여기서는 jras-study-workspace 라고 디렉토리를 생성하였다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%205.24.38.png)

***

다운로드 받은 이클립스를 압축을 해제하여 실행해주면 아래처럼 워크스페이스를 지정하게 된다.
앞에서 설정한 경로로 셋팅해주고 OK 를 클릭 한다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%205.29.58.png)

***

실행하면 아래와 같이 Welcome 화면이 나오게 된다. 우측 상단의 Workbench 버튼을 눌러 Welcome 화면을 닫는다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%205.37.57.png)

***

### 2. 이클립스에서 Git 설정하고 데이터 Clone 하기

이클립스 Mars 버전은 Git 을 포함하고 있으므로 특별한 설정 없이 Git 을 사용할 수 있다.
이크립스 상단의 메뉴에서 Window - Show View - Other 를 선택한다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%205.43.06.png)

***

새로 뜬 창에서 Git 디렉토리에 있는 Git Repositories, Git Staging 을 선택하여 OK 를 클릭한다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%206.08.13.png)

***

아래와 같이 두 개의 뷰가 나타난 것을 확인한다. 탭이 겹쳐서 나타난 경우 해당 특정 탭을 끌어다가 원하는 곳에 놓으면 탭을 분리할 수 있다.
여기서는 Git Reposiotries 탭을 왼쪽 하단으로 끌어다 놓았다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%206.13.07.png)

***

이제 Github 저장소를 추가하기 위해 레파지토리 클론 Url 을 준비해두자. 레파지토리 클론 Url 은 사이트에 접속하면 Clone Url 이란 부분을 아래 그림처럼 확인 할 수 있다. 복사를 해두어도 되고 메모장 등에 메모를 해두자.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%2011.26.54.png)

***

이제 GitHub 저장소 추가를 위해서 아래 그림처럼 Git Repositories 탭에서 'Clone a Git repository' 를 클릭한다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%206.19.33.png)

***

아래 그림처럼 창이 하나 뜨면 아까 복사해두었던 레파토리 클론 Url 을 입력하고, 하단에 계정과 암호를 입력해준다.
**Url 을 붙여넣으면 그 아래 Host 와 Repository path, Protocal 이 자동으로 채워진다.**

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%2010.48.56.png)

***

여기서 입력한 Url 은 https://github.com/khan0405/ReminderAndStarter.git 이고, 입력된 화면은 아래와 같다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-29%20%EC%98%A4%ED%9B%84%2011.34.27.png)

***

위 화면에서 Next 를 클릭하면 아래와 같이 브랜치를 선택하는 화면이 나온다. master 브랜치는 필수로 선택하고 나머지 브랜치도 필요하면 선택한다. 하단의 Next 를 클릭한다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-30%20%EC%98%A4%EC%A0%84%2012.16.59.png)

***

다음 화면에서는 Github 서버 레파지토리에서 내려받을 로컬의 위치를 설정하는 내용이 나온다. 

이때 기본 경로를 잘 살펴보면 이클립스에서 사용하는 워크스페이스 경로가 아닌걸 알 수 있다. 물론 워크스페이스가 아니어도 이클립스가 작동하는데 문제는 없지만, 디렉토리를 직접 찾아갈때 혼란이 있을 수 있으므로 가능하면 워크스페이스 안으로 맞춰주는게 좋으니 경로를 변경하도록 한다.
오른쪽의 Browse 버튼을 눌러 경로를 워크스페이스로 맞춰준다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-30%20%EC%98%A4%EC%A0%84%2012.26.58.png)

***

아래는 워크스페이스로 맞춰준 화면이다. 최종 경로를 /Users/sdflower/workspace/jras-study-workspace/ReminderAndStarter 로 했다. 

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-30%20%EC%98%A4%EC%A0%84%2012.39.58.png)

***

경로를 변경하였으면 Finish 를 눌러 준다. 진행중인 창이 뜨고 정상적으로 파일이 내려받아지면 아래 그림처럼 왼쪽 하단에 정보가 나타나게 된다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-30%20%EC%98%A4%EC%A0%84%2012.45.02.png)

***

### 3. Git 레파지토리로부터 이클립스 프로젝트 임포트 하기

아직 끝난것이 아니다. 이제 Git 관련 설정이 마무리 되었고 이 데이터들을 이클립스 프로젝트로 만들어줘야 한다. 
이클립스에서는 Import Projects 라는걸 통해서 레파지토리의 파일을 프로젝트로 만들 수 있다.
아래 그림처럼 'Working Directory' 에서 마우스 우클릭을 하고 Import Projects 를 클릭한다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-30%20%EC%98%A4%EC%A0%84%201.09.37.png)

***

다음 화면에서 'import as general project' 를 선택하고 'Next' 를 클릭한다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-30%20%EC%98%A4%EC%A0%84%201.14.08.png)

***

Finish 를 클릭하여 임포트를 완료한다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-30%20%EC%98%A4%EC%A0%84%201.22.27.png)

***

프로젝트 임포트가 완료되면 이클립스 좌측 상단에 프로젝트가 보인다.

![](https://github.com/khan0405/ReminderAndStarter/blob/master/sdflower80/jras-document/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202015-09-30%20%EC%98%A4%EC%A0%84%201.34.40.png)

이렇게 Git 에서 클론한 파일 혹은 디렉토리를 이클립스에서 개발 형태로 사용하려면 바로 파일을 접근해서 사용할 수 없고 임포틑 해줘야 한다.

지금 임포트된 디렉토리는 Git 레파지토리 전체를 임포트 하였다. 이 자체는 단순 임포트 이고 개발 형태로는 사용할 수는 없다. 그냥 전체 디렉토리의 내용을 이클립스 영역으로 가져옴으로서 이클립스가 인덱싱을 하게 하여 빠른 검색을 할 수 있게 하는 장점만 있을 뿐이다.

자바 개발을 하려면 자바 특성 프로젝트로 만들어야만 가능하다. 혹은 웹 어플리케이션 특성이나 메이븐 등의 특성도 가능하다.
이번에는 이정도에서 마무리하고 다음에는 프로젝트를 만들고 프로젝트 특성을 설정하여 Git 을 통해서 Commit 하고 Push 까지 하는 부분을 설명하도록 하겠다.
