# AWS
## AWS란
* AWS(Amazon Web Services)는 Firebase와 마찬가지로 개발을 지원하는 플랫폼이다.
## 서비스 범위
* 광범위한 클라우드 서비스 제공
* 컴퓨팅, 스토리지, 데이터베이스, 머신러닝, IoT, 보안 등
## 통합 및 확장성
* 모든 유형의 애플리케이션 지원
* 광범위한 API와 도구 제공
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
## 아두이노 클라우드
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
* LED제어를 위해 led_state 변수를 추가한다.<br>
<img width="487" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/e9bcd93b-c1e1-4036-819c-0148834bdaec"><br>
* 온습도 센서를 모니터링하기 위해 temperature 변수를 추가한다.<br>
<img width="485" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/bd627f04-973b-46a0-ac7a-ed03d9b911d7"><br>
* Associated Device 섹션에서 Select Device 버튼을 클릭한다.<br>
<img width="1280" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/5985ef55-f388-42f9-a80c-797839ec8e57"><br>
* SET UP NEW DEVICE를 선택한 뒤, Set up a 3rd Party device를 클릭한다.<br>
<img width="486" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/42fdcef4-0978-4d8e-8385-def1e637b989"><br>
<img width="486" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/2fee7c94-5199-4429-bc05-debd77d1cce2"><br>
* ESP32를 선택하고 드롭다운 메뉴에서 DOIT ESP32 DEVKIT V1을 선택하고, Device의 이름을 정한다.<br>
<img width="487" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/9b4dfaeb-f3c5-4146-a4b1-d585c112b72f"><br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/54bd7f44-7c36-4874-8577-43f7af2e0c89)<br>
* Device ID와 “ecurity Key를 받게 된다. Security Key는 이 화면에서만 조회할 수 있다.<br>
<img width="485" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/3a062e8f-d271-4518-8ca8-27120ed43f48"><br>
* Network” 섹션에서 Configure를 클릭한다.<br>
<img width="1280" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/37ff7e51-bf47-4538-9797-c1671e403bf3"><br>
* 네트워크 이름, 네트워크 암호 및 Security Key를 입력하고 저장한다.<br>
<img width="485" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/d4128621-0d7e-4fe0-887b-cea4dcd8bf90"><br>
* Sketch 탭에서는 자동으로 생성된 스케치 파일을 볼 수 있다.<br>
<img width="1280" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/5ea57c05-b00f-419b-bc50-13d152977555"><br>
* 대시보드 설정<br>
<img width="1280" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/6d3f7860-b117-47b4-a6a9-2c1125ae994d"><br>
* 다양한 위젯을 추가할 수 있다.<br>
<img width="1280" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/cb9ea4f8-1969-4b1e-b27c-efed250c3e41"><br>
* led_state 변수를 제어할 switch 위젯을 선택한 후 위젯의 이름을 정해 준 뒤 Link Variable을 클릭해 준다.<br>
<img width="1152" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/c320d654-71ee-4be2-8dbd-f4b581508841"><br>
* 디바이스(ESP32)와 변수(led_state)를 선택하여 위젯에 연결해 준다.<br>
<img width="1151" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/8edb57d9-bd3f-4e09-9c30-c6fa1644e782"><br>
* temperature를 모니터링할 Chart 위젯을 추가하고 디바이스(ESP32)와 변수(temperature)를 선택하여 연결한다.<br>
<img width="1151" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/ef6c22b7-f1bd-43da-8d06-fcd37f969b08"><br>
<img width="1152" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/cff7c58d-9668-4da4-a655-cba064bbe07f"><br>
### 결과
* 온도 값을 실시간으로 확인할 수 있고, 스위치를 통해 LED를 제어할 수 있다.<br>
## OLED 디스플레이 문자 출력
### 하드웨어 연결
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/0e7622ec-09c0-45bb-9bc3-a6efcc999ece)<br>
### 코드
<pre>
<code>#include &lt;Adafruit_GFX.h&gt;
#include &lt;Adafruit_SSD1306.h&gt;

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}</code>
</pre>
### 결과
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/921f4b97-1ca4-42ab-b1f5-98915a1cf9fd)
## OLED 디스플레이 시간 출력
### 코드
<pre>
<code>#include &lt;WiFi.h&gt;  // WiFi 통신을 위한 라이브러리
#include &lt;time.h&gt;  // 시간과 관련된 함수를 위한 라이브러리

#include &lt;Adafruit_GFX.h&gt;      // 디스플레이를 위한 그래픽 라이브러리
#include &lt;Adafruit_SSD1306.h&gt;  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}</code>
</pre>
### 결과
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/3aa0d77f-6a29-42c6-9bff-167a72d12d87)
