Concurrency Programming을 복습하자💪

----
## 🖥️ Concurrency Programming

### ❓ 동시성 프로그래밍

#### 코어
- CPU에서 실제로 일을 처리하는 물리적인 처리자, 명령어를 실행하는 부품
- 한번에 한가지 일만 처리 가능

#### 스레드

##### 하드웨어에서의 스레드
- 논리적인 '코어'
- 하이퍼스레딩 기술을 사용하여 코어가 2개인것처럼 처리하는 것

##### 소프트웨어에서의 스레드
- 논리적인 '스레드'
- 프로세스 내부에서의 작업 단위
- 동시성 프로그래밍은 소프트웨어의 멀티 스레딩을 이용한 기술


#### 병렬 프로그래밍
- 여러 개의 CPU(코어)가 하나의 작업(Task)을 분담해서 처리하는 것
- 하나의 프로그램에서 여러개의 코어를 쓴다면 병렬프로그래밍
- 물리적인 개념 코어가 여러개 있을때 가능한 작업

#### 동시성 프로그래밍 / 직렬성 프로그래밍

##### 동시성
- `여러 개의 스레드`를 이용하여 논리적으로 `동시에` 여러 작업을 처리
- 컨텍트 스위칭 활용

##### 직렬성
- `단일 스레드` 작업 처리


#### 동기 / 비동기

##### 동기
작업이 끝나기를 기다린다

##### 비동기
작업이 끝나기를 기다리지 않는다


---

### ❓ GCD
Grand Central Dispatch
GCD는 개발자가 Queue에 작업을 보내면 그에 따른 스레드를 적절히 생성해서 분배해주는 방법
Dispatch프레임워크 중 Dispatch Queue를 사용 

#### Serial / Concurrent
##### Serial
- 단일 쓰레드
- 순서가 중요한 작업을 처리할때 사용

##### Concurrent
- 다중 쓰레드
- 각자 독립적이지만 유사한 여러개의 작업을 처리할 때 사용

```swift=
DispatchQueue.main.sync {} //단일, 동기
DispatchQueue.global().sync {} //다중, 동기
DispatchQueue.main.async {} //단일, 비동기
DispatchQueue.global().async {} //다중, 비동기
```

#### main / global
**Main Thread**
- 앱이 실행되는 동안에는 늘 메모리에 올라와있는 기본 스레드
- 메인 스레드에서부터 필요한 만큼의 스레드가 파생되는 것

**Main의 특징**
- 전역적으로 사용할 수 있다
- main thread에서 작업
- main run loop가 존재
- UI관련 작업은 모두 main에서 처리해야
    - UIKit은 성능상의 이유로 Thread Safe하지 않게 설계되어있다.
    - 모든 스레드의 RunLoop에 따라 각자가 UI를 그리게 된다면 UI가 그려지는 시점이 모두 제각각 + Race Condition 발생 가능 -> 기준을 하나로, Main RunLoop의 기준에 따르는 것으로 문제를 해결
- 메인스레드는 비동기처리가 불가능하다 
<details>
<summary>예시 코드</summary>

``` swift
DispatchQueue.main.async {
    for _ in 1...5 {
        print("😀😀😀😀😀")
        sleep(1)
    }
}

DispatchQueue.main.async {
    for _ in 1...5 {
        print("🥶🥶🥶🥶🥶")
        sleep(2)
    }
}

/* - 출력
😀😀😀😀😀
😀😀😀😀😀
😀😀😀😀😀
😀😀😀😀😀
😀😀😀😀😀
🥶🥶🥶🥶🥶
🥶🥶🥶🥶🥶
🥶🥶🥶🥶🥶
🥶🥶🥶🥶🥶
🥶🥶🥶🥶🥶
*/ 
```
**비동기(async)로 작업을 처리했기에 작업을 기다리지 않고 다음 작업이 실행되야하지 않나?**
작업이 끝나기를 기다리지는 않고 있지만 main 스레드라는, 단일 스레드에서만 작업이 이루어지고 있기 때문에 동시에 작업이 처리되지는 못하는 것
</details>

#### global
- Concurrent Queue
- 새로운 스레드를 만들어 그 위에서 작업을 처리
- 메모리에 올라왔다가 작업이 끝나고 나면 메모리에서 제거
- 어떤 코드가 먼저 실행될지는 예측 불가


#### custom(프라이빗)
``` swift
convenience init(label: String,
                 qos: DispatchQoS = .unspecified,
                 attributes: DispatchQueue.Attributes = [],
                 autoreleaseFrequency: DispatchQueue.AutoreleaseFrequency = .inherit,
                 target: DispatchQueue? = nil)
```
- label : name지정

- qos
    - 우선 순위 높은 순서 : userInteractive, userInitiated, default, utility, background, unspecified
    - 우선 순위가 높을 수록 더 많은 전력 소모
- attribute : .serial(default), .concurrent, .initiallyInacitve(activate()호출하여 작업 시작)

- autoreleaseFrequency : DispatchQueue가 자동으로 객체를 해제하는 빈도 값

- target: 
블록을 실행할 대상 큐입니다. 시스템이 현재 개체에 적합한 대기열을 제공하도록 하려면 DISPATCH_TARGET_QUEUE_DEFAULT를 지정합니다.

#### DispatchQueue 기능들
##### DispatchWorkItem
- 코드 블록을 캡슐화
- sync와 async 메서드의 execute 파라미터를 통해 전달

##### asyncAfter
- 시간차 실행
- deadline / wallDEadLine 파라미터로 전달

##### asyncAndWait
- 비동기 처리를 기다리기

---
##### GCD와 Swift Concurrency의 차이
- GCD : 스레드 개수의 제한이 없다. / 작업 시 스레드를 무한하게 생성하여 비동기 작업 처리 -> 속도에 초점
- Swift Concurrency : async는 제한 있음
- 병행하여 사용할 때 GCD우선순위가 더 높다


---
### 참고 문서
[야곰 강의 concurrency programming](https://yagom.net/courses/%eb%8f%99%ec%8b%9c%ec%84%b1-%ed%94%84%eb%a1%9c%ea%b7%b8%eb%9e%98%eb%b0%8d-concurrency-programming/)