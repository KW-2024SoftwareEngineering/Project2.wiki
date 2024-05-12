두 파일의 수정된 날짜를 비교하여 어떤 파일이 더 이른 날짜에 수정되었는지 판단하여 출력하는 함수이다.

**첫번째로 stat 함수를 통해 각 파일의 상태 정보를 가져온다.**

**두번째로 tm_mon과 tm_mday 멤버를 사용하여 파일의 수정된 월과 일을 가져온다.**

**세번째로 가져온 월과 일을 통해서 비교한다.**


***
![image](https://github.com/KW-2024SoftwareEngineering/Project2/assets/108661244/fe54dd13-6454-4bcf-b491-c68726f2f932)

 tm구조체의 변수인 tm_mon과 tm_mday를 이용해서 날짜를 비교한다.