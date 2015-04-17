# make_shared, make_unique 쓰자

 std::make_shared와 std::make_unique는 각각 shared_ptr과 unique_ptr을 만들기 위해 사용되는 템플릿 함수들이다. 근데 왜인지는 몰라도 std::make_shared는 C++ 11 표준에 포함이 되어있는데 std::make_unique는 C++ 11표준에 포함이 안 돼있다. std::make_unique는 C++ 14부터 표준에 들어가는데, C++ 11 표준에서 std::make_unique를 쓰고 싶다면 아래의 간단한 코드를 이용하면 된다.

```C++
template<typename T, typename... Ts>
std::unique_ptr<T> make_unique(Ts&&... params)
{
    return std::unique_ptr<T>(new T(std::forward<Ts>(params)...));
}
```

 T타입의 배열이나 custom deleter등을 지원하지 않기 때문에 완벽한 형태의 make_unique라고는 볼 수 없으나 대충 쓰기에는 적절하다. std::make_unique, std::make_shared외에도 std::allocate_shared라는 함수도 있다. 얘는 allocator를 인자로 받아 allocator로부터 메모리를 할당받는다.

## make_머시기머시기의 이점

### 중복 방지

```C++
auto upw1(std::make_unique<Widget>()); //make 사용
std::unique_ptr<Widget> upw2(new Widget); //make 안 씀

auto spw1(std::make_shared<Widget>()); //make 사용
std::shared_ptr<Widget> spw2(new Widget); //make 안 씀
```

