두 파일의 수정된 시간을 비교하여 어떤 파일이 더 이른 시간에 수정되었는지 판단하여 출력하는 함수이다.

**첫번째로 stat 함수를 통해 각 파일의 상태 정보를 가져온다.**

**두번째로 tm_hour과 tm_min 멤버를 사용하여 파일의 수정된 시간과 분을 가져온다.**

**세번째로 가져온 시간과 분을 통해서 비교한다.**


***
![image](https://github.com/KW-2024SoftwareEngineering/Project2/assets/108661244/b96951c3-0c2e-48fd-b211-805ce1df7b30)

tm구조체의 변수인 tm_hour과 tm_min을 통해서 시간을 비교한다.