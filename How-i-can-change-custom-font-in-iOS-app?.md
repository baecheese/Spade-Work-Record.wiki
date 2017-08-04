## 🍔 How i can change custom font in iOS app?

어플 텍스트를 커스텀 폰트로 바꾸는 방법을 알아보았다.

### 1. 원하는 폰트의 파일(otf 또는 ttf)을 프로젝트 리소스에 추가한다.
![](https://raw.githubusercontent.com/baecheese/DiaryRecord/7b7d7205ec541c93b8decd54c22c624df25d9edd/Plan/note/font%20setting%20screen%20image/1.png)

서체 관리자 폴더에서 에서 원하는 폰트를 우클릭하고, 폴더로 보기를 하면 파일들을 모아놓은 폴더로 이동한다. 거기서 파일을 프로젝트로 끌면 된다.

![](https://raw.githubusercontent.com/baecheese/DiaryRecord/7b7d7205ec541c93b8decd54c22c624df25d9edd/Plan/note/font%20setting%20screen%20image/2.png)

이렇게 옮겼다.

### 2. info.plist - Fonts provided by application을 추가 - Fonts provided by application에서 String 항목으로 아까 옮긴 폰트 파일 이름(확장자 포함)을 추가한다.
![](https://raw.githubusercontent.com/baecheese/DiaryRecord/7b7d7205ec541c93b8decd54c22c624df25d9edd/Plan/note/font%20setting%20screen%20image/3.png)

### 3. 프로젝트 Targets - Build Phases - Copy Bundle Resources에서 + 버튼으로 원하는 폰트를 추가해준다.
![](https://raw.githubusercontent.com/baecheese/DiaryRecord/ReadPage/Plan/note/font%20setting%20screen%20image/4.png)

이렇게 해야 앱을 설치하였을 때, 폰트도 같이 설치될 것이다.

### 4. 변경된 폰트 사용

    contentTextView.font = UIFont(name: "NanumMyeongjo", size: 30)

swift에서는 다음과 같은 코드로 설정 할 수 있다. name 안에 폰트의 이름을 " " 로 감싸 적어준다.

* test screen

![](https://raw.githubusercontent.com/baecheese/DiaryRecord/5ce4633f0c8188902e803b20da71ced56b938596/Plan/note/font%20setting%20screen%20image/5.png)

UI는 극혐이지만, 테스트 중이니 조용히 무시한다. 폰트는 나눔 명조로 잘 설정 되었다.