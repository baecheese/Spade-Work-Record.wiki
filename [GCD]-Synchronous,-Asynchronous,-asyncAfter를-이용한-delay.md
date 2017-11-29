## Synchronous vs Asynchronous
* GCD를 이용하면 dispatch로 동기식 / 비동기식으로 작업을 전달할 수 있다.
* Synchronous (동기)
	* 동기 함수는 작업이 완료된 후에 호출자에게 반환을 제어할 수 있다.
* Asynchronous
	* 비동기 함수는 기다리지 않고 즉시 반환한다.
	* 현재 스레드가 다음 함수로 진행되는 것을 차단하지 않는다.

## async 사용법
### Main Queue
* 기본적으론 concurrent queue (GCD) 작업이 완료되고 UI를 업데이트 하라
	* 이렇게 하려면 클로저 안에 클로저를 코딩한다
### Global Queue
* 보통 background에서의 UI외의 작업에서 쓴다.
### Custom Serial Queue
* background 작업을 순차적으로 수행시키고 추적할 때 사용
	* 우리는 한 작업의 실행만을 알기 때문에 자원 경합이 제거된다.
		* 이것은 Serial Queue이기 때문에 resource 경합이 발생하는 상황을 배제해도 된다.
	* 만약, 이 메소드에서 데이터가 필요하면 다른 클로저를 사용하여 인라인하여 검색하거나 그냥 sync를 고려해라.

##  작업 실행을 지연시키려면?
* lock같은 delay를 걸어놓으면 race condition이나 다른 타이밍 버그들에 걸릴 것
* 특정 시간에 작업을 실행하려면 옵션을 사용하라
	* 아래 코드는 첫 화면 실행에서의 지연 (바로 나타나는 거 보다 조금 있다가 나타나는게 좋음)
``` swift
let delayInSeconds = 1.0 // 1
DispatchQueue.main.asyncAfter(deadline: .now() + delayInSeconds) { // 2
  let count = PhotoManager.sharedManager.photos.count
  if count > 0 {
    self.navigationItem.prompt = nil
  } else {
    self.navigationItem.prompt = "Add photos with faces to Googlyify them!"
  }
}
```
	1. 지연 시간의 변수 (delay) 를 지정한다.
	2. 지정한 시간을 기다린 후, 비동기로 발생하는 블록 실행

###  언제 asyncAfter를 사용해야 하나?
* 일반적으로 main qeueue에서 쓰는 것이 좋다.
* global background queues 이나 custom serial queue들에서 사용할 때는 주의해야한다. (될 수 있으면 메인에서)

###  왜 Timer를 사용하지 말아야 하는가?
1. 가독성
* Timer를 사용하려면 메서드를 또 만들고 selector나 defined 메서드로  받아야 한다.
* DispatchQeueue와 asyncAfter는 간단하게 추가 가능
2. Timer는 run loop 에서 예약 된다.
* run loop를 오가며 예약이 잘 되었는지 확인해야함.
	* 차라리 Dispatch queue로 작업하는게 쉽다.

### 참고 자료
[Grand Central Dispatch Tutorial for Swift 3: Part 1/2](https://www.raywenderlich.com/148513/grand-central-dispatch-tutorial-swift-3-part-1)