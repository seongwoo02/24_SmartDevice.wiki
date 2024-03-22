## ESP32와 DOIT ESP32 DEVKIT V1
* GPIO(General Purpose Input Output)<BR>
* ESP32 칩은 다양한 기능을 가진 48핀과 함께 제공된다.<BR> 
* DOIT ESP32 DEVKIT V1의 경우 30개의 핀이 노출되어 사용 가능하다.<BR>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/02d64270-1654-4d28-a02e-0d298aae2a0f)<BR>
* ESP32 Devkit은 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39)을 제외한 모든 핀을 디지털 출력 및 아날로그 출력으로 사용할 수 있다.<BR>
* 아두이노와 동일하게 PWM출력을 지원하며, 추가로 DAC(Digital-to-Analog Converter)를 지원한다.<BR>
> PWM 대역폭을 변경하여 LED 밝기, 모터 회전수 등을 조절함
* DAC
> * 출력방식 - 아날로그 출력
> * 지원 핀 - 25, 26
> * 해상도 - 8bit
> * 출력 값 범위 - 0~255
> * 출력 대역폭 - 낮음(평균적으로 몇 kHz 이하)
> * 용도 - 정확한 값을 제공하며, 오디오 출력, 전압 제어 등에 사용
> * 함수 - dacWrite()
* PWM
> * 출력방식 - 디지털 출력
> * 지원 핀 - 0-19, 21-23, 25-27, 32-33
> * 해상도 - 1~16bit
> * 출력 값 범위 - 해상도 값에 따라 달라짐
> * 출력 대역폭 - 높음(평균적으로 몇 kHz에서 수십 kHz 이상)
> * 용도 - LED 밝기 제어, 모터 속도 제어 등에 사용
> * 함수 - ledcWrite(), analogWrite()
## ESP32 외장 LED 점멸
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/59d64166-8730-4e2c-80c9-55b0303cae0a)<BR>
* 위 그림같이 외장 LED를 ESP32에 연결한다.<BR>
* 코드
<PRE>
<CODE>const int led_Pin = 4;  // 외장 LED 핀 번호 설정

void setup() {
  pinMode(led_Pin, OUTPUT);  // led_Pin을 출력으로 설정
}

void loop() {
  digitalWrite(led_Pin, HIGH);  // led_Pin에 HIGH값 입력
  delay(1000);                  // 1초 딜레이주기
  digitalWrite(led_Pin, LOW);   // led_Pin에 LOW값 입력
  delay(1000);                  // 1초 딜레이주기
}</CODE>
</PRE>
* 위 코드를 입력한 후 실행을 하면 아래 영상과 같이 외장 LED가 점멸한다.<BR>

https://github.com/seongwoo02/24_SmartDevice/assets/91441058/f7b2d9f4-68dc-43bd-a760-ad5638fa2ab2

