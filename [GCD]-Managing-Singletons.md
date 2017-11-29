## 싱글톤 관리
* 싱글톤의 가장 큰 문제점
	* 싱글톤 인스턴스에 동시에 엑세스 되는 여러 컨트롤러에서 사용된다
	* 스레드로부터 안전하지 않다 
	* -> 때문에 스레드 안전 코드 이용
		1. 싱글톤 인스턴스 초기화 시
		2. 인스턴스 읽기/쓰기 시

* swift는 전역변수를 처음 초기화(이니셜라이져) 할 때, 원자적으로 한다.
* 전역변수의 임계영역은 두 쓰레드에서 동시에 실행되어선 안된다.

### 안전하게 초기화 하는 방법
``` swift
private let _sharedManager = PhotoManager() // 1

class PhotoManager {
  class var sharedManager: PhotoManager {
    return _sharedManager
  } // 2
  ...
}
```
1. private global 변수는 PhotoManager를 lazily하게 초기화 한다.
	* 가장 첫 번째 엑세스 에서만 발생
2. public sharedManager 변수는 private shareManager변수를 return한다
	* 이렇게 작업을 하면 Swift가 스레드의 안정성을 보장한다.

### 안전하게 쓰기/읽기 하는 방법
* Swift의 특징 let은 상수 = 읽기 전용 -> 쓰레드로부터 안전
<- -> var 는 그렇지 못함

``` swift
  fileprivate var _photos: [Photo] = []
  var photos: [Photo] {
    return _photos
  } // 2
  
  // 1
  func addPhoto(_ photo: Photo) {
    _photos.append(photo)
    DispatchQueue.main.async {
      self.postContentAddedNotification()
    }
  }
```
1.  addPhoto는 쓰기 메서드를 통해 photo array를 수정한다.
2.  getter 읽기 메서드는 photo array를 읽어올 때, copy를 취득해 array가 부적절하게 변형되는 것을 방지한다.

* 다른 스레드들이 photo array에 동시에 접근하여 getter를 쓰는 동안, addPhoto의 write 기능은 스레드에 대한 보호가 제공되지 않는다.

※ 값을 전달할 때 array의 copy를 써야 사본이 원본에 영향을 끼치지 않는다.

※ Swift 컬렉션은 필요에 따라 사본을 만들도록 최적화 되어있기 때문에 메모리 걱정은 안해도 됨

ex 값으로 전달된 배열이 전달된 후 처음으로 수정 된 경우

####  위와 같은 방법을 dispatch barriers라고 한다.
* concurrent queue 일 때, serial style의 병목을 일으키는 기능 그룹이다.
![](https://koenig-media.raywenderlich.com/uploads/2014/09/Dispatch-Barrier-Swift-480x272.png)
	* barrier이 실행되면 serial queue처럼 작동한다.
	* barrier이 끝나면 정삭적인 concurrent queue(동시 대기열)로 돌아간다.

####  barrier 설정 법
``` swift
fileprivate let concurrentPhotoQueue =
  DispatchQueue(
    label: "com.raywenderlich.GooglyPuff.photoQueue", // 1
    attributes: .concurrent) // 2
```
* barrier하게 작동할 queue를 생성
	* label은 디버깅할 때 좋은 이름으로 정한다.
	* 일반적으로는 DNS스타일로 정해야함
``` swift
// 변경 전
  func addPhoto(_ photo: Photo) {
    _photos.append(photo)
    DispatchQueue.main.async {
      self.postContentAddedNotification()
    }
  }

// 변경 후
func addPhoto(_ photo: Photo) {
  concurrentPhotoQueue.async(flags: .barrier) { // 1
    self._photos.append(photo) // 2
    DispatchQueue.main.async { // 3
      self.postContentAddedNotification()
    }
  }
}
```
1. 비동기 queue에 barrier에 전달
2. barrier이 되었을 때, 객체에 append
3. 마지막으로 사진을 추가했다는 알림 게시 (UI 작업이니까 기본 대기열에 전달)

* 그러나 자르지 않고 쓰기를 안전하게 하려면 sync를 써야함
* sync 사용 용도
	* dispacth barrier을 추적할 때
	* 클로저로 프로세스 데이터를 사용하기 전에 operation을 기다릴 때
#### -> 이 때는 DeadLock을 주의해야 한다.
* 첫 번째 작업이 두 번째 작업이 끝날 때까지 기다려야 한다. (무한 대기)

####  sync 사용 시기
1. main queue
* deadlock에 아주 조심해야한다. 
2. Global queue
* dispatch barrier을 통해 task가 완료되기를 기다릴 때 sync를 사용하기 괜찮은 후보
3. Custom queue
* main queue와 마찬가지로 아주 조심해야 한다.
	* queue에서 실행중이고, sync로 같은 queue를 target하고 있을 때, deadlock 발생

``` swift
// 수정 전
fileprivate var _photos: [Photo] = []
  var photos: [Photo] {
    return _photos
}

// 수정 후
var photos: [Photo] {
  var photosCopy: [Photo]!
  concurrentPhotoQueue.sync { // 1
    photosCopy = self._photos // 2
  }
  return photosCopy
}
```
1. concurrentPhotoQueue를 동기적으로 dispatch해서 읽기
2. copy한 photo array를 반환

☀️ 싱글톤으로부터 읽고 쓰기에 안전한 설계 완성

### 참고 자료
[Grand Central Dispatch Tutorial for Swift 3: Part 1/2](https://www.raywenderlich.com/148513/grand-central-dispatch-tutorial-swift-3-part-1)