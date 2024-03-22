## ESP32와 DOIT ESP32 DEVKIT V1
* GPIO(General Purpose Input Output)<BR>
* ESP32 칩은 다양한 기능을 가진 48핀과 함께 제공된다.<BR> 
* DOIT ESP32 DEVKIT V1의 경우 30개의 핀이 노출되어 사용 가능하다.<BR>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/02d64270-1654-4d28-a02e-0d298aae2a0f)<BR>
* ESP32 Devkit은 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39)을 제외한 모든 핀을 디지털 출력 및 아날로그 출력으로 사용할 수 있다.<BR>
* 아두이노와 동일하게 PWM출력을 지원하며, 추가로 DAC(Digital-to-Analog Converter)를 지원한다.<BR>
> PWM - 대역폭을 변경하여 LED 밝기, 모터 회전수 등을 조절함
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

![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/2004c267-49c5-4836-9afc-3c1fbfe7926d)
* ESP32 Devkit에서 아날로그 입력으로 쓸 수 있는 핀은 위 그림과 같다.
* Wi-Fi사용 중인 경우에는 ADC2 채널은 사용할 수 없다.
* ESP32 Devkit에서 아날로그 입력으로 쓸 수 있는 핀은 아래와 같다.
> * ADC1 채널과 GPIO핀
>> ADC1_CHANNEL_0 - GPIO 36<BR>
> ADC1_CHANNEL_1 - GPIO 37<BR>
> ADC1_CHANNEL_2 - GPIO 38<BR>
> ADC1_CHANNEL_3 - GPIO 39<BR>
> ADC1_CHANNEL_4 - GPIO 32<BR>
> ADC1_CHANNEL_5 - GPIO 33<BR>
> ADC1_CHANNEL_6 - GPIO 34<BR>
> ADC1_CHANNEL_7 - GPIO 35<BR>
> * ADC2 채널과 GPIO핀
>> ADC2_CHANNEL_0 - GPIO 4<BR>
> ADC2_CHANNEL_1 - GPIO 0<BR>
> ADC2_CHANNEL_2 - GPIO 2<BR>
> ADC2_CHANNEL_3 - GPIO 15<BR>
> ADC2_CHANNEL_4 - GPIO 13<BR>
> ADC2_CHANNEL_5 - GPIO 12<BR>
> ADC2_CHANNEL_6 - GPIO 14<BR>
> ADC2_CHANNEL_7 - GPIO 27<BR>
> ADC2_CHANNEL_8 - GPIO 25<BR>
> ADC2_CHANNEL_9 - GPIO 26<BR>
## ESP32 외장 LED 실습
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/59d64166-8730-4e2c-80c9-55b0303cae0a)<BR>
* 위 그림같이 외장 LED를 ESP32에 연결한다.<BR>
* 외장 LED 점멸 코드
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


* 서서히 켜지고 꺼지는 외장 LED 코드
<PRE>
<CODE>const int led_Pin = 4;  // 4는 GPIO4

void setup() {
  pinMode(led_Pin, OUTPUT);  // led_Pin을 출력으로 설정
}

void loop() {
  // LED밝기 증가
  for (int i = 0; i <=255; i++) {
    analogWrite(led_Pin, i); // PWM으로 LED밝기 변경
    delay(15);
  }
  // LED밝기 감소
  for (int i = 255; i >=0; i--) {
    analogWrite(led_Pin, i); // PWM으로 LED밝기 변경
    delay(15);
  }
}</CODE>
</PRE>
* 위 코드를 입력한 후 실행을 하면 아래 영상과 같이 외장 LED가 서서히 켜지고 꺼진다.<BR>

https://github.com/seongwoo02/24_SmartDevice/assets/91441058/e382a8f2-557c-440e-8cb2-8937d4939330

## 버튼을 이용하여 외장 LED 제어
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/92786d48-c7b4-4afb-b194-e3ff033e119d)<BR>
* 위 그림과 같이 버튼과 외장 LED를 ESP32에 연결한다.<BR>
* 코드
<PRE>
<CODE>const int buttonPin = 33; // 버튼 핀의 번호
const int ledPin = 4; // LED의 핀 번호
int buttonState = 0; // 버튼 상태를 읽기 위한 변수

void setup() {
  pinMode(ledPin, OUTPUT); // LED핀을 출력모드로 설정
  pinMode(buttonPin, INPUT); // 푸쉬 버튼 핀을 입력으로 초기화
}

// loop 함수는 전원이 꺼질때까지 계속해서 실행
void loop() {
  // 버튼의 상태를 읽는다.
  buttonState = digitalRead(buttonPin);
  // 버튼이 눌렸는지 확인한다. 눌렸다면 buttonState는 LOW
  if (buttonState == LOW) {
    // LED 켜기
    digitalWrite(ledPin, HIGH);
  } else {
    // LED 끄기
    digitalWrite(ledPin, LOW);
  }
}</CODE>
</PRE>
* 위 코드를 입력한 후 실행을 하면 아래 영상과 같이 버튼을 누르면 외장 LED가 켜지고 버튼을 안 누르면 꺼진다.<BR>

https://github.com/seongwoo02/24_SmartDevice/assets/91441058/5c99cdd2-89a8-430a-a5d1-d842b15a3d12

## 가변저항을 이용해 외장 LED 제어
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/a2c51c03-222c-4dc8-b574-b7fbe0dbb876)
* 위 그림같이 가변저항과 외장 LED를 ESP32에 연결한다.<BR>
* 코드
<PRE>
<CODE>const int potPin = 34;  // 가변저항 모듈은 GPIO 34(아날로그 ADC1_CH6)에 연결
const int ledPin = 4;   // LED 모듈은 GPIO 4에 연결
int potValue = 0;       // 가변저항 값을 저장하기 위한 변수

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(potPin, INPUT);
}

// loop 함수는 전원이 꺼질때까지 계속해서 실행
void loop() {
  // 가변저항 값을 읽음
  potValue = analogRead(potPin);
  analogWrite(ledPin, map(potValue, 0, 4095, 0, 255));
  delay(500);
}</CODE>
</PRE>
* 위 코드를 입력한 후 실행을 하면 아래 영상과 다이얼을 오른쪽으로 돌리면 외장 LED가 밝아지고 왼쪽으로 돌리면 외장 LED가 어두워진다.<BR>

https://github.com/seongwoo02/24_SmartDevice/assets/91441058/f567fa73-ffb5-4fbc-9af2-4c7d4e3337f2

## 후기
ESP32의 구조와 GPIO에 대해 배울 수 있었으며 어떠한 핀이 아날로그 출려과 디지털 출력을 할 수 있는지 배웠다. 하지만 Wi-Fi사용 중에는 ADC2 채널을 사용할 수 없는 것을 배울 때 굳이 왜 이렇게 만들었는지 궁금했다. 그리고 PWM과 DAC의 차이점에 대해 알게 되었고 어떠한 경우에 사용하는지도 알게 되었다. 이번 실습을 하면서 별다른 오류가 발생하지 않아서 생각보다 원활하게 실습을 진행했던 것 같다.