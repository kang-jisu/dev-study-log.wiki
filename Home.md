Welcome to the dev-study-log wiki!

이슈에적기 애매한애들

ModelMapper, dto<->entity 나 뭐 할때 왜 of라고 쓰는지  
Class <? extends java.lang.enum<??>> 이거 분석  
sqlExceptionhandler처리  



### Dto <-> Entity Mapping Naming Rule
- `Dto`Class에서 `XxxDto of ( XxxEntity entity )`
- `Entity`Class에서 `XxxEntity toEntity ( XxxDto dto)`

약간 `MemberDto.of(MemberEntity)` 멤버 엔티티의 Dto 이런느낌이라 of라는 이름을 쓰는거같다.
원래 날것->가공된것으로 바꿀때 `가공클래스.of(날거)` 이런느낌으로 짓기