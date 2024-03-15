## Arduino IDE 설치
* 아두이노 다운로드 홈페이지(<https://www.arduino.cc/en/software>)에서 설치할 수 있다.<BR><BR>
![아두이노 설치법](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/65bc7d7c-4b2a-45aa-8245-a11da25dfc25)<BR>
## ESP32 연결
* 파일 -> 기본 설정 -> 추가 보드 관리자에 URL(https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json)을 입력한다.<BR><BR>
<img width="598" alt="보드관리자URL" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/457825ca-dfac-420f-9344-6f25c849cda1"><BR>
* 보드 매니저에서 esp32 by Espressif Systems를 설치한다.<BR><BR>
<img width="244" alt="보드매니저" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/723a02cc-46c8-48d1-b1c3-a17ddd54b7b9"><BR>
* ESP32를 컴퓨터에 연결 후 보드 및 포트 선택 메뉴에서 보드(DOIT ESP32 DEVKIT V1)와 포트를 선택한다.<BR><BR>
<img width="523" alt="보트및포트선택" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/db20b1df-0bb8-40c7-9311-85db3677826f"><BR>
## ESP32 내장 LED 점멸 실습
* 코드
<PRE>
<CODE>int LED_BULITIN = 2; // 내장 LED에 연결된 핀 번호

void setup() {
  pinMode(LED_BULITIN, OUTPUT); // LED핀을 출력모드로 설정
}

void loop() {
  digitalWrite(LED_BULITIN, HIGH); // LED를 1초동안 점등
  delay(1000);
  digitalWrite(LED_BULITIN, LOW); // LED를 1초동안 소등
  delay(1000);
}</CODE>
</PRE>
* 코드 입력 후 좌측 상단 업로드(->) 버튼을 클릭한다.<BR><BR>
![코드입력후실행](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/584f2746-32cd-414b-9461-6c683bfe1bb2)<BR>
* 오류없이 정상적으로 업로드가 되었다면 파란색 LED가 점멸한다.<BR><BR>
![ESP32 LED 점멸](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/7d10db3c-7276-4aea-aa2f-875b441dbf05)<BR>
*****
## 경험한 오류 및 해결법
드라이버 업데이트를 했고, 보드매니저 URL도 입력했고, 보드 및 포트 선택도 잘 하였음에도 오류가 발생할 때가 있었다.<BR><BR>
<img width="895" alt="오류코드" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/54b8a07c-bbb2-429a-bd1a-8fdfbbb660a1"><BR>
이 오류를 출력창에 'Connecting'이라는 문자가 입력이 되었을 때 리셋 버튼을 누르고 있는 것으로 해결하였다.<BR>