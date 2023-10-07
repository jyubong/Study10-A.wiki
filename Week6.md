## SOLID

SRP (Single-Resopnsibility Principle)
한 클래스는 단 한가지 책임만 가져야한다

OCP (Open-Close-Principle)
확장에 열려있고 변경에는 닫혀있어야한다

LSP (Liskov Substitution Principle)
자식클래스가 부모클래스의 역할을 온전히 수행해야한다

ISP (Interface Segregation Principle)
클라이언트가 불필요한 인터페이스에 의존하지 말아야한다.

DIP (Dependency Inversion Principle)
상위 수준의 모듈은 하위수준의 모듈에 의존해서는 안된다.

---

기존 사전과제 코드는 객체지향으로 구성하지 않았으므로 SRP를 기반으로 하여 사전과제 틀만 새로 작성하도록 함

> Contact.swift
```swift
struct Contact {
    var name: String
    var age: String
    var phoneNumber: String
}
```

> ManageContact.swift
```swift
struct ManageContact {
    // 연락처 저장
    // 입력 받기
    // 연락처 검색
    // 연락처 목록 보여주기
    // 연락처 리스트
    
    var contacts: [Contact] = []
    
    func addContact(userInput: String) {
        contacts.append(userInput)
    }
    
    func searchContact() { }
    
    func showContact() { }
    
}
```

> UserInputManage.swift
```swift
struct UserInputManager {
    // main 인풋 받고
    // contact 인풋 받고
    // contact 유효성
    
    func mainInput() -> String {
        
    }
    
    func contactInput() -> String {
        
    }
    
    func validCheck() -> Bool { }
      
}
````

> main.swfit
```swift
struct ContactManageProgram {
    func run() {
        while true {
            switch UserInputManager().mainInput() {
            case "1":
                print("연락처 입력")
            case "2":
                print("연락처 목록 보기")
            case "3":
                print("연락처 검색")
            case "x":
                print("프로그램 종료")
                return
            default:
                print("에러")
            }
        }
    }
}
```

단일 책임 원칙에 대해서는 설계중에 충분히 고려가 가능했으나 개방-폐쇄 혹은 다른 원칙들은 설계중에 고려하기 어려웠음.