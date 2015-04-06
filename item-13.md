# const_iterator를 쓰자!

STL에서 const_iterator는 포인터로 따지면 const T* 와 같다. 즉 iterator가 가리키는 대상을 수정하지 못함(데이터의 상수성)을 의미하는 것이다. Effective C++에서도 다룬 내용이지만 const는 많이 쓸 수록 좋다. 해당 iterator가 가리키는 대상을 꼭 수정할 필요가 없다면 const_iterator를 사용하는 편이 더 안정적인 코드가 될 것이다.

## C++ 98에서는 써먹을 게 못 됐다

 const를 쓸 수 있으면 가능한 한 많이 쓰는 게 좋다는 일반적인 원칙에도 불구하고 C++ 98에서는 const_iterator를 쓰기가 힘들었다. 사용하기도 굉장히 불편했고 기능이 제대로 구현되어 있다고 보기 힘든 상태였기 때문이다. 예제를 통해 C++ 98에서 const_iterator가 어땠는지 한 번 살펴보자.

```C++
std::vector<int> values;

std::vector<int>::iterator it = 
    std::find(values.begin(), values.end(), 1983);
values.insert(it, 1998);
```

int형의 vector에서 1983이라는 숫자가 있는 위치를 찾은 후 그 자리에 1998을 삽입하는 코드다(1983이 존재하지 않는다면 벡터의 맨 마지막에 1998이 삽입될 것이다). 이 코드는 단순히 vector에서 위치를 찾고 삽입할 뿐 iterator가 가리키는 원소의 값을 바꾸는 동작은 절대 하지 않는다. const는 많이 쓸 수록 이로운 것이라 했으니 const_iterator로 바꿔서 쓰자.

```C++
//C++ 98에서의 예니까 using 대신 typedef를 씀
typedef std::vector<int>::iterator       IterT;
typedef std::vector<int>::const_iterator ConstIterT;

std::vector<int> values;

ConstIterT ci = std::find(static_cast<ConstIterT>(values.begin()),
                        static_cast<ConstIterT>(values.end()), 1983);

values.insert(static_cast<IterT>(ci), 1998);
```

C++ 98에서의 문제점이 적나라하게 드러나 있다. 심지어 이렇게 써도 컴파일이 안 된다. C++ 98에서 iterator 대신에 const_iterator를 쓰는게 왜 이렇게 힘든지 한 번 살펴보자.

### const가 아닌 container에서 const_iterator를 가져올 수 없다

