## 👨‍🔬 실험 1
![실험1 실행화면](https://github.com/jyubong/Study10-A/assets/126065608/41b2c750-0924-4690-b499-4ba7f184ea62)

#### Registrant.swift

```swift
import UIKit

struct Registrant {
    let name: String
    let contactNumber: String
}

class ViewController: UIViewController {
    
    @IBOutlet weak var nameTextField: UITextField!
    @IBOutlet weak var phoneNumberTextField: UITextField!
    @IBOutlet weak var nameLabel: UILabel!
    @IBOutlet weak var phoneNumberLabel: UILabel!
    
    var registrantList: [Registrant] = []
    
    override func viewDidLoad() {
        super.viewDidLoad()
    }
    
    @IBAction func hitRegisterButton(_ sender: Any) {
        
        let registrant = Registrant(name: nameTextField.text!, contactNumber: phoneNumberTextField.text!)
        
        registrantList.append(registrant)
        
        nameLabel.text = registrant.name
        phoneNumberLabel.text = registrant.contactNumber
        
        nameTextField.text = ""
        phoneNumberTextField.text = ""
    }
    
    @IBAction func hitCheckButton(_ sender: Any) {
        let information = registrantList.last

        nameLabel.text = information?.name
        phoneNumberLabel.text = information?.contactNumber
    }
}
```

## 👨‍🔬 실험 2
> 왜 Cocoa MVC 패턴은 View와 Controller를 분리하기 어려운 것일까?
<img width="700" alt="스크린샷 2023-09-16 오전 11 27 58" src="https://github.com/jyubong/Study10-A/assets/124643367/ba4670be-6963-40ea-b53f-6e4c0dfde817">

- 위의 이미지는 현실적인 Cocoa MVC 패턴에 대한 이미지이다.
- View의 생명주기와 Controller가 서로 밀접하게 연관되어 있음을 알 수 있다.

> StoryBoard는 MVC 패턴의 관점에서 View라고 볼 수 있을 지
- StoryBoard의 내부 구현의 XML 코드를 들여다 봤을 때, 뷰를 구성하는 요소들의 태그로 대부분 구현되어있고 버튼 같은 경우는 `connections`란 태그 내부에서 Controller와 소통하고 있는 구조여서 View에 가깝다 생각되어집니다.

## 👨‍🔬 실험 3
![실험3 실행화면](https://github.com/jyubong/Study10-A/assets/126065608/6cabf467-7f4d-45be-b58a-58264e527788)

#### Registrant.swift
```swift
import UIKit

struct Registrant {
    
}

class ViewController: UIViewController {
    
    @IBOutlet weak var nameTextField: UITextField!
    @IBOutlet weak var phoneNumberTextField: UITextField!
    @IBOutlet weak var nameLabel: UILabel!
    @IBOutlet weak var phoneNumberLabel: UILabel!
    
    var registrantList: [Registrant] = [] //Modal
    
    @objc func nameChanged(_ noti: NSNotification) {
        nameLabel.text = nameTextField.text
        phoneNumberLabel.text = phoneNumberTextField.text
    }
    
    override func viewDidLoad() {
        super.viewDidLoad()
        NotificationCenter.default.addObserver(self, selector: #selector(nameChanged(_:)), name: Notification.Name("changeLabel"), object: nil)
    }

    @IBAction func hitRegisterButton(_ sender: Any) {
        NotificationCenter.default.post(name: Notification.Name("changeLabel"), object: nil)
    }
}
```

## 👨‍🔬 추가 실험 키워드
- KVO에 관하여

#### Registrant.swift
```swift
import Foundation

class Registrant: NSObject {
    @objc dynamic var name: String = ""
    @objc dynamic var phoneNumber: String = ""
}
```

#### ViewController.swift
```swift
import UIKit

class ViewController: UIViewController {
// 핵심 코드 부분을 제외한 나머지 코드는 삭제 하였음.

    // Model
    var registrant = Registrant()
    var nameObservation: NSKeyValueObservation?
    var numberObservation: NSKeyValueObservation?   
    
    func register() {
        nameObservation = registrant.observe(\.name, options: [.old, .new]) { registrant, change in
            self.nameLabel.text = change.newValue
        }
        
        numberObservation = registrant.observe(\.phoneNumber, options: [.old, .new]) { registrant, change in
            self.phoneNumberLabel.text = change.newValue
        }
    }
}
```
---
### 🔎 참고문서
- [뷰 컨트롤러의 생명주기](https://zeddios.tistory.com/43)
- [현실적인 Cocoa MVC 패턴](https://woozzang.tistory.com/89)
- [노티피케이션](https://developer.apple.com/documentation/foundation/notification)
- [노티피케이션 센터](https://developer.apple.com/documentation/foundation/notificationcenter)
- [KVO](https://developer.apple.com/documentation/swift/using-key-value-observing-in-swift#Annotate-a-Property-for-Key-Value-Observing)