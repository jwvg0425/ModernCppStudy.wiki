# std::forward


[[item 25]]에서 설명하는 내용이긴 하지만 [[item 3]]에서 언급되는 부분이 있어 간략하게 동작을 정리.

간단히 말해 std::forward는 템플릿에서 해당 값이 좌측값인지 우측값인지 판별해주는 역할을 한다. 원래 좌측값이었으면 좌측값으로, 원래 우측값이었으면 우측값으로 만들어주는 것이다. 예제를 통해 살펴보자.

```C++
void overloaded(const int& value)
{
    std::cout << "[lvalue]";
}

void overloaded(int&& value)
{
    std::cout << "[rvalue]";
}

template<typename T>
void f(T&& value)
{
    //이건 항상 lvalue로 취급.
    overloaded(value);
    //이건 std::forward덕분에 value가
    //lvalue냐 rvalue냐에 따라 다르게 동작.
    overloaded(std::forward<T>(value));
}
```

즉 하나의 템플릿 함수 내에서 해당 값이 lvalue냐 rvalue냐를 판단해서 그에 따라 다르게 동작하게 하고 싶을 때는 std::forward를 쓰면 된다는 것이다. 나중에 다시 다룰 부분이니 일단은 이 정도로 이해하고 넘어가도 될 듯 하다.