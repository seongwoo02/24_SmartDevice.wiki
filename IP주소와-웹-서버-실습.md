# 인터넷
## IP주소
###  IPv4(Internet Protocol version 4)
* 세계적으로 가장 널리 사용되는 인터넷 프로토콜
* 32비트 주소 체계 사용
* 주소의 형태 - 192.168.0.1
* 인터넷이 연결되는 장치들이 늘어남에 따라 주소가 부족함
### IPv6(Internet Protocol version 6)
* 주소 고갈 문제를 해결할 새로운 주소 체계
* 128비트 주소 체계 사용
* 주소의 형태 - 2001:0db8:85a3:0000:0000:8a2e:0370:7334
* 기존의 체계에 의해 만들어진 장치나 시스템 때문에 IPv4와 IPv6를 같이 사용 중 이다.
### IPv6를 사용하면 생기는 장점
* 더 큰 주소 공간 - 128비트 주소를 제공하여 대규모 네트워크와 장치를 지원한다.
* 개선된 보안 - IPsec(인터넷 프로토콜 보안)을 포함하여 향상된 보안 기능을 지원한다.
* 자동 구성 - 자동으로 주소를 구성하고 네트워크를 설정할 수 있는 기능을 제공한다.
* QoS(품질 서비스) 지원 - 품질 서비스를 위한 기능을 개선하여 응용 프로그램의 요구사항을 충족시킬 수 있다.
* 멀티캐스트와 안정성 - 멀티캐스트 통신과 IP 패킷 헤더의 간소화를 통해 네트워크 효율성을 향상시킨다.
### 사설IP(Private IP)
* 인터넷에서 사용되는 고유한 IP 주소 중 특정 네트워크에서만 사용할 수 있는 주소
* 특정 IP 주소 범위에 속하며, 인터넷에서 직접적인 라우팅을 허용하지 않는다.
* NAT(Network Address Translation)을 통해 인터넷과 연결되어 외부와 통신할 수 있다.
* IPv4 주소의 고갈 문제를 완화하고, 내부 네트워크의 보안을 유지할 수 있다.
## 포트포워딩 (Port Forwarding)
### 특징
* 네트워크에서 특정한 포트로 들어오는 트래픽을 특정한 컴퓨터 또는 장치로 전달하는 기술이다.
* 일반적으로 라우터나 방화벽을 통해 외부에서 내부 네트워크로 접속할 수 있도록 특정 포트를 열어준다.
### 원리
* 외부에서 내부로 들어오는 요청을 해당 포트 번호를 사용하는 특정한 내부 IP 주소와 포트 번호로 전달한다.
### 예시
* 게임 서버
* 웹 서버
* FTP 서버
## DNS(Domain Name System)
### 특징
* 인터넷에서 도메인 이름을 IP 주소로 변환하거나, IP 주소를 도메인 이름으로 변환하기 위한 시스템이다.
* 전 세계적으로 분산된 DNS 서버 네트워크를 통해 동작하며, 인터넷 사용자가 도메인 이름을 입력하면 클라이언트 장치에서 DNS 서버로 쿼리가 전송되어 해당 도메인의 IP 주소를 확인한다.
### 주요 기능 및 원리
* 도메인 이름 해석 - DNS는 사용자가 입력한 도메인 이름을 해당하는 IP 주소로 변환한다.
* IP 주소 역변환 - DNS는 IP 주소를 도메인 이름으로 변환하여 특정 IP 주소가 어떤 도메인에 속하는지 확인할 수 있다.
* 도메인 네임 계층 관리 - DNS는 계층적인 도메인 네임 시스템을 관리하고 구조화하고, 도메인 이름을 최상위 도메인부터 하위 도메인까지 구조화한다.
* DNS 캐싱 - 이전에 해결한 도메인 이름과 IP 주소 매핑 정보를 캐시하여 저장함으로써 빠르고 효율적인 DNS 조회를 가능하게 합니다.
# 웹 서버 실습
## 내장 LED 웹 제어
### 코드
<pre>
<code>// Import required libraries
#include &lt;WiFi.h&gt;
#include &lt;AsyncTCP.h&gt;
#include &lt;ESPAsyncWebSrv.h&gt;

// Replace with your network credentials
const char* ssid = "seongwoo";        // 네트워크 이름
const char* password = "88888888";    // 네트워크 비밀번호

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;meta charset="utf-8"&gt;
  &lt;meta name="viewport" content="width=device-width, initial-scale=1"&gt;
  &lt;link rel="icon" href="data:,"&gt;
  &lt;style&gt;
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;h1&gt;ESP32 웹 서버&lt;/h1&gt;
  &lt;p&gt;GPIO 2 - 상태 %STATE%&lt;/p&gt;
  %BUTTON%
&lt;/body&gt;
&lt;/html&gt;
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var) {
  //Serial.println(var);
  if (var == "STATE") {
    return output2State;
  }
  if (var == "BUTTON") {
    String buttons = "";

    if (output2State == "off") {
      buttons += "&lt;p&gt;&lt;a href=\"/2/on\"&gt; \
                  &lt;button class=\"button\"&gt;ON&lt;/button>&lt;/a>&lt;/p&gt;";
    } else {
      buttons += "&lt;p>&lt;a href=\"/2/off\"> \
                  &lt;button class=\"button button2\"&gt;OFF&lt;/button&gt;&lt;/a&gt;&lt;/p&gt;";
    }
    return buttons;
  }
  return String();
}

void setup() {
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);

  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());

  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest* request) {
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on
  server.on("/2/on", HTTP_GET, [](AsyncWebServerRequest* request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [](AsyncWebServerRequest* request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Start server
  server.begin();
}

void loop() {
}</code>
</pre>
### 실험 결과
* GPIO 2 off 상태일 때<br>
<img width="428" alt="5-2GPIO2off상태" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/eefc9973-6933-4ff4-945d-6e0835ad3765"><br>
![off상태일때](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/20147a10-80a4-4762-ab09-ce4479c17c06)<br>
* GPIO 2 on 상태일 때<br>
<img width="444" alt="5-2GPIO2on상태" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/c3073da2-f106-4510-bad1-087a2598b80f"><br>
![on상태일때](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/5defb999-8384-4c40-97cf-4565931341cb)<br>
