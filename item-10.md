#scoped enum을 쓰자

C++ 98의 enum은 범위 제한이 없다. 한 마디로 말해 아래와 같은 상황이 벌어진다는 것이다.

```C++
enum Color { BLACK, WHITE, RED };

auto WHITE = false; // WHITE가 이미 선언되었다!
```

분명 WHITE는 Color라는 enum 내부의 값 중 하나임에도 불구하고 C++98의 enum은 범위에 제한이 없어 모든 이름 공간에서 선언이 되어버린다. 그래서 C++ 11에서는 scoped enum을 지원한다.

```C++
enum class Color { BLACK, WHITE, RED};

auto WHITE = false; //가능함

Color c = WHITE; // 불가능!
Color c = Color::WHITE; // 가능. 범위를 명시해줘야함.
auto d = Color::WITHE; // 이것도 가능.
```

## 장점들

 일단 전역 이름 공간에 선언되어 버린다는 기존 enum과는 달리 scope가 제한되어 이름 공간을 덜 더럽히게 된다는 장점은 위에서 설명했으니 생략.

### 타입 체킹이 엄격하다

기존의 enum(unscoped enum)은 정수 계통 타입과 암시적으로 변환이 된다.

```C++
enum Color { BLACK, WHITE, RED };

std::vector<std::size_t>
  primeFactors(std::size_t x);

Color c = RED; 

if ( c < 14.5 ) // 색깔과 실수를 비교??
{
    auto factors = primeFactors(c); //색깔의 prime factor를 계산??
}
```

 unscoped enum은 이런 암시적 변환 때문에 논리적으로 말이 안되는 구문들이 허용된다는 문제점이 있다. 반면에 scoped enum은 타입 체킹이 엄격해서 이런식의 암시적 변환을 허용하지 않는다.

```C++
enum class Color { BLACK, WHITE, RED };

Color c = Color::RED;

if ( c < 14.5 )  // error 발생!
{
    auto factors = primeFactors(c); // error 발생!
}
```

그래서 scoped enum을 쓸 때 이런 류의 변환을 하고 싶다면 static_cast를 써서 명시적으로 캐스팅을 해 줘야 한다.

```C++

if( static_cast<double>(c) < 14.5 )
{
    auto factors = primeFactors(static_cast<std::size_t>(c));
}
```

 얼핏 생각하면 괜히 까다로워지는 것 같지만 타입 체킹이 엄격할 수록 프로그램의 잠재적인 논리적 오류들을 컴파일 타임에 좀 더 많이 잡아낼 수 있게 되기 때문에 분명한 장점이라고 할 수 있다.

###전방 선언 가능

 scoped enum은 전방 선언이 가능하다! C++ 특유의 굉장히 느린 컴파일 속도에 골머리를 썩여 본 적 있는 사람들이라면 전방 선언이 갖는 메리트에 대해 아주 잘 알고 있을 것이다.

```C++
enum Color; //전방선언 불가!

enum class Color; // 전방선언 가능!
```

사실 C++11에서는 unscoped enum도 전방 선언이 가능하다. 다만 unscoped enum은 약간의 추가적인 작업이 필요하다. 