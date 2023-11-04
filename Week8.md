## 🤦🏻‍♂️실험목표
- TableView를 생성할 수 있다.
- TableView의 Section과 Row의 개념을 이해하고, 원하는 정보를 Cell에 표현할 수 있다.

## 🤦🏻‍♂️실험 1: tableView와 CustomCell 만들기

> CustomTableViewCell.swift

```swift
import UIKit

class CustomTableViewCell: UITableViewCell {
    @IBOutlet weak var testImage: UIImageView!
    @IBOutlet weak var testLabel: UILabel!  
}
```

> ViewController.swift

```swift
class ViewController: UIViewController {
    enum FoodType: String, CaseIterable {
        case American
        case Chinese
        case Korean
        case Japanese
    }

    struct Food {
        let name: String
        var price: Int
    }
    
    var menu: [FoodType: [Food]] = [
        .American: [
            Food(name: "햄버거", price: 5000),
            Food(name: "피자", price: 18000),
            Food(name: "아메리카노", price: 41000)
        ],
        .Chinese: [
            Food(name: "탕수육", price: 18000)
        ],
        .Korean: [
            Food(name: "비빔밥", price: 8000),
            Food(name: "돼지갈비", price: 20000)
        ],
        .Japanese: [
            Food(name: "스시", price: 20000),
            Food(name: "스윙스(돈까스)", price: 5000)
        ]
    ]
    
    override func viewDidLoad() {
        super.viewDidLoad()
    }
}
```

> UITableViewDataSource 채택

```swift
// 섹션의 수
func numberOfSections(in tableView: UITableView) -> Int {
   return FoodType.allCases.count
}

// 섹션안의 행의 수
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
   guard let count = menu[FoodType.allCases[section]]?.count else {
       return 0
   }
        
   return count
}

// 셀의 정보
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
   guard var cell = tableView.dequeueReusableCell(withIdentifier: "CustomTableViewCell", for: indexPath) as? CustomTableViewCell else {
      return UITableViewCell()
   }
        
        
   cell.testImage.image = UIImage(systemName: "circle")
   guard let menuName = menu[FoodType.allCases[indexPath.section]]?[indexPath.row].name else {
      return UITableViewCell()
   }
   cell.testLabel.text = menuName
        
   return cell
}

// 섹션의 타이틀 지정
func tableView(_ tableView: UITableView, titleForHeaderInSection section: Int) -> String? {
   return FoodType.allCases[section].rawValue
}
```

> UITableViewDelegate 채택

```swift
// 행을 클릭했을 때 메뉴의 대한 가격을 얼럿으로 표시
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    guard let menuName = menu[FoodType.allCases[indexPath.section]]?[indexPath.row].name else {
        return
    }
    guard let menuPrice = menu[FoodType.allCases[indexPath.section]]?[indexPath.row].price else {
        return
    }
    
    let alert = UIAlertController(title: menuName, message: "가격 : \(menuPrice)", preferredStyle: .alert)
    alert.addAction(UIAlertAction(title: "OK", style: .default, handler: nil))
    
    present(alert, animated: true, completion: nil)
    tableView.deselectRow(at: indexPath, animated: false)
}
```

## 실행화면

![토요스터디](https://github.com/jyubong/Study10-A/assets/124643367/a1d77b70-3aa5-43dc-b99d-15d211013698)