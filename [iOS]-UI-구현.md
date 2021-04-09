### iOS part
`👨🏻‍💻 Aiden` `👩🏻‍💻 Lollo`

## Rules
1. `StoryBoard` or `Code` -> `StoryBoard`
2. View의 효율적인 재사용을 위해 `xib`를 적극 활용한다.
3. `AutoLayout`을 사용한다.
4. UI 관련 작은 부분이라도 수정 내용 및 구현 내용을 서로에게 공유한다.


## Main UI
by `👨🏻‍💻 Aiden` `👩🏻‍💻 Lollo`

목표: 메인 화면을 구성한다.

구성 요소: `app title label`, `side menu button`, `to-do list table view` (x3)

### to-do list table view

- container view를 활용하여 table view 구성.
- 상단 view는 개별 view로 분리하여 to-do title label, badge view(+badge label), add card button 포함.

## Modals
by `👩🏻‍💻 Lollo`

목표: 메인 화면에서 필요한 모달을 띄운다.

구성 요소: `add card modal`, `side menu modal`, `slide animation`

### Add Card
- xib로 modal view 구성하여 카드 수정 시에도 활용할 수 있도록 함.
- form sheet style 활용하여 원하는 크기로 modal 생성.
```swift
//메인 스크린의 add card button에 포함되는 코드
let addToDoVC = AddToDoViewController(nibName: "AddToDoViewController", bundle: .none)
addToDoVC.modalPresentationStyle = .formSheet //formSheet presentation style로 사이즈 반영
addToDoVC.preferredContentSize = CGSize(width: 400, height: 175) //원하는 사이즈 설정
self.present(addToDoVC, animated: true, completion: nil)
```

### Side Menu
- xib로 modal view 생성.
- custom animation 및 위치, 크기 조정 위해 `UIViewControllerTransitioningDelegate`와 `UIViewControllerAnimatedTransitioning` 활용.
- translation을 이용하여 view의 위치를 조정하는 애니메이션 구현.
```swift
UIView.animate(withDuration: transitionDuration(using: transitionContext),
                       delay: 0, usingSpringWithDamping: 0.7,
                       initialSpringVelocity: 0, options: .curveEaseIn) {
     view.transform = CGAffineTransform(translationX: x, y: 0) //x는 side menu의 너비와 같은 값
} completion: { (_) in
     transitionContext.completeTransition(true)
}
```

현재 화면 (4월 9일 14시)

![0409](https://user-images.githubusercontent.com/72188416/114130444-8d704f00-993b-11eb-8156-ef18018a47aa.gif)

