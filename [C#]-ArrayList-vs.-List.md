# 차이점

* ArrayList는 아이템타입이 object형입니다. 레퍼런스타입을 넣을때는 상관없지만 value타입을 넣는다면 box과 unbox이 일어나서 퍼포먼스가 좋지 않죠. 그대신 List<T>는 type을 지정할수 있어서 box과 unbox이 일어나지 않아서 arraylist보다 퍼포먼스가 좋구요

* ArrayList는 타입을 지정하지 않기 때문에, 한개의 컬렉션에서 다양한 타입의 개체들을 담을때에는 상관 없지만, 대부분 한개의 컬렉션에서 한개의 타입들의 컬렉션을 유지한 상황에서는 컬렉션 값을 가져올때, 일일이 typecasting을 해줘야 하는 번거로움과, 캐스팅 한 개체가 넣을때 썼던 개체가 다를때에 컴파일 타임에서 오류를 발견할 수가 없습니다. **웬만하면, List<T>를 사용하시길 추천**

[차이점 관련 포스트 참고](https://www.codeproject.com/Tips/855546/What-is-the-Difference-between-ArrayList-and-List)

