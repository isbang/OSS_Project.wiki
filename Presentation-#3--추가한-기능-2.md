# 네트워크 기능 구현

## 원본 프로그램의 문제점

      직접 컴퓨터에 접근하여 /dev/klg 파일을 가져오지 않으면 눌려진 키를 확인 할 수 없다!
      -> 네트워크 포트를 열어서 데이터를 가져오자!

## 수행 단계
1. /dev/klg 파일 읽는 방법 모색 후 구현
2. 네트워킹 기능 구현
3. 모듈 실행 시 프로그램이 같이 실행되게 설계

## 1. /dev/klg 파일 읽어오기
키로거가 수집한 데이터는 /dev/klg 에 저장 되므로 /dev/klg를 읽으면 된다

1. 장치 열기 [open()](http://forum.falinux.com/zbxe/index.php?document_srl=408448&mid=C_LIB)
2. 장치 읽기 [read()](http://forum.falinux.com/zbxe/index.php?document_srl=466628&mid=C_LIB)
   1. 읽은 데이터 중 업데이트 된 부분만 추출 [diff()](https://github.com/Holmes1st/OSS_Project/blob/master/key-logger/test/var.c#L5), [cpstring()](https://github.com/Holmes1st/OSS_Project/blob/master/key-logger/test/var.c#L26)
3. 장치 닫기 [close()](http://forum.falinux.com/zbxe/index.php?document_srl=408451&mid=C_LIB)


## 2. 네트워킹 기능 구현
1. 포트 열기 [socket()](http://forum.falinux.com/zbxe/index.php?document_srl=429387&mid=C_LIB), [bind()](http://forum.falinux.com/zbxe/index.php?document_srl=430926&mid=C_LIB)
2. 접속 대기 및 수락 [listen()](http://forum.falinux.com/zbxe/index.php?document_srl=438082&mid=C_LIB), [accept()](http://forum.falinux.com/zbxe/index.php?document_srl=438304&mid=C_LIB)
   1. 보안적인 측면에서 특정한 사용자만 접속 할 수 있도록 설정 inet_ntoa(client_addr.sin_addr)을 이용하여 ip주소를 알아낼 수 있다.
3. 연결된 피어에게 데이터 전송 [write()](http://forum.falinux.com/zbxe/index.php?_filter=search&mid=C_LIB&search_target=title&search_keyword=write&document_srl=408456)

## 3. 모듈에 프로그램 탑재
```c
call_usermodehelper() // 이 함수를 이용하여 커널에서 유저 어플리케이션 실행 가능
```

=> klogger.c 에 있는 init 함수 리턴값으로 call_usermodehelper() 호출

### echo_server 단독 실행 화면
echo_server

<img src="https://github.com/Holmes1st/OSS_Project/blob/master/images/echo_server.gif">

client

<img src="https://github.com/Holmes1st/OSS_Project/blob/master/images/client.png" width="700" align=center>

<p align="right">
[NEXT<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/Next_Arrow.svg/2000px-Next_Arrow.svg.png" width="40" align=right>](https://github.com/Holmes1st/OSS_Project/wiki/Presentation-%234-%EC%8B%A4%ED%96%89%ED%95%98%EA%B8%B0)

================

###발표자를 위한 코드 설명(나중에 삭제해야함)

파일 읽고 전송 파트

````fd = open("/dev/klg", O_RDONLY)````

open 함수를 사용하여 /dev/klg 파일을 열고

````read(fd, buf2, BUFSIZE - 1)````

read함수로 /dev/klg 파일을 읽어 buf2 변수에 넣는다 .

```` addr = diff(buf1, buf2)````
사용자함수diff함수를 이용하여 읽어온 변수 buf2를 변수 buf1과 비교하여 주소를 2개 넣을 수 있는 구조체의 변수 

addr을 선언하여 같은 부분이 끝날때의 주소를 addr.start에 바뀐 부분이 끝날때의 주소를 addr.end에 저장한다.

이렇게 주소를 구하여 버퍼의 바뀐부분 주소값과 문자열의 주소를 받아서 바뀐 부분을 받은 문자열에 복사하고 바뀐만큼의 크기를

반환해주는 사용자함수 cpstring함수를 사용한다.

````sendsize = cpstring(addr, send_data))````

sendsize에 바뀐내용의 크기를 넣고 send_data에 바뀐 문자열을 넣는다. 그후````puts(send_data)```` 로 문자열을 출력하고

```` write(client_sock, send_data, sendsize)````로 서버에 접속한 클라이언트에게 정보를 보내준다.

그후 buf1에 buf2을 복사한 후 파일을 닫고 3초 쉰후의 다시 위의 작업을 반복한다.