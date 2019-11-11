## iOS13 New Design과 특징
#### Design System이란
- “Design System" basically just means a set of parts like colors, fonts, and glyphs that work together in a logical and consistent manner. A rational and consistent design system helps people to learn and use apps with ease. By integrating with the iOS design system, your app will feel more familiar to people and be more understandable. 
- 디자인 시스템은 논리적이고 일관된 방식으로 함께 작동하는 색상, 글꼴 및 글리프와 같은 부품 세트이다. 합리적이고 일관된 디자인 시스템은 사람들이 쉽게 앱을 배우고 사용할 수 있도록 도와준다. iOS 디자인 시스템에 통합함으로써, 개별 앱은 사용자에게 더 친숙해지고, 더 이해하기 쉬어질 것이다. 

### New Design in iOS13
iOS13은 미묘하지만 중요한 아래 세가지 디자인 변화가 있습니다.
* Dark Mode
* Modal Presentation
* Contextual Menus

이 디자인 변화는 아래의 애플 디자인팀 목표를 위한 것입니다.
* iOS라고 인식할 수 있는, iOS의 직관성과 친숙함
* 플랫폼 구분 없는 통일성
* 명확한 정보 구조
* 심플
* accessiblity

세가지 중 다크모드에 대해 더 알아봅니다.

## Design Sets for Dark Mode

### Color

#### Semantic Color
- Semantic Color란 색상값이 무엇인지 보다, 색상의 목적이 무엇인지를 담는 요소입니다. 실제 나타나는 색상에 메이지 않습니다. 라이트 모드와 다크모드를 위해 두가지 색상리스트를 사용하는 대신, Semantic Color Palette 하나만 적용하면 라이트 모드와 다크모드에 자동으로 적용됩니다.
    - iOS13은 Semantic Color Palette를 제공합니다.
- Semantic Color Palette은 네가지 값인 primary, secondary, tertiary, quaternary value를 가지고 있습니다. 이 값들은 정보 구조와 짝을 이룹니다.
    - ![d1](https://user-images.githubusercontent.com/7741862/68570069-19f6b380-04a3-11ea-952c-542e5f30ba38.png)
    - primary value는 가장 눈에 띄는 정보에 사용합니다. 기본 백그라운드 또한 primary value기준으로 작동합니다. 라이트 모드는 완전한 흰색, 다크 모드는 완전한 검은색을 백그라운드로 사용합니다. 테이블 그룹뷰 또한 같은 방식으로 백그라운드 셋트를 가지고 있습니다.
    - 위와 같은 시스템은 정보 구조를 계층적으로 설계하게 합니다. 
- 색상 값 리스트와 Semantic Colors의 비교
    - <img width="600" src="https://user-images.githubusercontent.com/7741862/68570114-3abf0900-04a3-11ea-8bd9-262e58a3b303.jpeg">
    - <img width="600" src="https://user-images.githubusercontent.com/7741862/68570116-3c88cc80-04a3-11ea-9f98-b4a4e3d665fe.jpeg">

#### Fill & Separator & System Grays Color
- iOS13의 새로운 Color Palette는 새로운 요소인 Fill Color와 Separator Color를 가지고 있습니다.
    - <img width="600" src="https://user-images.githubusercontent.com/7741862/68570242-7f4aa480-04a3-11ea-81a9-fa7f1b38d971.jpeg">

#### Tint Color
- Tint Color는 모든 모드에서 높은 색상대비를 보여야 합니다.
    - <img width="600" src="https://user-images.githubusercontent.com/7741862/68570320-be78f580-04a3-11ea-8bf3-d9500444c9a0.jpeg">
- Tint Color의 중요한 점은 모드에 관계 없이, 뚜렷한 값을 가지어 accessibility와 usability를 보장해야 한다는 것입니다. 이 과정에서 비슷한 맥락만 유지한다면, TintColor는 모드마다 다른 값을 가질 수 있습니다.
- 색상대비 비율은 4.5이상이어야 합니다. 

#### Two Interface: base & elevated
- 하나의 모드는 각각 두개의 세트 인터페이스를 가질 수 있습니다. base와 elevated interface입니다. 이는 하나의 모드 안에서 여러 앱이 레이어 되었을 때 시각적으로 분리해주기 위함입니다. 
- 앱 인스턴스의 레이어가 뒷쪽에 있거나 백그라운드 모드일 땐 base interface를 사용하고, 앱 인스턴스의 레이어가 더 위쪽에 있거다 포어그라운드 모드일 땐 elevated interface를 사용합니다.
- 색상 모드를 정의할 때, base interface와 elevated interface를 모두 고려해야 합니다.
    - <img width="600" src="https://user-images.githubusercontent.com/7741862/68570398-f4b67500-04a3-11ea-9367-9da87e1fa9df.jpeg"><img width="600" src="https://user-images.githubusercontent.com/7741862/68570399-f4b67500-04a3-11ea-86c8-c53114e98d5b.jpeg">


### Materials
- iOS13에서 개선된 materials은 반투명효과를 제공하기 때문에 깊이감을 구현할 수 있습니다. materials은 포어그라운드 콘텐트를 방해하지 않고, 백그라운드 콘텐츠에 대한 힌트를 제공할 수 있습니다. 
- 시스템 materials은 Thick, Regular(default), Thin, Ultra-thin 네가지 종류입니다. 어떤 종류의 Materials을 선택해야 하는 지는 앱의 콘텐츠에 달려있습니다.
    - <img width="600" src="https://user-images.githubusercontent.com/7741862/68570519-419a4b80-04a4-11ea-9285-b0f567d85065.jpeg"><img width="600" src="https://user-images.githubusercontent.com/7741862/68570520-419a4b80-04a4-11ea-8e89-1111de69ab90.jpeg">
- 시스템 materials을 사용하면 모든 컨텍스트에서 자연스럽게 노출되며, 시스템의 라이트모드와 다크모드를 자동적으로 적용합니다. 더 자세히 설명하면, 라이트/다크 materials은 labels, fills, separator colors의 vibrancy값 세트입니다. Vibrancy는 애플플랫폼에서 사용되는 visual affect입니다. materials를 사용한다면 단색보다 vibrancy를 권장합니다.
    - <img width="600" src="https://user-images.githubusercontent.com/7741862/68570667-8f16b880-04a4-11ea-9a9e-6d11149107d8.png"><img width="600" src="https://user-images.githubusercontent.com/7741862/68570639-7b6b5200-04a4-11ea-955e-85b2d64253e7.jpeg">

### Controls and Bars 
#### Controls
- <img width="600" src="https://user-images.githubusercontent.com/7741862/68570762-b9687600-04a4-11ea-852c-4c56ac947ba5.jpeg">
- Controls는 스페이스나 color같은 시각적 특정들이 내부적 consistency에 맞게 변화되었습니다.
- Controls는 semantic color로 그려지기 때문에 라이트모드와 다크모드에 우아하게 어울립니다.
- 커스텀 Controls를 만들어야 한다면, system palette사용을 권장합니다.

#### Bars
- 네비게이션바는 완전히 투명해졌습니다. 네비게이션 빅타이틀은 배경과 쉐도우 없이 그려집니다. 이는 타이틀이 콘텐츠에 더 seamless하게 보이게 합니다. 또한 위로 스크롤하면, 타이틀의 백그라운드와 쉐도우는 네비게이션으로 fade in 후 다시 보입니다. 
- 아이템이 빽빽한 네비게이션을 써야 한다면, SF Symbols로 아이템을 만들길 권장합니다.

#### SF Symbols
- San Francisco 시스템 폰트의 특성을 가진 1500여개의 심볼로 모든 애플 플랫폼에서 사용가능합니다.
- Vector 데이터로 사이즈에 상관없이, 라이트/다크 모드에서 깔끔하게 노출됩니다. 또한 텍스트를 align에 맞게 inline할 수 있습니다.
- SF폰트 처럼 9가지 weight를 제공합니다. 
- 커스텀 심볼은 SVG포맷으로 추가할 수 있습니다.

###### 참조
- [Apple.HIG.darkMode](https://developer.apple.com/design/human-interface-guidelines/ios/visual-design/dark-mode)
- [Apple.HIG.materials](https://developer.apple.com/design/human-interface-guidelines/ios/visual-design/materials)
- [Apple.Supporting Dark Mode in Your Interface](https://developer.apple.com/documentation/appkit/supporting_dark_mode_in_your_interface)
- [Apple.Choosing a Specific Interface Style for Your iOS App](https://developer.apple.com/documentation/appkit/supporting_dark_mode_in_your_interface/choosing_a_specific_interface_style_for_your_ios_app)