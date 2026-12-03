# iot_mini_project_m32_group2

โค้ด esp32

#define BLYNK_TEMPLATE_ID "ใส่_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "Smart Parking"
#define BLYNK_AUTH_TOKEN "ใส่_AUTH_TOKEN"

#define BLYNK_PRINT Serial

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// ---------------- WiFi ----------------
char ssid[] = "ชื่อ_WiFi";
char pass[] = "รหัส_WiFi";

// ---------------- OLED ----------------
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

Adafruit_SSD1306 display(
  SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1
);

// ---------------- HC-SR04 ----------------
#define TRIG1 5
#define ECHO1 18

#define TRIG2 17
#define ECHO2 19

// ---------------- LED ----------------
#define GREEN1 25
#define RED1   26

#define GREEN2 27
#define RED2   14

// ระยะตรวจจับรถ (cm)
const float DETECT_DISTANCE = 12.0;

// ---------------- Blynk ----------------
BlynkTimer timer;

// ---------------- วัดระยะ ----------------
float measureDistance(int trig, int echo) {
  digitalWrite(trig, LOW);
  delayMicroseconds(3);

  digitalWrite(trig, HIGH);
  delayMicroseconds(10);
  digitalWrite(trig, LOW);

  unsigned long duration = pulseIn(echo, HIGH, 25000);

  if (duration == 0) {
    return -1; // อ่านค่าไม่ได้
  }

  return duration * 0.0343 / 2.0;
}

// ---------------- OLED ----------------
void showOLED(bool car1, bool car2,
              float d1, float d2) {

  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);

  display.setTextSize(1);
  display.setCursor(0, 0);
  display.println("SMART PARKING");

  display.drawLine(0, 12, 127, 12, SSD1306_WHITE);

  display.setTextSize(1);
  display.setCursor(0, 18);
  display.print("P1: ");
  display.println(car1 ? "OCCUPIED" : "AVAILABLE");

  display.setCursor(0, 28);
  display.print("Distance: ");
  if (d1 < 0) display.println("ERROR");
  else {
    display.print(d1, 1);
    display.println(" cm");
  }

  display.setCursor(0, 40);
  display.print("P2: ");
  display.println(car2 ? "OCCUPIED" : "AVAILABLE");

  display.setCursor(0, 50);
  display.print("Distance: ");
  if (d2 < 0) display.println("ERROR");
  else {
    display.print(d2, 1);
    display.println(" cm");
  }

  display.display();
}

// ---------------- ตรวจช่องจอด ----------------
void checkParking() {

  float d1 = measureDistance(TRIG1, ECHO1);

  // เว้นช่วงลดการรบกวนคลื่นระหว่างเซนเซอร์
  delay(60);

  float d2 = measureDistance(TRIG2, ECHO2);

  // ถ้าอ่านไม่ได้ ให้ถือว่าช่องไม่พร้อมใช้งาน
  bool car1 = (d1 < 0 || d1 <= DETECT_DISTANCE);
  bool car2 = (d2 < 0 || d2 <= DETECT_DISTANCE);

  // LED ช่อง 1
  digitalWrite(RED1, car1 ? HIGH : LOW);
  digitalWrite(GREEN1, car1 ? LOW : HIGH);

  // LED ช่อง 2
  digitalWrite(RED2, car2 ? HIGH : LOW);
  digitalWrite(GREEN2, car2 ? LOW : HIGH);

  // ส่งสถานะเข้า Blynk
  Blynk.virtualWrite(V0, car1 ? 1 : 0);
  Blynk.virtualWrite(V1, car2 ? 1 : 0);

  // ส่งระยะเข้า Blynk
  Blynk.virtualWrite(V2, d1 < 0 ? 0 : d1);
  Blynk.virtualWrite(V3, d2 < 0 ? 0 : d2);

  // แสดงบน OLED
  showOLED(car1, car2, d1, d2);

  // Serial Monitor
  Serial.println("======================");

  Serial.print("Parking 1: ");
  Serial.println(car1 ? "OCCUPIED" : "AVAILABLE");
  Serial.print("Distance 1: ");
  Serial.println(d1);

  Serial.print("Parking 2: ");
  Serial.println(car2 ? "OCCUPIED" : "AVAILABLE");
  Serial.print("Distance 2: ");
  Serial.println(d2);
}

// ---------------- Setup ----------------
void setup() {

  Serial.begin(115200);

  // Sensor
  pinMode(TRIG1, OUTPUT);
  pinMode(ECHO1, INPUT);
  pinMode(TRIG2, OUTPUT);
  pinMode(ECHO2, INPUT);

  // LED
  pinMode(GREEN1, OUTPUT);
  pinMode(RED1, OUTPUT);
  pinMode(GREEN2, OUTPUT);
  pinMode(RED2, OUTPUT);

  // I2C OLED
  Wire.begin(21, 22);

  // เริ่ม OLED
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("OLED not found");
  } else {
    display.clearDisplay();
    display.setTextColor(SSD1306_WHITE);
    display.setTextSize(1);
    display.setCursor(0, 20);
    display.println("SMART PARKING");
    display.setCursor(0, 35);
    display.println("Starting...");
    display.display();
  }

  // เริ่มต้น LED
  digitalWrite(GREEN1, LOW);
  digitalWrite(RED1, HIGH);
  digitalWrite(GREEN2, LOW);
  digitalWrite(RED2, HIGH);

  // เชื่อม Blynk
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);

  // ตรวจสอบทุก 1 วินาที
  timer.setInterval(1000L, checkParking);
}

// ---------------- Loop ----------------
void loop() {
  Blynk.run();
  timer.run();
}




โค้ดแก้ข้อมุล WiFi blykn  (ข้อมูลสมมุติ)


#define BLYNK_TEMPLATE_ID "TMPL123456"
#define BLYNK_TEMPLATE_NAME "Smart Parking"
#define BLYNK_AUTH_TOKEN "abcd123456789"

char ssid[] = "MyWifi";
char pass[] = "12345678";


 นำ token ที่ได้ไปใส่ในโค้ด esp32

#define BLYNK_AUTH_TOKEN "ใส่รหัสที่คัดลอกมา"
