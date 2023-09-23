## 👨‍🔬 실험 1
ViewController 전환 시 호출되는 Life Cycle 관련 메서드를 확인

![UIViewControllerLifecycle](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Ft1.daumcdn.net%2Fcfile%2Ftistory%2F2613D13C58C64DE32C)

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    print("viewDidLoad")
}

override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    print("viewWillAppear")
}

override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    print("viewDidAppear")
}

override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    print("viewWillDisappear")
}

override func viewDidDisappear(_ animated: Bool) {
    super.viewDidDisappear(animated)
    print("viewDidDisappear")
}
```

### 실행 화면
#### Present Modally 기본
![](https://hackmd.io/_uploads/BJPBC6o1p.gif)

#### Present Modally Full Screen
![](https://hackmd.io/_uploads/SkLIRTi1T.gif)

## 👨‍🔬 실험 2
Singleton Pattern을 활용

### PointManager
``` swift
class PointManager {
    static let shared = PointManager()
    private(set) var point: Int = 50
    
    private init() { }
    
    func decreasePoint(by count: Int) {
        guard point >= count else { return }
        point -= count
    }
}
```

### MainViewController
``` swift
class MainViewController: UIViewController {
    let pointManager = PointManager.shared
    
    @IBAction func refreshButtonTapped(_ sender: Any) {
        configuerUI()
    }
    
    private func configuerUI() {
        pointLabel.text = String(pointManager.point)
    }
}
```

### BuyingViewController
``` swift
class BuyingViewController: UIViewController {
    let pointManager = PointManager.shared
    
    @IBAction func purchaseButtonTapped(_ sender: Any) {
        pointManager.decreasePoint(by: 50)
        dismiss(animated: true, completion: nil)
    }
}
```
## 👨‍🔬 추가 실험 키워드

#### 1. Delegation Pattern
##### MainViewController
``` swift
class MainViewController: UIViewController {
    @IBAction func presentButtonTapped(_ sender: Any) {
        guard let buyingViewController = self.storyboard?.instantiateViewController(
            withIdentifier: "BuyingViewController"
        ) as? BuyingViewController else {
            return
        }

        buyingViewController.delegate = self
    }
}

extension MainViewController: BuyingViewControllerDelegate {
    func configurePointLabel(_ text: String) {
        pointLabel.text = text
    }
}
```

##### BuyingViewController
``` swift
protocol BuyingViewControllerDelegate: AnyObject {
    func configurePointLabel(_ text: String)
}

class BuyingViewController: UIViewController {
    weak var delegate: BuyingViewControllerDelegate?
    
    @IBAction func purchaseButtonTapped(_ sender: Any) {
        pointManager.decreasePoint(by: 50)
        self.delegate?.configurePointLabel(String(pointManager.point))
        dismiss(animated: true, completion: nil)
    }
}
```

#### 2. 화면 전환 방식 (Push, Present)
##### Push
![](https://hackmd.io/_uploads/ByOwCaoy6.gif)

``` swift
// MainViewController
guard let buyingViewController = self.storyboard?.instantiateViewController(
    withIdentifier: "BuyingViewController"
) as? BuyingViewController else {
    return
}

self.navigationController?.pushViewController(buyingViewController, animated: true)

// BuyingViewContoller
self.navigationController?.popViewController(animated: true)

```

##### Present
``` swift
// MainViewController
self.present(buyingViewController, animated: true)

// BuyingViewContoller
self.presentingViewController?.dismiss(animated: true)
```

#### 3. super 키워드
super 키워드는 부모 클래스를 뜻한다.

- viewDidLoad()를 사용할 때 super.viewDidLoad를 호출하는 이유?
    override되지 않은 super클래스의 viewDidLoad를 실행시켜주겠다는 뜻
    
    실제로 viewDidLoad엔 코드가 없기때문에 실행하지 않아도 문제가 없다.
    하지만 상속받은 부모의 초기화를 실행하고 오는 것은 좋은 습관/컨벤션이다.
    
    override에서 일부 구현만 새로 한다 -> super호출 필수
    override에서 모든 구현을 새로한다 -> super호출 필수x

---
### 🔎 참고문서
[super.ViewDidLoad를 호출하는 이유](https://velog.io/@3dots3craters/super.viewDidLoad%EB%A5%BC-%ED%98%B8%EC%B6%9C%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0%EB%8A%94)   
[View Controller의 생명주기](https://zeddios.tistory.com/43)   
[강한 참조, 약한 참조, 미소유 참조 - weak / unowned](https://velog.io/@wook4506/iOS-Swift-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EC%B0%B8%EC%A1%B0-%EB%B0%A9%EB%B2%95-strong-weak-unowned)   
[Delegate pattern](https://medium.com/@nimjea/delegation-pattern-in-swift-4-2-f6aca61f4bf5)   
[애플 공식문서 UIViewController](https://developer.apple.com/documentation/uikit/uiviewcontroller)   
[애플 공식문서 UINavigationController](https://developer.apple.com/documentation/uikit/uinavigationcontroller)