##  Cancelling Dispatch Blocks
* DispatchWorkItem들 중, queue의 head에 도달하여 실행을 시작하기 전 작업들만 취소가 가능하다.

### 여러 이미지를 다운받으며, 일부 작업들을 취소하는 예시
``` swift
var storedError: NSError?
let downloadGroup = DispatchGroup()
var addresses = [overlyAttachedGirlfriendURLString,
                 successKidURLString,
                 lotsOfFacesURLString]
addresses += addresses + addresses // 1
var blocks: [DispatchWorkItem] = [] // 2

for i in 0 ..< addresses.count {
  downloadGroup.enter()
  let block = DispatchWorkItem(flags: .inheritQoS) { // 3
    let index = Int(i)
    let address = addresses[index]
    let url = URL(string: address)
    let photo = DownloadPhoto(url: url!) {
      _, error in
      if error != nil {
        storedError = error
      }
      downloadGroup.leave()
    }
    PhotoManager.sharedManager.addPhoto(photo)
  }
  blocks.append(block)
  DispatchQueue.main.async(execute: block) // 4
}

for block in blocks[3 ..< blocks.count] { // 5
  let cancel = arc4random_uniform(2) // 6
  if cancel == 1 {
    block.cancel() // 7
    downloadGroup.leave() // 8
  }
}

downloadGroup.notify(queue: DispatchQueue.main) {
  completion?(storedError)
}
```
1. addresses array에 2개를 copy해서 3개 사본 보유
2. 나중에 dispatch block에서 사용하기 위해, blocks array를 initialize
3. DispatchWorkItem을 만들어서 flags parameter 지정. (QOS 클래스 상속 정의) 그리고 다음 클로저에서 해야할 수행작업 정의
4. blocks를 분할해서 첫 번째 3개 다운로드를 건너뛴다.
5. 랜덤 함수를 통해 0과 1중에 고름
6. 랜덤 숫자가 1이면 block을 취소한다. 대기열에서 실행은 하지 않고 대기하던 block이 취소된다.
7. 취소된 블록을 dispatch group에서 제거한다.

### 참고 자료

[Grand Central Dispatch Tutorial for Swift 3: Part 2/2](https://www.raywenderlich.com/148515/grand-central-dispatch-tutorial-swift-3-part-2)
