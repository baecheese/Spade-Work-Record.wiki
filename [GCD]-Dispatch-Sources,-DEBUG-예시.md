### Dispatch Sources
* Dispatch sources는 특정한 유형의 이벤트를 모니터 할 수 있다.
	* 유닉스 신호, 파일 설명자 등등..

#### DEBUG mode에서의 Dispatch Sources 예시
``` swift

#if DEBUG // 1
  var signal: DispatchSourceSignal? // 2
  private let setupSignalHandlerFor = { (_ object: AnyObject) -> Void in // 3
    let queue = DispatchQueue.main
    signal =
      DispatchSource.makeSignalSource(signal: Int32(SIGSTOP), queue: queue) // 4
    signal?.setEventHandler { // 5
      print("Hi, I am: \(object.description!)")
    }
    signal?.resume() // 6
  }
#endif

class PhotoCollectionViewController: UICollectionViewController {
  override func viewDidLoad() {
    super.viewDidLoad()
		// 7
		#if DEBUG
			_ = setupSignalHandlerFor(self)
		#endif
  }
}

```
1. 해당 사항은 < Project Settings -> Build Settings -> Swift Compiler - Custom Flags -> Other Swift Flags -> Debug. > 설정 후 이용 가능
2. 유닉스 신호를 모니터링 하기 위해, DispatchSourceSignal 타입의 signal 변수를 선언한다.
3. dispatch source를 일회적으로 사용할 전역 변수 setupSignalHandlerFor을 만든다
4. 여기서 signal 변수를 설정한다. SIGSTOP 유닉스 신호를 모니터링하고, main queue에서 받은 이벤트를 핸들링하도록 등록한다.
5. dispatch source가 성공적으로 만들어졌다면, SIGSTOP 신호를 받을 때마다 호출되는 이벤트 핸들러 클로저를 dispatch source에 등록한다. 핸들러는 클래스에 대한 설명을 print 함
6. 모든 source는 일시정지된 상태에서 시작된다. 여기서 dispatch source가 다시 시작하면, 모니터링 이벤트들을 시작할 수 있다.
7. 이 코드는 dispatch source를 초기화 한다.

![](https://koenig-media.raywenderlich.com/uploads/2016/12/debugger_pause.png)
* 위 과정이 끝난 후, 앱을 빌드하고, 디버거에서 일시정지를 중지했다가 다시 실행시켜보면
* console에 다음과 같이 나온다.

```
Hi, I am: <GooglyPuff.PhotoCollectionViewController: 0x7fbf0af08a10>
```

* 위의 기능을 통해 앱을 다시 시작할 때마다 객체를 디버그 하고 데이터를 표시할 수 있다.
* 또한 누군가가 악의적으로 디버그 애플리케이션을 내 앱에 붙이려 할 때, 사용자 지정 보안 논리를 설정하여 앱을 보호할 수 있다.
	* 이 방법은 디버거에서 조작하려는 객체를 찾는다.

* 써놓았던 print()에 bread point를 추가하고, 다시 시작해보자
* 그 후에 debugger에서 다음과 같이 써보자
```
(lldb) expr object.navigationItem.prompt = "WOOT!”
```

만약, 에러가 난다면 이렇게 쓰자
```
(lldb) expr let $vc = unsafeBitCast(0x7fbf0af08a10, to: GooglyPuff.PhotoCollectionViewController.self)
(lldb) expr $vc.navigationItem.prompt = "WOOT!"
```

![](https://koenig-media.raywenderlich.com/uploads/2016/12/debug_change_navitem_2-284x500.png)

이후, 다시 실행하면, 앱의 navigationItem.prompt가 WOOT!로 바뀌어있을 것이다.


### 참고자료
[Grand Central Dispatch Tutorial for Swift 3: Part 2/2](https://www.raywenderlich.com/148515/grand-central-dispatch-tutorial-swift-3-part-2)