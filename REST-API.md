# REST API
## REST(Representational State Transfer) API란
* 아키텍처 스타일을 따르는 애플리케이션 프로그래밍 인터페이스 (API)를 의미한다.
* REST API는 웹 애플리케이션의 클라이언트와 서버 사이의 상호작용을 규정하고, 웹 서비스를 쉽게 확장하고 유지 관리할 수 있도록 돕는다.
* REST는 HTTP를 사용하여 리소스를 관리하는 간단하고 유연한 방식이다.
# 실습
## 토양 센서 값 읽기
### 하드웨어 연결
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/b88bc49a-49ee-4bf0-8798-88f2c644a8ff)<br>
### 코드
```c++
/*
# 0 ~1500 건조한 토양
# 1500~2000 정상 습토
# 2000이상 물속
*/
const int soilSensorPin = 34;
void setup() {
  Serial.begin(115200);
}
void loop() {
  Serial.print("토양 습도 센서 값:");
  Serial.println(analogRead(soilSensorPin));
  delay(1000);
}
```
### 결과
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/27908a11-eb94-416d-a14c-daebcd883af0)
## 토양 센서 값을 카카오톡으로 보내기
### 순서
1. 카카오톡 개발자 사이트 가입
2. 앱 등록 및 정보설정
> 앱등록 후 REST API키 복사<br>
Web플랫폼 등록<br>
카카오톡 로그인 활성화<br>
Redirect URL에 “https://www.example.com/oauth”를 저장<br>
“동의항목” 메뉴 -> “카카오톡 메시지 전송” 항목 설정<br>
“선택 동의”로 선택 저장<br>
3. Access 토큰 발급 받기
> 카카오 로그인 요청<br>
동의하기 화면에서 동의하고 계속하기<br>
Redirect URI로 인가 코드(Authorization code) 전달받기<br>
Refresh 토큰 및 Access 토큰 받기<br>
### 과정
* 'https://developers.kakao.com/' 카카오톡 개발자 사이트 가입<br>
* 앱 등록 및 정보설정<br>
<img width="1280" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/fcb7b0ca-c3b9-4a5a-b8d8-b05a82348163"><br>
* REST API키 복사하기<br>
<img width="957" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/e1f355f9-1432-4e02-9d5e-b192456feada"><br>
* Web 플랫폼 등록 및 사이트 도메인 등록<br>
<img width="527" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/fba39e45-ff5b-4cfb-a88d-9b1b3cc29f23"><br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/b7087afe-6c08-435c-be22-80c03a4f0462)<br>
* 카카오톡 로그인 활성화 및 Redirect URL에 “https://www.example.com/oauth”를 저장<br>
<img width="614" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/ffafd074-270f-4015-b84a-7e7cbabd2a49"><br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/8eadf684-0b86-4f5f-b6d0-59e2332ad816)<br>
* “카카오톡 메시지 전송” 항목 설정에서 “선택 동의”로 선택 저장<br>
<img width="956" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/71bc39e0-ed27-4255-b804-20251584aecb"><br>
<img width="499" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/85c46ae1-4836-4fae-9446-69b198918c8b"><br>
* Authorization code 발급 및 복사
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/0582d949-b1ef-45cb-b9b6-bb9e880b67f4)<br>
* Access 토큰 발급 받기 (cmd curl명령어 입력)
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/9d67f185-f4a5-4664-b29d-187ef461cf7f)<br>
<img width="724" alt="image" src="https://github.com/seongwoo02/24_SmartDevice/assets/91441058/afe3d3f1-3778-491d-8c9d-6bf7a0d2902d"><br>
* REST API키와 Access token, Refresh token을 밑에 코드에 입력하면 된다.
### 코드
```c++
#include <WiFi.h>
#include <HTTPClient.h>

const char *ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char *password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const String rest_api_key = "REST API KEY";
String access_token = "Access token";
String refresh_token = "Refresh token";

#define MsgSendInterval 3600  // 60 * 60 초, 즉 한시간 간격으로 전송
long timeout = 3600;          //시간을 초로 나타냄
int sensorValue = 0;
int sensorPin = 34;  // 토양 습도 센서 핀

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);
  Serial.println("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(1000);
  }
  Serial.print("\nConnected to WiFi : ");
  Serial.println(WiFi.localIP());
}
void loop() {
  if (timeout++ > MsgSendInterval)  // 1시간(60 * 60)에 1번씩 전송
  {
    if (isAccessTokenExpired() == true) {    //access token 만료 여부 확인
      if (update_access_token() == false) {  // access token 재발급
        Serial.println("Access token update failed");
      }
    }
    sensorValue = analogRead(sensorPin);  //토양 센서값 읽기
    send_message();
    timeout = 0;
  }

  delay(1000);
}


// str문자열에서 start_string와 end_string사이의 문자열을 추출하는 함수
String extract_string(String str, String start_string, String end_string) {
  int index1 = str.indexOf(start_string) + start_string.length();
  int index2 = str.indexOf(end_string, index1);
  String value = str.substring(index1, index2);
  return value;
}

bool isAccessTokenExpired() {
  HTTPClient http;
  bool returnVal = true;
  /*
curl -v -X GET "https://kapi.kakao.com/v1/user/access_token_info" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}"
*/
  if (!http.begin("https://kapi.kakao.com/v1/user/access_token_info")) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);

  int httpCode = http.GET();

  // httpCode will be negative on error
  if (httpCode > 0) {
    // file found at server
    if (httpCode == HTTP_CODE_OK) {
      String payload = http.getString();
      Serial.println(payload);
      String expireT = extract_string(payload, "\"expires_in\":", ",");
      Serial.println(expireT.toInt());
      if (expireT.toInt() > 0) {
        returnVal = false;
      } else {
        returnVal = true;
      }
    }
  } else {
    Serial.printf("[HTTP] GET... failed, error: %s\n", http.errorToString(httpCode).c_str());
  }
  http.end();
  return returnVal;
}

void send_message() {
  HTTPClient http;
  String url = "https://kapi.kakao.com/v2/api/talk/memo/default/send";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");

  int http_code;
  /*
   template_object={
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
    */
  String data = String("template_object={") + String("\"object_type\": \"text\",") + String("\"text\": \"") + String("토양 센서 값 :") + String(sensorValue) +  //토양 센서 값
                String("\",\"link\": {}}");                                                                                                                     //link가 없으면 오류메세지 받음
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
  }

  http.end();
}

/*
curl -v -X POST "https://kauth.kakao.com/oauth/token" \
 -H "Content-Type: application/x-www-form-urlencoded" \
 -d "grant_type=refresh_token" \
 -d "client_id=${REST_API_KEY}" \
 -d "refresh_token=${USER_REFRESH_TOKEN}"
*/
bool update_access_token() {
  HTTPClient http;
  bool retVal = false;

  String url = "https://kauth.kakao.com/oauth/token";
  String new_refresh_token = "";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");
  int http_code;
  String data = "grant_type=refresh_token&client_id=" + rest_api_key + "&refresh_token=" + refresh_token;
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
    access_token = extract_string(response, "{\"access_token\":\"", "\"");
    new_refresh_token = extract_string(response, "\"refresh_token\":\"", "\"");
    //만료 1개월전부터 갱신되므로 data가 없을 수도 있음
    if (new_refresh_token != "") {
      refresh_token = new_refresh_token;
    }
    retVal = true;
  } else {
    retVal = false;
  }
  http.end();
  return retVal;
}
```
### 결과
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/a81c6d7c-de99-48e4-bb0c-74c850fde1e2)
