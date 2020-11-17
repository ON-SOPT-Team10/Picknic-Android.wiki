# ItemDivider
**-> RecyclerView의 아이템들 사이 간격을 코드로 설정하기 위한 유틸성 함수를 만들어 놓았습니다~~~**

( 프로젝트 내에 utils라는 패키지 안을 보면 HorizontalItemDivider와 VerticalItemDivider 2개를 만들어 놓았는데,
말 그래로 가로의 간격을 띄우는 것과 세로의 간격을 띄우는 것. )

## 사용법
- recyclerview를 구현하고자 하는 activity나 fragment에 구현한다.

- recyclerviewId.addItemDecoration(HorizontalItemDivider(아이템 간격 dp값)
- recyclerviewId.addItemDecoration(VerticalItemDivider(아이템 간격 dp값))

ex) recyclerview_feed.addItemDecoration(VerticalItemDivider(46))
