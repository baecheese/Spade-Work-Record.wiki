##  이 외의 GCD 기능들
###  Testing Asynchronous Code
* Xcode에서 테스트는 XCTestCase의 subClass로 간주된다.
* 때문에 어떤 메소드는 test의 서명을 받으며 실행
* Testing은 main thread에서 발생하므로, 모든 test는 serial(순차적)로 발생
	* 테스트 메소드가 끝나면 다음 테스트 메소드로 이동
	* 비동기 코드를 테스트 하기 위해서는 *Semaphores*나 *Expectations*를 이용

### Solution to the asynchronous code testing problem (1)
### - Semaphores
``` swift
let url = URL(string: urlString)
let semaphore = DispatchSemaphore(value: 0) // 1
let _ = DownloadPhoto(url: url!) {
  _, error in
  if let error = error {
    XCTFail("\(urlString) failed. \(error.localizedDescription)")
  }   
  semaphore.signal() // 2
}
let timeout = DispatchTime.now() + .seconds(defaultTimeoutLengthInSeconds)
if semaphore.wait(timeout: timeout) == .timedOut { // 3
  XCTFail("\(urlString) timed out")
} 
```
1. 세마포어를 만들고, 시작값을 설정.
	* 세마포어의 시작값이란, 세마포어를 증가시키지 않고 세마포어에 엑세스 할 수 있는 항목의 수를 나타낸다.
	* 세마포어를 증가시키는 것은 signaling이라고 한다.
2. 완료 시, 세마포어에 신호를 보낸다.
3. 주어진 timeout에 기반해 세마포어를 기다린다.
	* 이 호출은 세마포어가 신호를 받을 때까지 현재 스레드를 차단하는 것
	* 이 함수는 timeout이 되면 0을 리턴한다.

#### 네트워크가 연결 되어있을 때
![](https://koenig-media.raywenderlich.com/uploads/2016/12/semaphore_test_success_2-642x500.png)
#### 네크워크가 연결 되어있지 않을 때
![](https://koenig-media.raywenderlich.com/uploads/2016/12/semaphore_test_failure_2-650x404.png)
* 네트워크 연결을 해놓으면 성공하지만, 네트워크가 연결되어있지 않으면 위와 같이 10초 후 실패로 결과가 완료됨

### Solution to the asynchronous code testing problem (2)
### - Expectations
* expectation을 걸어놓고 기대치에 충족할 때까지 대기한다.
	* 기대치를 설정하고 비동기 작업을 할 수 있음

``` swift
let url = URL(string: urlString)
let downloadExpectation = 
  expectation(description: "Image downloaded from \(urlString)") // 1
let _ = DownloadPhoto(url: url!) {
  _, error in
  if let error = error {
    XCTFail("\(urlString) failed. \(error.localizedDescription)")
  }   
  downloadExpectation.fulfill() // 2
}   
waitForExpectations(timeout: 10) { // 3
  error in
  if let error = error {
    XCTFail(error.localizedDescription)
  }   
} 
```
1. expectation(description:)을 통해 expectation만들기
2. error가 아닐 때마다 fulfill()을 호출해 기대치에 만족하고 있다고 비동기로 표시
3. expectation가 다 채워질 때까지 대기. 대기 시간이 초과하면 오류 처리

### 참고 자료
[Grand Central Dispatch Tutorial for Swift 3: Part 2/2](https://www.raywenderlich.com/148515/grand-central-dispatch-tutorial-swift-3-part-2)