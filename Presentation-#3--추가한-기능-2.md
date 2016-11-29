네트워크 기능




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
