# NTP
## NTP란
* NTP(Network Time Protocol)는 네트워크를 통해 컴퓨터 시스템 간의 시간을 동기화하는 프로토콜이다.
* 1980년대에 개발되었으며, 오늘날 인터넷과 로컬 네트워크에서 널리 사용된다.
## NTP의 동작 원리
* NTP는 서버와 클라이언트 간의 시간 정보를 주고받아 시간을 동기화
* NTP 서버는 정밀한 원자 시계 또는 GPS를 통해 정확한 시간을 유지
* 클라이언트는 주기적으로 NTP 서버에 접속하여 시간 정보를 갱신
## NTP 계층 구조
* NTP는 계층 구조를 가지며, 각 계층은 Stratum으로 불린다.
* Stratum 0: 원자 시계, GPS 등 절대 시간을 제공하는 장치
* Stratum 1: Stratum 0 장치와 직접 연결된 NTP 서버
* Stratum 2: Stratum 1 서버와 동기화된 서버들
* 이와 같은 방식으로 Stratum 15까지 존재
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/d1bbb38e-e9ca-446c-bf50-97c10063aa0e)
## NTP 동기화 과정
* 클라이언트가 NTP 서버에 시간 요청
* NTP 서버가 현재 시간 정보를 클라이언트에 전송
* 클라이언트가 서버로부터 받은 시간을 기반으로 자신의 시간 조정
* 주기적으로 NTP 서버에 접속하여 시간 갱신
# 실습
## OLED 디스플레이 문자 출력
### 하드웨어 연결
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/de02d4db-caa6-4f94-80e0-82ed817c0bf8)
### 코드
<pre>
<code>#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }

  Serial.print(F("Temperature: "));
  Serial.println(temperature);

  delay(1000);
}

void onLedStateChange() {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  } else {
    digitalWrite(led_pin, LOW);
  }
}</code>
</pre>
### 설정
* https://cloud.arduino.cc/에 Sign In을 한 후 Arduino Cloud에 들어간다.
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/064e325d-1b7c-493a-9359-c8852c504bb0)<br>
<img width="1280" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/a346152b-a38d-494b-a923-7e49720280e6"><br>
* Things 탭에서 CREATE THING을 클릭한다.<br>
<img width="1280" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/84df6d94-4b0b-46b9-8154-f03d86696d93"><br>
* 프로젝트의 이름을 입력하고, ADD를 클릭한다.<br>
<img width="761" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/41547692-8fe0-423a-a856-c71bdb3dbfa4"><br>
