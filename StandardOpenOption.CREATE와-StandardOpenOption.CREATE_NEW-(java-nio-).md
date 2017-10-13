## StandardOpenOption.CREATE
* File.write(path, byte, StandardOpenOption.CREATE)
* 파일이 존재하지 않으면 새로 쓰고, 존재하면 뒤에 내용이 덧붙이게 된다.


## StandardOpenOption.CREATE_NEW
* File.write(path, byte, StandardOpenOption.CREATE_NEW)
* 파일이 존재하지 않으면 새로 쓰고, 존재하면 IOException 상속받는 java.nio.file.FileAlreadyExistsException이 발생 한다.
* 


## 파일이 없으면 쓰고, 존재해도 덮어써버리려면?
* File.write(path, byte) 이처럼 StandardOpenOption 옵션을 주지 않으면, 아래 그림과 같이 CREATE, TRUNCATE_EXISTING 옵션이 주어지고 덮어써지게 된다.
* TRUNCATE_EXISTING : 파일을 0바이트로 잘라낸다. (WRITE 옵션과 함께사용)

![](https://github.com/Hwannnn/wiki/blob/master/nio_StandardOpenOption/nio_newOutStream.PNG?raw=true)
