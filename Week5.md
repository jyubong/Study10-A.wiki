## 👨‍🔬 실험 1

### UML을 바탕으로 코드를 작성
<img width="1137" alt="646f3ac7324ce85b6f35bfc2" src="https://github.com/jyubong/Study10-A/assets/126065608/6c544bd6-f46f-4a71-854b-3ad0a1756756">

![](https://s3.ap-northeast-2.amazonaws.com/media.yagom-academy.kr/resources/6131c8fa2e11413823f8dd7f/6184aa5aa8de9c225ae0aedc.jpg)

#### Person
``` swift
class Person {
    let name: String
    var money: Int
    var coffee: Coffee?
    
    init(name: String, money: Int) {
        self.name = name
        self.money = money
    }
    
    func buy(_ menu: CoffeeMenu, at shop: CoffeeShop) {
        if self.money >= menu.price {
            self.coffee = shop.order(menu)
            self.money -= menu.price
            
            print("남은 잔액은 \(self.money)입니다.")
        } else {
            print("잔액이 부족합니다.")
        }
    }
}
```

#### Coffee
``` swift
final class Coffee {
    var kind: CoffeeMenu
    var amount: Int = 0
    
    init(kind: CoffeeMenu) {
        self.kind = kind
    }
}
```

#### CoffeeMenu
``` swift
enum CoffeeMenu {
    case americano
    case latte
    
    var price: Int {
        switch self {
        case .americano:
            return 3000
        case .latte:
            return 4000
        }
    }
}
```

#### CafeManager
``` swift
final class CafeManager: Person {
    override init(name: String, money: Int) {
        super.init(name: name, money: money)
    }
    
    convenience init(name: String) {
        self.init(name: name, money: 0)
    }
    
    func brew(_ menu: CoffeeMenu) -> Coffee {
        let coffee = Coffee(kind: menu)
        coffee.amount += 1
        
        print("\(coffee.kind) 나왔습니다.")
        
        return coffee
    }
}
```

#### CoffeeShop
``` swift
final class CoffeeShop {
    let manager: CafeManager
    
    init(manager: CafeManager) {
        self.manager = manager
    }
    
    func order(_ menu: CoffeeMenu) -> Coffee {
        return manager.brew(menu)
    }
}
```

#### main: 코드 실행
``` swift
var isOrdering: Bool = true

func setPerson() {
    print("당신의 이름은 무엇인가요? : ", terminator: "")
    guard let name = readLine() else { return }
    
    let person = Person(name: name, money: 5000)
    let shop = CoffeeShop(manager: CafeManager(name: "매니저"))
    
    selectCoffee(from: person, at: shop)
}

func selectCoffee(from person: Person, at shop: CoffeeShop) {
    var isSelecting: Bool = true
    
    while isSelecting {
        print("\(person.name)님 무엇을 주문할까요?")
        print("1. 아메리카노 2. 라떼  3. 종료")
        
        guard let choice = readLine() else { return }
        
        isSelecting = buyCoffee(for: choice, from: person, at: shop)
    }
}

func buyCoffee(for choice: String, from person: Person, at shop: CoffeeShop) -> Bool {
    switch choice {
    case "1":
        person.buy(.americano, at: shop)
    case "2":
        person.buy(.latte, at: shop)
    case "3":
        print("주문을 종료합니다.")
        return false
    default:
        print("없는 메뉴입니다. 다시 입력해주세요.")
    }
    
    return true
}

setPerson()
```

---
### 🔎 참고문서
[넥스트리소프트 UML](https://www.nextree.co.kr/p6753/)