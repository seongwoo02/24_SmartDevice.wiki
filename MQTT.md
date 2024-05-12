# MQTT(Message Queuing Telemetry Transport)
## MQTT란
* Machine-to-Machine(M2M) 및 Internet of Things(IoT) 응용 프로그램을 위해 설계된 경량 프로토콜이다.
* 발행/구독(Publish/Subscribe) 모델을 사용하여 작동하며, 가볍고 효율적인 특징을 갖추고 있다.
* 대역폭이 제한된 환경에서도 효율적으로 동작하도록 설계되었다.
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/ce3f1c72-c43e-40fc-99e6-e1905056cc00)<br>
## MQTT와 HTML의 차이점
* MQTT
사용 사례 - IoT, M2M 통신, 실시간 메시징 등<br>
프로토콜 - 게시-구독<br>
통신 방식 - 게시자-구독자 간 비동기 통신<br>
연결 유지 - 연결 유지 가능<br>
대역폭 및 리소스 - 낮은 대역폭 및 리소스 사용량<br>
메시지 크기 제한 - 작은 메시지 전송에 최적화<br>
확장성 -  수백만개의 클라이언트 처리 가능<br>
신뢰성 - 다양한 QoS 레벨 제공으로 데이터 신뢰성 보장<br>
보안 - SSL/TLS를 통한 데이터 암호화<br>
* HTML
사용 사례 - 웹 애플리케이션, API, 서버-클라이언트 모델<br>
프로토콜 - 요청-응답<br>
통신 방식 - 클라이언트-서버 간 동기 통신<br>
연결 유지 - 요청 후 연결 닫힘<br>
대역폭 및 리소스 - 높은 대역폭 및 리소스 사용량<br>
메시지 크기 제한 - 큰 메시지 전송 가능<br>
확장성 - 서버의 확장성 제한<br>
신뢰성 - 데이터 손실 가능<br>
보안 - 추가 보안 기능 필요<br>
#실습
## 초음파 센서 거리 측정
### 회로 연결
* 회로를 아래 그림과 같이 연결한다.<br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/2d12a0e6-9932-4453-9767-3057e76fcbe1)<br>
### 코드
<pre>
<code>const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;       // 음파의 왕복 시간(마이크로초)
float distanceCm;    // 거리(cm)
float distanceInch;  // 거리(인치)

void setup() {
  Serial.begin(115200);      // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);   // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);         // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);  // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);        // 10 마이크로초 동안
  digitalWrite(trigPin, LOW);   // 초음파 송신 종료

  duration = pulseIn(echoPin, HIGH);  // 에코 핀에서 초음파의 왕복 시간 측정

  distanceCm = duration * 0.034 / 2;  // 거리 계산

  distanceInch = distanceCm * 0.393701;  // 인치로 변환

  Serial.print("Distance: ");
  Serial.print(distanceCm);  // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);  // 거리 (인치)
  Serial.println("(inch)");

  delay(1000);  // 1초 대기
}</code>
</pre>
### 결과
* 거리에 따라 측정값이 변하는 것을 볼 수 있다.<br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/8fca3bc6-bd72-4e9f-85c8-a2d9269a4878)<br>
## 초음파 센서 값 Publish
### 코드
<pre>
<code>#include &lt;WiFi.h&gt;          //Wi-Fi 연결 관련 라이브러리
#include &lt;PubSubClient.h&gt;  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "ssid";      // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "password";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}</code>
</pre>
### 과정 및 결과
* 시리얼 모니터 결과<br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/aec40d9a-087f-4009-b7f0-a7a129e9861f)<br>
* 어플 설치<br>
![앱 설치](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/bf3d9108-f748-428d-b827-087f69f621ba)<br>
* connection 생성<br>
![커넥션 생성](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/3f1c0332-f2d3-4415-9af1-37174788d4d2)<br>
* connection 설정<br>
![커넥션 생성 설정](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/5453c259-2b2d-4a14-857f-5f64bc997606)<br>
* 생성한 connection 들어가기<br>
![커넥션 들어가기](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/0cac424b-508e-4de1-ba25-6586ba53748e)<br>
* panel 추가<br>
![패널 생성](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/c74c0563-06b6-48bd-84ae-c5d9ffecef69)<br>
* panel 설정<br>
![패널 생성 설정](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/2ca320ff-0d4f-4a53-b3b7-e67a14c20a84)<br>
* 결과<br>
![결과](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/08609953-99ab-44fd-97ba-310d12c8a70f)<br>
## 능동 부저 제어
### 회로 연결
* 아래 그림같이 회로를 연결한다.<br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/691cce4c-e53f-4b36-b607-9c509ab7aff5)<br>
### 코드
<pre>
<code>const int buzzerPin = 2;  //led 핀 번호 설절

void setup() {
  pinMode(buzzerPin, OUTPUT);  //buzzerPin 을 출력으로 설정
}

void loop() {
  digitalWrite(buzzerPin, HIGH);  //buzzerPin 에 HIGH 값 쓰기
  delay(500);                     // 0.5 초 기다리기
  digitalWrite(buzzerPin, LOW);   //buzzerPin 에 LOW 값 쓰기
  delay(1000);                    // 1 초 기다리기
}</code>
</pre>
### 결과

https://github.com/seongwoo02/24_SmartDevice/assets/91441058/6a2d160a-4b02-4d7b-8d0d-9bff6aab6faa

## 능동 부저 Subcriber
### 코드
<pre>
<code>#include &lt;WiFi.h&gt;
#include &lt;PubSubClient.h&gt;

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "ssid";
const char* password = "password";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;
const char* mqttTopic = "user1/esp32/buzzer";  // 사용자에 맞게 변경
const int buzzerPin = 2;                       // 부저에 연결된 GPIO 핀 번호

WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);

  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop();  //MQTT 클라이언트를 유지하기 위해 호출
}

void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for (int i = 0; i < length; i++) {
    Serial.print((char)payload[i]);
  }
  Serial.println();

  if (strcmp(topic, mqttTopic) == 0) {
    if (payload[0] == '1') {
      // 부저를 켜는 코드 작성
      digitalWrite(buzzerPin, HIGH);
    } else if (payload[0] == '0') {
      // 부저를 끄는 코드 작성
      digitalWrite(buzzerPin, LOW);
    }
  }
}

void reconnect() {
  while (!client.connected()) {
    Serial.print("Connectingto MQTT Broker...");
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    if (client.connect(clientId.c_str())) {
      Serial.println("Connected to MQTT Broker");
      client.subscribe(mqttTopic);
    } else {
      Serial.print("Failed, rc=");
      Serial.print(client.state());
      Serial.println("Retrying in 5 seconds...");
      delay(5000);
    }
  }
}</code>
</pre>
### 과정
* 새로운 대시보드 생성<br>
![새 대시보드 생성](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/595fa504-6626-411d-aa4b-a110bdb87c67)<br>
* 패널 생성<br>
![부저 패널 생성](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/32ed6c36-63aa-4b02-8b5c-c76cf6613827)<br>
* 패널 설정<br>
![부저 패널 설정](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/400e31c5-5112-4b84-95ad-fe74f261459a)<br>
* 스위치 OFF<br>
![스위치 오프](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/cf51231b-1b2e-4bc4-9d2b-cb34149eb1fa)<br>
* 스위치 ON<br>
![스위치 온](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/e254504a-3d9f-48b9-ad67-d0ef400fa054)<br>
# 후기
MQTT에 대해 배우고 실습을 진행하면서 발생한 오류들을 찾아보면서 많은 것을 배울 수 있었다.