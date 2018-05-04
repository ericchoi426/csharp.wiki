Hashtable, HashSet, Dictionary 세 자료구조 모두 기본 알고리즘은 같다

해시코드를 사용하여 인덱스를 구하며 구조체와 배열에 데이터를 저장한다.


그럼 이 세놈의 차이점은 무엇일까? 간단히 정리해 보겠다.


Hashtable 과 Dictionary 는 둘 다 IDictionary 를 구현하고 있다.

다만 **Hashtable 은 제너릭을 지원하지 않고**, **Dictionary<TKey, TValue> 는 제너릭을 지원**한다.


**_HashSet<T> 은 제너릭은 지원하지만 키를 사용자에게 입력받지 않고 값을 이용하여 해시코드를 구한다_**.

이걸 어디에 쓸까 싶었지만, **중복값제거에 용의**한듯하다
