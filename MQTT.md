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
