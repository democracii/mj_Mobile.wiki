- Anaconda로 설치된 독립된 환경에 Frida 설치
### 독립된 가상환경인 py3에 접속 
> activate py3

### Frida 설치
> pip install frida-tools

- version 확인   
//에뮬레이터에 동일한 frida 서버 버전 업로드 해야 하므로 필요
> frida --version

### Nox 에뮬레이터 실행
* Nox 에뮬레이터 비트 수 확인
> nox_adb shell
> getprop ro.product.cpu.abi

* https://www.frida.re 이동
   * DOCS > Tutorials> Android > Frida-server Release page
   * frida-server 에뮬레이터 비트 수에 적합한 버전 다운로드 

* 다운로드 후 압축풀기

* 에뮬레이터에 저장
> nox_adb push {C:\Frida-server 저장 경로} /data/local/tmp  


***

### Frida 서버 실행

* 파일 저장 확인
> nox_adb shell  
> cd /data/local/tmp  
> ls -al  

* 파일 권한 설정
> chmod 777 frida-server ~ 

* 파일 실행
> ./frida-server~~~  한칸 띄고 &    
//백그라운드로 실행 

* 프로세스 동작 확인
> ps | grep frida

### 통신 확인
* 새로운 cmd 창 열기
> activate py3

* 안드로이드에서 실행 중인 프로세스 목록 나열
> frida-ps -U 

//오류가 나온다면 다른 기기가 USB로 연결되어 있는지 확인 
