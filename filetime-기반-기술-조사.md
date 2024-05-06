## time 구조체
 C 언어에서 시간 및 날짜 정보를 나타내는 데 사용되는 구조체로 time.h 헤더 파일에 존재함.
tm 구조체의 멤버는 다음과 같습니다:
```c
int tm_sec // 초 (0-60, 60은 leap 초를 허용하기 위함)
int tm_min // 분 (0-59)
int tm_hour // 시간 (0-23)
int tm_mday // 월의 일 (1-31)
int tm_mon // 월 (0-11, 0은 1월)
int tm_year // 년도 (현재 년도 - 1900)
int tm_wday // 요일 (0-6, 0은 일요일)
int tm_yday // 년 중 일 (0-365)
int tm_isdst // 서머타임 플래그
```

tm 구조체는 time_t 값(초 단위로 표현된 캘린더 시간)과 연계되어 사용됩니다. time_t 값을 localtime 함수에 전달하면 해당 시간을 tm 구조체로 변환 가능하다.

## localtime
 C 표준 라이브러리 함수로 time.h 헤더 파일에 정의되어 있음.
 time_t 값을 지역 시간대의 날짜와 시간 정보를 나타내는 struct tm 구조체로 변환.

```c
struct tm *localtime(const time_t *timer);
```


