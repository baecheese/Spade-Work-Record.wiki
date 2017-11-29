##  GCD에서 제공되는 주요 queues
1. Main queue
* 메인 스레드에서 실행되며,  serial queue(직렬 대기열) 이다.
2. Global queues
* 전체 시스템에서 공유하는 concurrent queue(동시 대기열)이다.
* 4가지의 우선순위로 나뉜다. (high, default, low, background)
	* background queue는 I/O Throttle이 되어있다.
		* Threottle이란, I/O의 양이나 속도에 제한을 걸어놓는 것
3. Custom queues
* serial queue 또는 concurrent queue
* 실제로는 Global queue 중의 하나로 처리되는 것으로 흐른다

#### * Apple은 Quality of Service (QoS)가 지정되어있기 때문에 이에 따라야 한다. Global concurrent queue의 우선순위는 직접 지정하지 말라.

### Qos(Quality of service) Class
1. User-interactive (사용자 상호 경험)
* 메인 스레드에서 실행되어야 하는 것
	* UI update, event handling, 대기 시간이 적은 작업들
2. User-initiated (사용자 시작)
* 높은 우선순위의 gobal queue
	* UI에서 시작된 비동기 작업 : 사용자가 즉각적인 결과를 기다리는 중 일 것
3. Utility (효율)
* 낮은 우선순위의 gobal queue
	* long-running task 종류
		* 보통 사용자에게 indicator가 보여지는 작업
		* 계산, I/O, 네트워킹, 연속적인 데이터 피드 등
4. Background
* Background 우선 순위의 global queue
	* 사용자가 직접 알지 못하는 작업
	* prefetching(미리 해야하는 작업), 유지보수, 사용자 상호작용이 필요하지 않고
	* 시간에 민감하지 않은 기타 작업들에 사용하라


### 참고 자료
[Grand Central Dispatch Tutorial for Swift 3: Part 1/2](https://www.raywenderlich.com/148513/grand-central-dispatch-tutorial-swift-3-part-1)