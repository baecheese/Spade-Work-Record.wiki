# GCD - Grand Central Dispatch
## Dispatch queue
DispatchQueue는 작업 항목의 실행을 관리합니다. 대기열에 제출 된 각 작업 항목은 *시스템이 관리하는 스레드 풀*에서 처리된다.

## GCD
* 동시 작업을 관리하기 위한 저수준 API
* 계산이 많은 작업을 백그라운드에서 작업 -> 앱의 응답속도를 향상

###  Concurrency 
* iOS의 프로세스(애플리케이션)은 하나 이상의 스레드로 구성
	* 이 스레드들은 운영체제 스케줄러에 의해 관리된다
	* 스레드들은 각각은 동시에 실행될 수 있지만, 
	*  이것에 대한 발생과 관리는 시스템에 의해 결정된다.
	
![](https://koenig-media.raywenderlich.com/uploads/2014/01/Concurrency_vs_Parallelism.png)

### Sing core Devices
* Context Switch
	* Time slicing을 통해 동시성 실현

### Multi core devices
* 병렬처리를 통해 동시에 여러 스레드를 실행

###  GCD와 Thread
* GCD는 쓰레드 위에 구축된다
	* *GCD 핵심 엔진이 쓰레드 공용 풀을 관리한다*
*  GCD를 사용하면 코드 블록이나 작업 항목을 dispatch queue에 추가할 수 있다. 
	* 코드를 구조화 하면 동시에 실행할 코드 블록과 그렇지 않은 코드 블록을 찾을 수 있다. 
		* ⚡️어떻게 순서를 정하는지?
* *GCD*는 시스템 및 사용 가능한 시스템 자원에 따라 *병렬처리* 수준을 결정한다
	* *병렬처리는 동시성을 필요로 하지만 동시성은 병렬처리를 보장하지 않는다는 점을 유의*
	* Concurrency와 Parallelism (동시성과 평행성)
	* 동시성은 구조에 관한 것 <- -> 병렬처리는 실행에 관한 것 
		* 동시성 : 여러 개의 스레드를 time slice하여 동시에 실행되는 것처럼 하는 효과
		* 병렬처리 : 여러 개의 core에서 두개 이상의 스레드가 실제로 동시에 실행되고 있는 효과
##### 	* GCD는 병렬처리는 해주지만 사용시 동시성 문제 (동기화 문제 : Race Condition, Dead lock...)는 프로그래머가 유의해서 코딩해야한다.

### Queue
* GCD는 대표적으로 DispatchQueue를 제공
* Dispatch Queue는 FIFO 순서의 작업.
	* 디스패치 대기열은 스레드로부터 안전하므로 여러 스레드에서 동시에 엑세스할 수 있다.

####  Serial Queue
![](https://koenig-media.raywenderlich.com/uploads/2014/09/Serial-Queue-Swift-480x272.png)
* 직렬 대기열은 주어진 시간에 하나의 작업만 실행도도록 한다
* GCD는 실행 시간을 제어한다. 
* 하나의 작업 종료와 다음 작업 시작 사이의 시간을 알 수 없다.

#### Concurrent Queue
![](https://koenig-media.raywenderlich.com/uploads/2014/09/Concurrent-Queue-Swift-480x272.png)
* 동시 대기열은 여러 작업을 동시에 실행할 수 있다.
* 작업은 추가된 순서대로 시작되도록 보장한다.
	* But, 작업은 시작된 순서에 관계없이 완료될 수 있다.
* 다음 작업을 시작하는 데 걸리는 시간이나 주어진 시간에 실행되는 작업의 수를 알지 못한다.
* 작업을 시작하는 시기는 전적으로 GCD에 의해 결정된다.
* 병렬성이면서도 동시성일 순 있다


#### 참고 자료
[Grand Central Dispatch Tutorial for Swift 3: Part 1/2](https://www.raywenderlich.com/148513/grand-central-dispatch-tutorial-swift-3-part-1)