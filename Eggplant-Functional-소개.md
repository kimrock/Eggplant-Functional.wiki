## Eggplant 간단 소개
* Eggplant는 영국/미국에 오피스를 두고 있는 자동화 솔루션 글로벌 리더입니다.
* Eggplant Functional은 Eggplant의 여러 제품들 중 GUI 테스트 자동화 도구입니다.
* [공식 웹사이트: https://eggplant.io/](https://eggplant.io/)
<img src="https://user-images.githubusercontent.com/42508143/54876797-464cb980-4e59-11e9-8897-fd320839da2e.png" width="600" alt="official website">
<br>

* Eggplant 제품들은 전 세계 약 650여 기업/조직에서 사용하고 있습니다.
* 국내에서는 이커머스 분야와 온라인 미디어, 금융계에서 입지를 넓혀가고 있습니다.
* 2018년 Gartner Magic Quadrant와 Forrester Wave에서 자동화 도구 부문 글로벌 리더로 선정된 바 있습니다.
<img src="https://user-images.githubusercontent.com/42508143/54876841-12be5f00-4e5a-11e9-8858-17dc3d3a4c7a.jpg" width=600 alt="GartnerMQ">
<br>

------
## Eggplant Functional 특징
* Eggplant Functional은 VNC/RDP를 통한 이미지 기반 자동화 도구입니다.
   * 따라서 VNC를 통해 네트워크로 GUI만 획득할 수 있으면, OS, 디바이스, 브라우저, 개발 언어의 제약 없이 자동화할 수 있습니다.
   * Windows, Linux, MacOS, iOS, Android OS 기기에 접근할 수 있으며, POS 기기와 같은 특수 플랫폼을 위한 integrator를 제공합니다.
   * 제품(앱, 웹, 디바이스)의 개발 코드에 테스트 코드를 추가하는 방식이 아닙니다. 실제 사용자의 UX와 동일한 인터랙션을 적용할 수 있습니다.
<br>

* OCR 기능을 통해 전 세계 180여 개 언어를 테스트 대상 화면에서 읽고 쓸 수 있습니다.
   * 아래는 SUT (System Under Test)에서 한글을 읽고 쓰는 예제입니다.
   * `TypeText "깃허브"`
   * `Click (text:"깃허브", Language:"Korean")`
<br>

* Eggplant에서 개발한 'SenseTalk' 스크립트 언어로 자동화/테스트 suite을 작성합니다.
   * 아래는 연결된 기기 화면 내에서 "targetImage"를 '찾고 Tap'하는 스크립트 예제입니다. 기대 결과는 모두 같습니다.
   * `Tab "targetImage"`
   * `Tab (image:"targetImage",waitFor:5)`
   * `If imageFound(image:"targetImage",waitFor:5) then Tap FoundImageLocation()`
<br>

* Selenium WebDriver를 Eggplant Functional 에디터에서 직접 또는 이미지 검색 기능과 결합하여 사용할 수 있습니다. 
   * [에그플랜트 기술문서](http://docs.testplant.com/ePF/using/epf-selenium-webdriver-testing.htm) 
<img src="https://user-images.githubusercontent.com/42508143/54879760-1c5abd80-4e80-11e9-8f22-e5144d5863d1.png" width=600 alt="WebDriver">
<br>
<br>

* ADB를 내장하고 있으며 Android ADB command를 지원합니다.
   * [에그플랜트 기술문서](http://docs.testplant.com/ePF/using/epf-adb-command-support.htm)
   * `adb "devices"`
   * `adb "shell dumpsys meminfo -a"`
   * `put ADBCall("shell input keyevent 82")`
   * [구글 디벨로퍼 ADB 페이지](https://developer.android.com/studio/command-line/adb.html#commandsummary)
<br>

------
# 온라인 트레이닝, Certification
* Eggplant 웹사이트에서 공식 온라인 학습 코스와 Certification 프로그램을 운영하고 있습니다.
* 온라인 학습 및 Certification 비용은 무료입니다. 단, Certification 응시를 위해서는 Work Email이 필요합니다.
* Eggplant Performance, Eggplant AI는 별개의 제품이며 이 문서에서는 다루지 않습니다.
   * [Eggplant Functional - Level 1 - Expert](https://eggplant.io/eggplant-functional-level-1)
   * [Eggplant Functional - Level 2 - Genius](https://eggplant.io/eggplant-functional-level-2-genius)
<img src="https://user-images.githubusercontent.com/42508143/54477134-3a08a100-4848-11e9-91b8-7593e46f0ff5.png" width=600 alt="Eggplant Certification">
<br>
<br>

* 온라인 학습 코스는 레슨 1개 마다 Slide, Video, Exercise 구성으로 되어 있으며 총 11개 레슨으로 구성되어 있습니다.
   * 모든 학습 코스와 Certification은 영문입니다. 슬라이드와 시각자료가 많으므로 그리 어렵지 않게 학습할 수 있습니다.
* Certification Level 1은 레슨 1-6까지, Level 2는 레슨 7-11까지 다룹니다.
   * Level 1: 환경설정, 기초 스크립팅, OCR, 모듈과 파라미터, 외부 데이터 활용, 디버깅
   * Level 2: 고급 스크립팅, 테스트 실행, 결과와 리포트, 프레임워크, 통합
<br>

------
# 트라이얼 라이선스 신청
* Eggplant Functional 인스톨러는 즉시 [다운로드](https://eggplant.io/eggplant-functional-downloads) 할 수 있으나, 활성화를 위해 라이선스 키가 필요합니다.
* [신청 페이지](http://info.eggplant.io/try-eggplant)에서 30일 무료 트라이얼 라이선스를 요청할 수 있습니다.
* Eggplant 세일즈팀에서 메일이 오면 *'Eggplant Functional Trial License Key'*를 원한다고 회신하면 아래와 같이 보내줍니다.
   > <img src="https://user-images.githubusercontent.com/42508143/54880374-5da29b80-4e87-11e9-9c56-e0851978b30e.png" width=450 alt="License key">
* Eggplant Functional 실행 후 라이선스 키만 입력하고 'Add' 하면 제품 활성화 됩니다.
* 트라이얼 기간이 지났는데 더 사용해보고 싶으시다면, 다시 한번 요청 메일을 보내보세요 :)
<br>
<br>
