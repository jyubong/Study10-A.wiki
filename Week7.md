## 👨‍🔬 실험 1
Closure를 활용해 게임 캐릭터에 스킬 적용하기

```swift
struct Character {
    let attack: () -> Void = {
        print("내 검을 받아랏!!!")
    }
    
    let heal: () -> Void = {
        print("hp를 회복하였습니다.")
    }
    
    let shield: () -> Void = {
        print("방어막 생성 짜란")
    }
    
    let specialMove: () -> Void = {
        print("필살기 공격이다")
    }
    
    func tabShiftKey(skill: () -> Void) {
        skill()
    }
}

let charles = Character()
charles.tabShiftKey(skill: charles.attack)
charles.tabShiftKey(skill: charles.shield)

```

## 👨‍🔬 실험 2
map, reduce, filter를 활용해보기
```swift
let fruits = ["사과", "바나나", "딸기", "배", "망고"]

let fruitsJuiceList = fruits.map { $0 + "쥬스" }

let fruitsList = fruits.reduce("과일 종류 : ") { $0 + ($1 + ", " ) }

let twoLettersFruits = fruits.filter { $0.count == 2 }
```


## 👨‍🔬 실험 3
우리가 직접 같은 기능을 하는 고차 함수를 만들어보기
```swift
extension Array {
    func myMap(_ transform: (Element) -> Element) -> Self {
        var result: [Element] = []
        
        for item in self {
            result.append(transform(item))
        }
        
        return result
    }
    
    func myFilter(_ transform: (Element) -> Bool) -> Self {
        var result: [Element] = []
        
        for item in self {
            if transform(item) {
                result.append(item)
            }
        }
        
        return result
    }
    
    func myReduce<Result>(_ initialResult: Result, _ nextPartialResult: (Result, Self.Element) -> Result) -> Result {
        var result: Result = initialResult
        
        for item in self {
            result = nextPartialResult(result, item)
        }
        
        return result
    }
}
```

## 👨‍🔬 추가 실험
Closure 축약 표현식
```swift
let names: [String] = ["jyubong", "charles", "hisop"]

var reversed: [String] = names.sorted(by: { (first: String, second: String) -> Bool in
    return first > second
})

// 후행 클로저
reversed = names.sorted() { (first: String, second: String) -> Bool in
    return first > second
}

// () 생략
reversed = names.sorted { (first: String, second: String) -> Bool in
    return first > second
}

// 타입 생략
reversed = names.sorted { (first, second) in
    return first > second
}

// 단축 인자
reversed = names.sorted {
    return $0 > $1
}

// 암시적 반환
reversed = names.sorted { $0 > $1 }

// 연산자 함수를 클로저의 함수로 사용
reversed = names.sorted(by: >)
```
Variadic Function  
함수의 합성(커링, 체이닝 등)  
Functional Programming    
CompletionHandler  

---
### 🔎 참고문서
[애플 공식문서 : Closures](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/closures)   
[애플 공식문서 : Functions](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/functions)   
[커링(Currying)이란](https://jusung.github.io/Currying/)   
[Escaping 클로저 (@escaping)](https://jusung.github.io/Escaping-Closure/)