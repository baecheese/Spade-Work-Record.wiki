## Dispatch Groups
* call back 형식으로 응답되는 데이터를 받고, 이후 처리를 하고 싶을 때 사용할 수 있다. 

###  예시 코드 (수정 전)
``` swift
func downloadPhotosWithCompletion(
  _ completion: BatchPhotoDownloadingCompletionClosure?) {
  var storedError: NSError?
  for address in [overlyAttachedGirlfriendURLString,
                  successKidURLString,
                  lotsOfFacesURLString] {
                    let url = URL(string: address)
                    let photo = DownloadPhoto(url: url!) {
                      _, error in
                      if error != nil {
                        storedError = error
                      }
                    }
                    PhotoManager.sharedManager.addPhoto(photo)
    }
    
    completion?(storedError)
}
```
*  DownloadPhoto(url:) 호출은 즉시 반환 되지만, 실제 다운로드는 비동기 적으로 진행된다.
	* 때문에 completion에서 받아지는 error는 다운로드가 완료되고 될 것이란 보장이 없다.

### group dispatch 예시 코드 (수정 후)
``` swift
DispatchQueue.global(qos: .userInitiated).async { // 1
  var storedError: NSError?
  let downloadGroup = DispatchGroup() // 2
  for address in [overlyAttachedGirlfriendURLString, 
                  successKidURLString,
                  lotsOfFacesURLString] {
    let url = URL(string: address)
    downloadGroup.enter() // 3
    let photo = DownloadPhoto(url: url!) {
      _, error in
      if error != nil {
        storedError = error
      }   
      downloadGroup.leave() // 4
    }   
    PhotoManager.sharedManager.addPhoto(photo)
  }   
      
  downloadGroup.wait() // 5
  DispatchQueue.main.async { // 6
    completion?(storedError)
  }   
}
```
1. 현재의 스레드를 차단하는 synchronous wait method를 사용해서 이 async 메소드를 background에 놓아 main thread를 차단하지 않게 한다.
2. 새로운 dispatch group
3. enter는 Dispatch group에 작엡이 시작되었다고 수동으로 알리는 것.
	* enter()와 leave() 수를 맞춰야 한다. 안그러면 app crash가 남.
4. leave()로 작업이 완료되었음을 알림
5. wait()로 스레드를 멈추고 위의 작업이 완료되는 것을 기다린다. 
	* 이것은 사진 생성 작업이 완료되기까지 기다리기 때문에 영원히 기다릴 수도 있다.
	* 이럴 때는 wait(timeout:)으로 timeout을 걸어준다
6. 이 시점에는 작업이 완료되거나 시간이 초과되었다. 완료된 클로저를 실행하기 위해 main queue로 돌아간다.

* dispatch group은 비동기 작업을 모두 마치는 동안 main thread를 보류하고 싶지 않으므로 사용한다.
* 비동기 모델은 네트워크와 같은 시간이 오래 걸리는 작업 이후에 UI를 업데이트 할 수 있게 하는 것이 좋은 점이다.
	* 지금도 좋지만 가능한 thread를 차단하지 않는 방법을 취하는게 가장 좋다.

###  thread를 차단하지 않는 예시 코드 (추가 수정)
``` swift
// 1
var storedError: NSError?
let downloadGroup = DispatchGroup()
for address in [overlyAttachedGirlfriendURLString,
                successKidURLString,
                lotsOfFacesURLString] {
  let url = URL(string: address)
  downloadGroup.enter()
  let photo = DownloadPhoto(url: url!) {
    _, error in
    if error != nil {
      storedError = error
    }   
    downloadGroup.leave()
  }   
  PhotoManager.sharedManager.addPhoto(photo)
}   
    
downloadGroup.notify(queue: DispatchQueue.main) { // 2
  completion?(storedError)
}
```
1. 새로 구현된 async에서는 main thread를 차단하지 않는다 (둘러싸고 잇던 글로벌 디스패치 해제)
2. notify(queue:work:)는 비동기 완료 클로저 역할을 한다. dispatch group에 등록했던 작업이 완료되면 main queue로 완료 작업이 실행되도록 지정.

### for in 대신 DispatchQueue.concurrentPerform 쓰기 - Concurrency Looping
* for 문을 통해 진행했던 이미지 다운로드를 DispatchQueue.concurrentPerform(iterations:execute:)로 변경할 수 있다.
* 주어진 작업량에 최적의 반복 횟수를 부여할 때 주의가 필요하다.
	* 많은 반복 횟수와 적은 작업량이 주어지면 overhead가 발생으로 concurrent call의 장점이 무산될 수 있다.
* 해당 기술은 serial qeueue에는 이점이 없음 (그냥 원래대로의 for 써도 됨)
* ☀️ concurrent queue의 가장 좋은 이용법은 진행상황을 추적해야 하는 경우

``` swift
var storedError: NSError?
let downloadGroup = DispatchGroup()
let addresses = [overlyAttachedGirlfriendURLString,
                 successKidURLString,
                 lotsOfFacesURLString]
let _ = DispatchQueue.global(qos: .userInitiated)
DispatchQueue.concurrentPerform(iterations: addresses.count) {
  i in
  let index = Int(i)
  let address = addresses[index]
  let url = URL(string: address)
  downloadGroup.enter()
  let photo = DownloadPhoto(url: url!) {
    _, error in
    if error != nil {
      storedError = error
    }
    downloadGroup.leave()
  }
  PhotoManager.sharedManager.addPhoto(photo)
}
downloadGroup.notify(queue: DispatchQueue.main) {
  completion?(storedError)
}
```
* 이전 for 루프 대신 DispatchQueue.concurrentPerform(iterations:execute:)를 통해 concurrent looping으로 처리

### 그러나 이 수정 코드는 사실 크게 가치가 없다. (반전 😱) 
### 이유
1. for로 처음 실행했던 것보다 병렬적으로 스레드를 실행하기 위해 드는 비용이 더 큼

    ☀️ DispatchQueue.concurrentPerform(iterations:execute:)는 아주 큰 set를 반복하는 데에 사용하기 적절함

2. 앱을 만드는 시간은 제한적이다. 최적화에 대한 노력은 눈에 띄고 가치있는 것을 선택하라.
3. 이런 작업들은 함께 일하는 동료 개발자들과 협의 요망...


### 참고 자료
[Grand Central Dispatch Tutorial for Swift 3: Part 2/2](https://www.raywenderlich.com/148515/grand-central-dispatch-tutorial-swift-3-part-2)