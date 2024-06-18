# JSON
## JSON(JavaScript Object Notation)이란
* 데이터를 구조화하기 위한 경량 데이터 교환 형식이다.
* JSON은 사람이 읽기 쉽고, 기계가 파싱하고 생성하기 용이한 텍스트 형식이다.
## JSON의 특징
* 경량성 - JSON은 데이터를 구조화하기 위한 간결한 형식이다. XML보다 간결하고 직관적이다.
* 사람이 읽기 쉬움 - JSON은 사람이 읽고 이해하기 쉽다. 이는 디버깅과 데이터 조작을 더 쉽게 만든다.
* 데이터 교환 - JSON은 웹 애플리케이션과 서버 간 데이터 교환에 널리 사용된다.
* 언어 독립성 - JSON은 대부분의 프로그래밍 언어에서 쉽게 파싱하고 생성할 수 있다.
## JSON 사용 사례
* 웹 애플리케이션 - 클라이언트와 서버 간 데이터 교환
* 설정 파일 - 애플리케이션 설정을 저장하는 데 사용
* 데이터 저장소 - NoSQL 데이터베이스에서 데이터 저장
# NODE-RED
## NODE-RED란
* 시각적인 프로그래밍 도구로, 주로 사물인터넷(IoT) 애플리케이션을 개발하는 데 사용된다.
* Node.js 기반으로 만들어졌으며, 이벤트 기반의 플로우(flow)를 사용하여 장치, API 및 온라인 서비스 간의 데이터를 쉽게 연결하고 조작할 수 있다.
## NODE-RED의 특징
* 플로우 기반 프로그래밍 - 사용자는 브라우저 기반의 시각적 에디터를 통해 블록(노드)을 끌어다 놓아 플로우를 생성한다. 각 노드는 특정 작업을 수행하며, 노드 간의 연결을 통해 데이터 흐름을 정의한다.
* 확장성 - Node-RED는 다양한 노드 패키지를 제공하며, 필요에 따라 사용자 정의 노드를 추가할 수 있다. 커뮤니티가 제공하는 다양한 플러그인과 라이브러리를 통해 기능을 확장할 수 있다.
* Node.js 기반 - Node-RED는 Node.js 위에서 실행되기 때문에, JavaScript를 사용하여 노드를 작성할 수 있으며, Node.js의 모듈을 쉽게 활용할 수 있다.
* IoT 지원 - Node-RED는 MQTT, HTTP, WebSockets 등 다양한 프로토콜을 지원하여 IoT 장치와의 통합이 용이하다.
* 시각적 디버깅 - 흐름을 따라가면서 데이터를 실시간으로 확인하고 디버깅할 수 있는 기능을 제공한다.
## NODE-RED 사용 사례
* 사물인터넷(IoT) 시스템 - 다양한 IoT 장치와 센서에서 데이터를 수집하고, 이를 처리하여 다른 장치나 클라우드 서비스로 전송한다.
* API 통합 및 자동화 - 서로 다른 API를 연결하고 자동화된 워크플로우를 구축한다.
* 스마트 홈 - 집안의 다양한 스마트 장치를 제어하고 자동화된 작업을 설정한다.
* 데이터 시각화 및 모니터링 - 실시간 데이터를 시각화하고 모니터링 대시보드를 구축한다.
# 실습
## JSON 디코딩
### 과정
* https://arduinojson.org/v6/assistant/#/ 사이트에서 Processor와 Mode, Input type 설정<br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/0e8e74da-c5e9-4db4-bddf-1c190291ce13)<br>
* 샘플 json 데이터 입력<br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/51894978-ee2b-41d9-b55b-4f17685dfae8)<br>
* 권장 버퍼 크기 확인<br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/b9170618-d40a-4875-9c05-36a4592a789b)<br>
### 코드
```c++
#include <ArduinoJson.h>
void setup() {
  // Initialize serial port
  Serial.begin(115200);
  while (!Serial) continue;
  delay(3000);
  // JSON 문서 할당
  //
  // 괄호 안의 200은 메모리 풀의 용량(바이트)입니다.
  // JSON 문서와 일치하도록 이 값을 변경하는 것을 잊지 마십시오.
  // https://arduinojson.org/v6/assistant 를 사용하여 용량을 계산합니다.
  StaticJsonDocument<256> doc;
  // StaticJsonDocument<N>은 스택에 메모리를 할당합니다.
  // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
  // DynamicJsonDocument doc(200);
  // JSON 입력 문자열.
  char json[] = R"rawliteral({
    "token_type":"bearer",
    "access_token":"c281d73b097",
    "expires_in":43199,
    "refresh_token":"0a0c90af08f",
    "refresh_token_expires_in":5184000,
    "scope":"account_email profile"
  })rawliteral";
  Serial.println(json);
  // Deserialize the JSON document
  DeserializationError error = deserializeJson(doc, json);
  // Test if parsing succeeds.
  if (error) {
    Serial.print(F("deserializeJson() failed: "));
    Serial.println(error.f_str());
    return;
  }
  // Fetch values.
  const char* access_token = doc["access_token"];
  const char* refresh_token = doc["refresh_token"];
  long expires_in = doc["expires_in"];
  // Print values.
  Serial.print("Access token : ");
  Serial.println(access_token);
  Serial.print("Refresh token : ");
  Serial.println(refresh_token);
  Serial.print("Expire time : ");
  Serial.println(expires_in);
}
void loop() {
  // not used in this example
}
```
### 결과
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/fdcfb1fa-ef0f-4bf2-9e53-8b48cec68c2f)
## JSON 인코딩
### 과정
* https://arduinojson.org/v6/assistant/#/ 사이트에서 필요한 버퍼 크기 계산<br>
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/94261c4e-d217-418d-be68-db36fe93da5a)<br>
* 나머지는 위에 있는 실습과 동일
### 코드
```c++
#include <ArduinoJson.h>

void setup() {
  // Initialize Serial port
  Serial.begin(115200);
  while (!Serial) continue;

  delay(3000);

  // JSON 문서 할당
  //
  // 괄호 안의 200은 이 문서에 할당된 RAM입니다.
  // 요구 사항에 맞게 이 값을 변경하는 것을 잊지 마십시오.
  // https://arduinojson.org/v6/assistant를 사용하여 용량을 계산합니다.
  StaticJsonDocument<256> doc;

  // StaticJsonObject는 스택에 메모리를 할당하고,
  // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
  //
  // DynamicJsonDocument doc(200);

  // 문서에 값 추가
  doc["object_type"] = "text";
  doc["text"] = "텍스트 영역입니다. 최대 " + String(200) + "자 표시 가능합니다.";

  doc["link"]["web_url"] = "https://developers.kakao.com";
  doc["link"]["mobile_web_url"] = "https://developers.kakao.com";

  doc["button_title"] = "바로 확인";

  String jsonString;
  String jsonPretyString;

  // 최소화된 JSON을 생성하여 직렬 포트로 보냅니다.
  //
  serializeJson(doc, jsonString);
  Serial.println(jsonString);
  // The above line prints:
  /*
   { "object_type": "text", "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.", "link": { "web_url": "https://developers.kakao.com", "mobile_web_url": "https://developers.kakao.com" }, "button_title": "바로 확인" }
  */

  // Start a new line
  Serial.println();

  // prettified JSON을 생성하고 직렬 포트로 보냅니다.
  //
  serializeJsonPretty(doc, jsonPretyString);
  Serial.println(jsonPretyString);
  /*
   {
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
  */
}

void loop() {
  // not used in this example
}
```
### 결과
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/9435898f-e6ba-46f9-991b-a29c23ffc3b1)
## Chap11 토양 센서 값 응용
### 코드
```c++
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const String rest_api_key = "REST API KEY";
String access_token = "Access token";
String refresh_token = "Refresh token";

#define MsgSendInterval 3600  // 60 * 60 초, 즉 한시간 간격으로 전송
long timeout = 3600;          //시간을 초로 나타냄
int sensorValue = 0;
int sensorPin = 34;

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
    if (isAccessTokenExpired() == true) {
      if (update_access_token() == false) {
        Serial.println("Access token update failed");
      }
    }
    sensorValue = analogRead(sensorPin);
    send_message();
    timeout = 0;
  }

  delay(1000);
}


// str문자열에서 start_string와 end_string사이의 문자열을 추출하는 함수
/*
String extract_string(String str, String start_string, String end_string)
{
  int index1 = str.indexOf(start_string) + start_string.length();
  int index2 = str.indexOf(end_string, index1);
  String value = str.substring(index1, index2);
  return value;
}
*/

bool isAccessTokenExpired() {
  HTTPClient http;
  bool returnVal = true;

  StaticJsonDocument<100> doc;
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
      // Deserialize the JSON document
      DeserializationError error = deserializeJson(doc, payload);
      long expire_time = doc["expires_in"];
      Serial.println(expire_time);
      if (expire_time > 0) {
        returnVal = false;
      } else {
        returnVal = true;
      }
    }
  } else {
    Serial.printf("[HTTP] GET... failed, error: %s\n",
                  http.errorToString(httpCode).c_str());
  }
  http.end();
  return returnVal;
}

void send_message() {
  HTTPClient http;

  StaticJsonDocument<300> doc;

  String url = "https://kapi.kakao.com/v2/api/talk/memo/default/send";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }

  http.addHeader("Authorization", "Bearer " + access_token);
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");

  int http_code;
  /* 카카오톡 default 템플릿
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
  doc["object_type"] = "text";
  doc["text"] = "토양 센서 값 :" + String(sensorValue);
  //doc["link"]["web_url"] = "https://www.naver.com";
  JsonObject obj = doc.createNestedObject();
  doc["link"] = obj;

  String data;
  // Generate the minified JSON and send it to the Serial port.
  //
  serializeJson(doc, data);
  Serial.println(data);

  http_code = http.POST("template_object=" + data);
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
  StaticJsonDocument<400> doc;

  String url = "https://kauth.kakao.com/oauth/token";
  String nrefresh_token = "";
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

    // Deserialize the JSON document
    DeserializationError error = deserializeJson(doc, response);

    const char* atoken = doc["access_token"];
    const char* rtoken = doc["refresh_token"];

    Serial.print("Access token : ");
    Serial.println(atoken);
    Serial.print("New refresh token : ");
    Serial.println(rtoken);

    access_token = atoken;
    //만료 1개월전부터 갱신되므로 data가 없을 수도 있음
    if (rtoken != NULL) {
      refresh_token = rtoken;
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
![image](https://github.com/seongwoo02/24_SmartDevice/assets/91441058/221ff41d-ae40-4b8c-a4f2-37fb03ea3195)