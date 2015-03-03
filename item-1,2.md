
# Item 1,2

## parameter와 argument의 차이

parameter(매개 변수)는 함수의 선언에 쓰이는 형식인수를 지칭하는 말이고, argument(인자)는 함수를 호출할 때 실질적으로 들어가는 실인수를 지칭하는 말이다.

예시 코드

```C++
void f(int a, int b); //a와 b는 parameter이다.

int main()
{
    int k = 5;

    f(k,3); //여기서 실제 함수 호출에 들어간 k와 3은 argument이다.
}

```

## lvalue, rvalue

C++에서 lvalue와 rvalue의 의미는 다음과 같다.

 - lvaue : 일반적으로 할당될 수 있는 값을 의미한다. 해당 식이 끝나고 나서도 계속 남는 값이며, 주소를 가진다.
 - rvalue : 일반적으로 할당될 수 없는 값을 의미한다. 식이 끝나면 사라지는 일시적인 값이며, 주소를 가지지 않는다.

```C++
int a,b;
std::string x;
double c = a;
```
위의 a,b,c,x와 같이 일반적으로 메모리 공간을 가지고 주소를 참조할 수 있는 변수들은 모두 lvalue이다. 반대로 ```1,2,'a'``` 등과 같이 주소를 참조할 수 없는 리터럴(literal) 상수들은 당연히 rvalue이다.

```C++
++i;
i++;
```

위의 예에서 ++i는 lvalue지만 i++은 rvalue이다. ++i는 값을 증가한 후 값을 증가시킨 객체 자체를 리턴하지만, i++은 값을 증가시키기 전 상태를 임시로 저장한 객체를 리턴하기 때문이다.

lvalue, rvalue 모두 const 형식 지정자를 가질 수 있다.

```C++

int a();
const int b();

int c = 5; //lvalue.
const int c = 3; // const lvalue. 값을 수정할 수 없지만 lvalue다.

a(); //rvalue.
b(); //const rvalue. 
c(); //lvalue
```

## reference

reference(참조)는 개체의 또다른 이름이라고 볼 수 있다. 내부적으로 해당 개체의 주소를 보유하지만 동작할 때는 해당 개체 그 자체처럼 동작한다. reference에는 lvalue reference와 rvalue reference가 있다.

### lvalue reference

lvalue reference의 기본적인 사용 형태는 다음과 같다.

```C++
(type name)& (identifier) = (lvalue expression);
```

즉 lvalue reference는 lvalue만 참조할 수 있으며 rvalue는 참조할 수 없다. 단, const lvalue reference는 rvalue도 참조할 수 있다. 예시 코드를 통해 살펴보자.

```C++
int a = 3;
int& b = a; // a는 lvalue이므로 적법한 문장
int& c = 3; // 3은 rvalue이므로 compile error가 발생한다.
const int& d = 3; //d는 const lvalue reference이므로 rvalue도 참조할 수 있다.
```

lvalue reference는 어떤 lvalue 개체에 대한 별명이라고 볼 수 있으므로, lvalue reference 변수 역시 마찬가지로 lvalue이다.

```c++
int& a();
const int& b();
int* c();
const int* d();

a(); //lvalue
b(); //const lvalue
c(); //rvalue.
*(c()); //lvalue. 주소값 자체는 rvalue지만, 그에 대한 역참조 연산(*)을 한 결과는 lvalue이다.
*(d()); //const lvalue.
``` 

### rvalue reference

C++ 11부터 추가된 문법이다. rvalue reference의 기본적인 형태는 다음과 같다.

```C++
(type name)&& (identifier) = (rvalue expression);
```

rvalue reference를 이용하면 rvalue의 값을 참조하여 해당 값의 생명 주기를 늘일 수 있다. 즉 식이 끝나면 사라지는 값인 rvalue를 참조해서 해당 값을 그 식이 끝난 다음에도 유지하여 참조할 수 있게 만들어준다. 예시 코드를 살펴보자.

```C++
int sum(int a, int b)
{
    return a + b;
}

sum(3,4); //이 함수의 리턴값 자체는 rvalue이므로 이 식이 끝나는 순간 사라진다.
int&& val = sum(3,4);

//식이 끝난 다음에도 해당 값을 유지하여 참조할 수 있게 된다. 
std::cout << val << std::endl;
```

이런식으로 rvalue reference에 의해 유지되는 값을 xvalue ( "eXpiring" value - 다 죽어가는 값 )라고 부른다. rvalue reference에 의해 유지되어 이름이 있는 이런 변수는 lvalue(glvalue)로 취급된다. 즉, 주소를 취할 수 있다.

```C++
int&& val = sum(3,4);
int* pVal = &val;

std::cout << *pVal << std::endl; //7 출력.
```

당장 이런 예제만 봐서는 rvalue reference의 필요성을 느끼기 힘들다. rvalue reference의 필요성은 move semantics에서 뚜렷하게 드러난다.

### value 체계 정리

C++ 11 표준(ISO/IEC 14882:2011)에서 분류한 표현식(expression)의 종류는 다음과 같다.

![screenshot](https://github.com/jwvg0425/ModernCppStudy/blob/master/category.png)

 - lvalue : 역사적 이유에서 대입문의 왼쪽 편에 나타날 수 있는 값이기 때문에 lvalue라고 불렸다. lvalue는 함수 또는 객체를 가리킨다.
    * 예시 : 어떤 E가 포인터 타입의 표현식이라고 할 때, *E(E에 대한 역참조)는 E가 가리키고 있는 객체 또는 함수를 나타내는 lvalue 표현식이다.

 - xvalue : xvalue는 생명 주기가 거의 끝나가는 객체를 가리킨다. xvalue는 rvalue reference를 포함하는 표현식의 결과이다. 
    * 예시 : rvalue reference를 리턴하는 함수의 리턴값은 xvalue이다.
 - glvalue ( generalized lvalue ) : lvalue 또는 xvalue.
 - rvalue : rvalue는 xvalue, 임시 객체(temporary object), 또는 그 객체의 서브오브젝트(subobject), 혹은 객체와 연관되지 않은 값을 말한다.
 - prvalue (pure rvalue) : xvalue가 아닌 rvalue를 말한다.
   * 예시 : reference가 아닌 리턴 값을 가진 함수의 리턴 값은 prvalue이다. 또 리터럴 변수(1,2, 'a' 등) 역시 prvalue이다.

 
## move semantics

이동(move)은 복사와는 달리 해당 객체의 내용이 말 그대로 다른 객체로 그대로 이동되는 것을 말한다. 내용을 복사하는 게 아니라 이동하는 것이기 때문에 속도가 빠르며, 원본 객체의 정보는 모두 사라진다. 

클래스 객체는 두 가지 방법으로 복사되거나(copied) 이동될(moved) 수 있다. 하나는 함수 호출 시의 인자 전달 및 함수의 리턴값을 포함한 객체 초기화이고, 두번째는 대입 연산이다. 개념적으로 이 두가지 연산은 복사/이동 생성자와 복사/이동 대입 연산자를 통해 구현된다. 

T 타입 클래스의 이동 생성자와 이동 대입 연산자는 다음과 같은 형태로 선언된다.

```C++
//생성자
T(T&& other);
T(const T&& other); // 둘 다 상관없음. volatile도 붙어도 됨. C++ 표준은 T(T&&)형태가 낫다는 듯.

//대입 연산자
T& operator=(T&&);
```

예시 코드. 

```C++
class X
{
    X(int);
    X(const X&, int = 1);
};

X a(1); // X(int) 호출
X b(a , 0); // X(const X&, int) 호출
X c = b; // X(const X&, int) 호출

class Y
{
    Y(const Y&);
    Y(Y&&);
};
extern Y f(int);

Y d(f(1)); // Y(Y&&) 호출
Y e = d; //Y(const Y&) 호출
```

std::move를 이용하면 lvalue를 rvalue로 변환할 수 있다.

```C++
class A
{
    A();
    A(const A&); //복사 생성자
    A(A&&); //이동 생성자
    A& operator =(const A&); // 대입 연산자
    A& operator =(A&&); // 이동 대입 연산자
};

A a; // a 생성
A b(a); // a를 이용해서 b 생성
A c(std::move(b)); //b를 이동해서 c 생성. b는 이제 의미 없음.
A d; // d 생성
d = std::move(c); //c를 d로 이동. 이제 c는 의미없음.
```


## 타입 추론(Deducing types)


C++에서 template, auto, decltype에서 타입 추론이 일어난다. 각각에서 어떤 식으로 타입 추론이 일어나는지 살펴보자.

### template에서의 타입 추론

```C++
template<typename T>
void f(ParamType param);

f(expr); // expr로부터 ParamType과 T를 추론해내서 동작한다.
```

위와 같은 형태의 함수 템플릿을 바탕으로 두 개의 타입 T와 ParamType이 어떻게 추론되는지 살펴볼 것이다. 이 때 크게 3가지 경우로 나누어 살펴볼 수 있다.

 - ParamType이 포인터이거나 참조 타입이지만 전역 참조(universal reference)는 아닌 경우
 - ParamType이 전역 참조인 경우
 - ParamType이 참조도 포인터도 아닌 경우

#### Case 1. ParamType이 포인터이거나 참조 타입이지만 전역 참조는 아닌 경우

 이 경우 타입 추론은 다음과 같이 동작한다.

 - expr의 타입이 참조(lvalue reference든 rvalue reference든)라면 참조 부분은 무시한다.
 - 이 때 T를 결정하기 위해 ParamType과 expr의 타입을 패턴 매칭한다.

예를 들어 template 함수가 아래와 같은 형태로 선언되어 있다고 하자.
```C++
template<typename T>
void f(T& param); //param이 참조형인 경우

int x = 27;
const int cx = x;
const int& crx = x;
int&& rrx = 27;
const int&& crrx = 27;
```

위와 같이 변수와 함수가 선언되어있다고 할 때 각 변수에 대한 함수 호출의 결과 추론되는 타입은 아래와 같다.

```C++
f(x); // T는 int, 매개 변수(parameter)의 타입은 int&로 추론된다.
f(cx); // T는 const int, 매개 변수의 타입은 const int&로 추론된다.
f(crx); // T는 const int, 매개 변수의 타입은 const int&로 추론된다.
f(rrx); // T는 int, 매개 변수의 타입은 int&로 추론된다.
f(crrx); // T는 const int, 매개 변수의 타입은 const int&로 추론된다.
```

위 예제에서 볼 수 있듯이 참조형의 경우 그게 lvalue reference든 rvalue reference든 상관없이 일관성있게 참조는 무시한 후 타입을 추론하는 것을 알 수 있다.

T타입에 상수성이 붙은 경우에도 별반 다를 바 없이 동작한다.

```C++
template<typename T>
void f(const T& param);

f(x); // T는 int, 매개 변수의 타입은 const int&이다.
f(cx); // T는 int, 매개 변수의 타입은 const int&이다.
f(rx); // T는 int, 매개 변수의 타입은 const int&이다.
```

함수의 인자 param이 참조형이 아니라 포인터 타입이라고 해도 이는 동일하게 동작한다.

```C++
template<typename T>
void f(T* param);

const int px = &x;

f(&x); //T는 int, 매개 변수의 타입은 int* 이다.
f(px); //T는 const int, 매개 변수의 타입은 const int* 이다.
```

#### Case 2. ParamType이 전역 참조인 경우



#### Case 3. ParamType이 참조도 포인터도 아닌 경우

### auto에서의 타입 추론