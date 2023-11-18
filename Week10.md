## 👨‍🔬 실험 1: 기능을 위해 필요한 Protocol 타입을 설계하기
```swift
typealias WattPerHour = Int
typealias Watt = Int

protocol Chargeable {
    var maximumWattPerHour: WattPerHour { get }
    
    func convert(chargeableWattPerHour: WattPerHour) -> WattPerHour
}
```

## 👨‍🔬 실험 2: Branch를 나누어 구현한 뒤 합치기
#### Charger
```swift
struct Charger: Chargeable{
    let maximumWattPerHour: WattPerHour
    
    func convert(chargeableWattPerHour: WattPerHour) -> WattPerHour {
        if maximumWattPerHour > chargeableWattPerHour {
            return chargeableWattPerHour
        } else {
            return maximumWattPerHour
        }
    }
}
```

#### MacBook
```swift
struct MacBook{
    var allowableWattPerHour: WattPerHour
    var maxBattertyCapacity: WattPerHour = 100
    var currentBatteryCapacity: WattPerHour
    
    mutating func chargeBattery(charger: Chargeable) {
        var time = 0
        let chargeAmountPerSession = charger.convert(chargeableWattPerHour: allowableWattPerHour)
        
        while currentBatteryCapacity < maxBattertyCapacity {
            currentBatteryCapacity += chargeAmountPerSession
            time += 1
            print("current = \(currentBatteryCapacity)")
        }
        
        currentBatteryCapacity = maxBattertyCapacity
        
        print("총 충전시간 : \(time)")
    }
}
```
#### main
```swift
let appleWatchCharger = Charger(maximumWattPerHour: 5)
let iPhoneCharger = Charger(maximumWattPerHour: 18)
let iPadCharger = Charger(maximumWattPerHour: 30)
let macBookCharger = Charger(maximumWattPerHour: 96)
let macBookFasterCharger = Charger(maximumWattPerHour: 106)

var macBook = MacBook(allowableWattPerHour: 50, currentBatteryCapacity: 20)
//macBook.chargeBattery(charger: appleWatchCharger)
macBook.chargeBattery(charger: macBookCharger)
```

## 👨‍🔬 실험 3: Protocol을 통해 가방에 넣기
#### protocol Portable
```swift
protocol Portable {}

struct Bag {
    private var items: [Portable] = []
    
    mutating func put(item: Portable) {
        items.append(item)
    }
}
```
```swift
struct Charger: Chargeable, Portable { }
struct MacBook: Portable { }
```
#### main
```swift
var handBag = Bag()
handBag.put(item: macBook)
handBag.put(item: macBookCharger)
```