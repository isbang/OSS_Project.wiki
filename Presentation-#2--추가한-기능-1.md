### [Issues during cooperating](https://github.com/Holmes1st/OSS_Project/issues)

#수정 전의 프로그램의 문제점
###1.대문자를 처리해 주지않음
           shift를 통하여 대문자를 표기를 할 수 있는 키로거 구현을 시도

###2.탭과 캡스 락 그리고 백스페이스가 구동되긴 하지만 알아보기 힘듦
          백스페이스는 \r 로 탭은 \t로 캡스락은 caps lock으로 바꿔서 보기 편하게함

# 추가한 기능

##1. 쉬프트 기능

<img src ="https://github.com/awrsole/Github_Practice1/blob/master/1212.png? raw=true" width='1000'>
###쉬프트 기능 구현 단계

1. 쉬프트를 누르지않은 상태라면 `get_ascii()`함수를사용하여 받은 알파벳을 소문자 아스키코드로 변환시키고 저장
2. 쉬프트 키를 눌렀다면  `shifted_get_ascii()`함수를 사용하여 알파벳을 대문자 아스키로 변환하고 저장한다


###쉬프트 기능 구현전의 사진
![쉬프트 기능 구현전](https://github.com/awrsole/Github_Practice1/blob/master/%EC%A0%84.png)
###쉬프트 기능 구현후의 사진
![쉬프트 기능 구현 후](https://github.com/awrsole/Github_Practice1/blob/master/%ED%9B%84.png)
         
##2. 백스페이스에 대한 처리
<img src ="https://github.com/awrsole/Github_Practice1/blob/master/backspace.png? raw=true" width='1000'>

##3. 탭에 대한 처리
<img src ="https://github.com/awrsole/Github_Practice1/blob/master/tab.png? raw=true" width='1000'>
##4. 캡스락에 대한 처리
![캡스락 처리](https://github.com/awrsole/Github_Practice1/blob/master/capslock.png)
caps lock 이란 문구가 뜨게 처리함



<p align="right">
[NEXT<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/Next_Arrow.svg/2000px-Next_Arrow.svg.png" width="40" align=right>](https://github.com/Holmes1st/OSS_Project/wiki/Presentation-%233--%EC%B6%94%EA%B0%80%ED%95%9C-%EA%B8%B0%EB%8A%A5-2)
