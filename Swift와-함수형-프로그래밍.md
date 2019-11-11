_*이 포스트는 이 [링크](https://academy.realm.io/kr/posts/tryswift-rob-napier-swift-legacy-functional-programming/)를 바탕으로 쓰여졌습니다._

스위프트를 함수형 프로그래밍에 맞게 사용하려면, 아래의 조언을 따르세요.

## Break it down, build it up
조금 더 구체적으로 설명하면,

1. 복잡한 것을 작고 간단한 것으로 분리합니다. (Break apart Complicated things into simpler things)
2. 간단해진 것에서 일반적인 패턴을 찾아냅니다. (Look for generic patterns in the simple things)
3. 일관된 규칙을 적용하여, 간단한 것들을 결합해 복잡한 것을 만듭니다. (Lift and compose simple things to make complete ones) 


예시를 통해 적용해 봅시다.
```swift
class Person {
    var name: String
    init(name: String){
        self.name = name
    }

    func isValid() -> Bool {
        return true // or false
    }
}

//step 1
var persons: [Person] = []
var names: [String] = [...]

for name in names {
    let person = Person(name: name)
    if person.isValid() {
        persons.append(person)
    }
}
```
for loop는 어떤 일을 하고 있나요? names 배열을 돌면서, 순서에 해당하는 이름으로 person객체를 만들고, 그 객체가 유효한지 판단하여, 유효하다면 persons배열에 넣어줍니다. 

위와 같이 프로그래밍해도 프로그램은 무리없이 돌아갑니다. 함수형 프로그래밍을 하고 싶다면, "Break it down, build it up"을 적용해봅시다.
먼저, 복잡한 동작을 간단한 동작들로 분리합니다.
```swift
//step 2
var possiblePersons: [Person] = []
for name in names {
    let person = Person(name: name)
    possiblePersons.append(person)
}

var person2: [Person] = []
for person in  possiblePersons {
    if person.isValid() {
        person2.append(person)
    }
}
```
순서에 해당하는 이름으로 person객체를 만들고, 그 객체가 유효한지 판단하여, 유효하다면 persons배열에 넣어 주는 동작을 순서에 해당하는 이름으로 person객체를 만드는 동작과 / 그 객체가 유효한지 판단하여, 유효하다면 persons배열에 넣어주는 동작으로 분리합니다.

다음으로, 분리된 동작에 일반적인 패턴이 있는지 살펴봅시다.
'순서에 해당하는 이름으로 person객체를 만드는 동작'은 swift의 map함수가 일반적으로 하는 일입니다. '판단' 혹은 필터링은 swift의 filter함수가 일반적으로 하는 일입니다. 
```swift
//step 3
let possiblePersons2 = names.map(Person.init)
let person3 = possiblePersons2.filter{$0.isValid()}

//step4
let people = names.map(Person.init).filter{$0.isValid()}
따라서 분리된 동작에 step3처럼 일반적인 패턴을 적용합니다. 변수를 줄이고 싶다면 step4처럼 한 줄에 작성할 수 있습니다. (일반적인 패턴은 http://swiftdoc.org/에서 더 찾아볼 수 있습니다.)
```
위 모든 코드 블럭의 의도는 같습니다. 그러나 구현의 방점이 다릅니다. step1은 '어떻게 만드냐, 하느냐'에 중점을 두었다면, step4는 '객체의 결과가 무엇이냐'에 더 신경씁니다. 

step1의 코드는 우리에게 자신이 무엇을 하는지 말합니다. for loop를 돌면서, 순서에 해당하는 이름으로 person을 만들고, 그 객체가 유효하다면 persons배열에 넣습니다....... step4의 코드는 우리에게 people이 무엇인지 말합니다. people은 names으로 맵핑한 person 중 첫 value가 유효한 것입니다.

지금까지 '어떻게 만드냐'를 신경쓰며 코딩을 했다면, "Break it down, build it up"를 적용한 함수형 프로그래밍을 따른다면 '결과가 무엇이냐'를 더 잘 보여줄 수 있습니다.


스위프트의 함수형 프로그래밍에 대해 조금 더 알아봅시다.
누군가는 스위프트는 함수형 언어가 아니라고 말합니다. 스위프트는 함수형 프로그래밍이 가능한 언어일 뿐이죠.

대분분의 함수형 언어의 composition 기본 유닛은 함수입니다. 
```haskell
// 대표적인 함수형 언어인 하스켈 예제
// foldr함수와 +함수를 결합하고 초기값으로 0을 갖는 함수sum
let sum = foldr (+) 0
sum [1..10]
```
### 스위프트의 composition 기본 유닛은 타입과 문맥입니다.
composition의 기본 유닛이 되는 스위프트의 타입은 AND TYPE(product type)과 OR TYPE(sum type)이 있습니다.

타입에 문맥을 추가할 수도 있습니다. 가장 대표적인 것이 optional입니다. optional을 통해 'type이 존재하는가? 아닌가?'라는 문맥을 추가할 수 있습니다.

예시를 통해  스위프트의 composition에 대해 구체적으로 알아봅시다.
```swift
func login(username: String, password: String, completion: (String?, Error?) -> Void) {
	//do something
}


login(username: "Bob", password: "1234") {
	(token, error) in 
	if let token = token {
		//success
	} else if let error = error {
		//failure	
	}
}
```
로그인 여부를 결정하는 함수 입니다. 사용자가 username과 password를 입력하면, 성공적인 String을 처리하거나 Error를 처리합니다.


username과  password는 로그인을 위해 필요한 하나의 정보세트 입니다. AND TYPE(product type)인 struct로 규칙을 만듭니다. 또한, 로그인 성공시 생성되는 String은 서버로부터 받은 값이며, 로그인 과정 중 변경되지 않습니다. Token이라는 이름을 가지는 struct로 만들어 문맥을 추가합니다.

```swift
struct Credential{
	// Credential을 생성하려면, username과 password 모두 필요하다.
	var username: String
	var password: String
}


struct Token{
	// 로그인 중 서버로부터 받은 string인 token은 로그인 과정 중 변경되지 않는다.
	let string: String
}
```

코드 상에서 로그인 과정에 타입과 문맥이 생겼습니다. 이를 사용해 봅시다.
```swift
func login(credential:Credential, completion: (Token?, Error?) -> Void){
	//do something
}


let anneCredential = Credential(username: "Anne", password: "1234")
login(credential: anneCredential){
	(token, error) in 
	if let token = token {
		//success	
	} else if let error = error {
		//failure
	}
}
```
Credential, Token, Error를 Compose하여, 로그인 과정을 처리합니다.



한 걸음 더 나아가 봅시다. login함수의 completion을 주목해주세요. 성공적인 String인 Token을 처리하거나 Error를 처리합니다. 두가지 일 중 하나를 하는 것이지요.

그러나 위와 같이 (Token?, Error?)로 소스를 작성한다면, 우리는 논리적으로 4가지 경우를 처리해야 합니다. Token과 Error가 모두 있는 경우, Token과 Error중 하나만 있는 경우, Token과 Error가 모두 없는 경우.

방금 우리가 사용한 타입은 Tuple입니다. Tuple은 anonymous struct로, 이 또한 AND TYPE(product type)입니다. 이 상황과 문맥에 더 잘 어울리는 타입은 Enum입니다. Enum은 OR TYPE(sum type)입니다.  이제 로그인 결과로 성공인 Token이나 실패인 Error가 처리된다고 작성해봅시다.
```swift
enum Result<Value>{
    case success(Value)
    case failure(Error)
}

func login(credential: Credential, completion: (Result<Token>) -> Void){
	//do something
}


login(credential: credential) {
    result in
    switch result {
    case .success(let token): break //success
    case .failure(let error): break //failure
    }
}
```
로그인 과정을 처리하는 login함수가 step1보다 더 구조적(Strunctural)입니다. step1의 로그인은 username과 password를 받아 token과 error를 처리한다면, step3의 로그인은 credential을 받아 result를 처리합니다.

스위프트가 함수형 언어가 아니라, 함수형 프로그래밍이 가능한 언어인 이유는 함수적 계산이 필요한 데이터 처리보다 타입과 문맥이 중요한 서비스 분야에서 사용하기 편하게 하기 위함이 아닐까요. 그러나 타입과 문맥,  "Break it down, build it up"까지 잘 고려한다면, 서비스 구현부터 데이터 처리까지 효율적으로 할 수 있는 언어임에 틀림없어 보입니다.


