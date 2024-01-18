# 💪🏿 Naming 

## 1-1. Class
> 클래스 네이밍은 UpperCamelCase를 사용해주세요

``` 
final class MainView: UIView {
  // ...
}
``` 

## 1-2. 변수 및 상수
> 변수와 상수의 네이밍은 lowerCamelCase를 사용해주세요

``` 
let nameList: [String] = []
``` 

## 1-3. 함수
> 함수 네이밍에 대한 규칙이 명확하게 정의되어 있습니다. Action 함수의 이름도 명확하게 지정되어 있습니다.

``` 
func backButtonDidTap() {
  // ...
}
``` 

## 1-4. 열거형
> Enum 네이밍과 각 case의 네이밍에 대한 규칙이 잘 지켜지고 있습니다.

``` 
enum Result {
  case success
  case failure
}
``` 

## 1-5. 프로토콜
> 프로토콜 네이밍 규칙이 잘 따라지고 있습니다.

``` 
protocol PickerDelegate {
  // ...
}
``` 

## 1-6. 기타 네이밍
> 함수 작성 순서와 각 함수의 역할이 명확하게 정의되어 있습니다.

# 🏛️ 코드 레이아웃

## 2-1. Protocol 사용 시
> Extension을 사용하여 프로토콜을 분리하는 접근은 좋습니다.

``` 
extension MainViewController: UITableViewDataSource {
  // ...
}
``` 

``` 
extension MainViewController: UITableViewDelegate {
  // ...
}
``` 

## 2-2. 임포트
> 모듈 임포트 순서와 빈 줄로 구분하는 방법이 깔끔합니다.

``` 
import UIKit

import RxSwift
import RxCocoa

import then
import snpkit

// 그외의 의전성 모듈
``` 

## 2-3. 생명주기(Life Cycle)
> 생명주기 메서드는 순서대로 작성되어 있습니다.

``` 
class MovieRatingViewController: UITableViewController {
  // ...
}
``` 

## 2-4. 줄바꿈
> 코드가 최대 길이를 초과할 때의 줄바꿈과 들여쓰기에 대한 가이드라인이 명확합니다.

## 2-5. self
> self 사용을 지양하라는 규칙이 있습니다. 이는 가독성을 향상시키는 좋은 습관입니다.

## 2-6. 주석
> 주석을 최대한 작성하지 않도록 하는 규칙이 명확하게 정의되어 있습니다. 주석은 필요할 때에만 사용하는 것이 좋습니다.

# 기타

## 3-1. 프로그래밍 권장사항
> 초기화와 함께 변수를 정의하는 것은 좋은 습관입니다.

``` 
let label = UILabel().then {
  $0.textAlignment = .center
  $0.textColor = .black
  $0.text = "Hello, World!"
}
``` 
Literal을 관리하는 방식도 효과적입니다.

``` 
enum ImageLiterals {
    enum NavigationBar {
        static var icArrowLeft: UIImage { .load(named: "ic_back")}
    }
}
``` 

마지막으로, 상속되지 않는 클래스는 final로 선언하고, 변수는 private으로 선언하는 등의 권장합니다.

위와 같이 하면 우리도 아마 좋은 개발자의 길을 걷고 있는 것이 아닐까? 🏃