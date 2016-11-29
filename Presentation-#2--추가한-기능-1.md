# [Issues during cooperating](https://github.com/Holmes1st/OSS_Project/issues)

#수정 전의 프로그램의 문제점
###1.대문자를 처리해 주지않음
           shift와 capslock을 통하여 대문자를 표기를 할 수 있는 키로거 구현을 시도

###2.탭과 백스페이스가 구동되긴 하지만 알아보기 힘듬
          백스페이스는 \r 로 탭은 \t로 바꿔서 보기 편하게함

# 추가한 기능

##1. 쉬프트 기능

[쉬프트 기능 구현을 위한 branch](https://github.com/Holmes1st/OSS_Project/commits/shift)

###쉬프트 기능 구현 단계

1. caps lock이 켜져있는지 확인한다.
2. caps lock이 켜져있고 쉬프트를 눌렀다면 `get_ascii()`함수를사용하여 받은 알파벳을 소문자 아스키코드로 변환시키고 저장
3. caps lock이 켜져있지않고 쉬프트 키를 눌렀다면  `shifted_get_ascii()`함수를 사용하여 알파벳을 대문자 아스키로 변환하고 저장
<img src ="https://github.com/awrsole/Github_Practice1/blob/master/1212.png? raw=true" width='1000'>

         
##2. 백스페이스에 대한 처리
<img src ="https://github.com/awrsole/Github_Practice1/blob/master/backspace.png? raw=true" width='400'>

##3. 탭에 대한 처리
<img src ="https://github.com/awrsole/Github_Practice1/blob/master/tab.png? raw=true" width='400'>
##4. 캡스락에 대한 처리

실패




