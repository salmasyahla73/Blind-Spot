#define BLYNK_TEMPLATE_ID "TMPL6bEABcvWx"
#define BLYNK_TEMPLATE_NAME "sensor jarak"
#define BLYNK_AUTH_TOKEN "4G_u2vsqvWRyYfpBBNrU237CLOr1ONNz"  // Ganti dengan token Blynk yang sesuai

#include <WiFi.h>
#include <PubSubClient.h>
#include <BlynkSimpleEsp32.h>

// Pin konfigurasi
#define TRIG_PIN 23
#define ECHO_PIN 22
#define BUZZER_PIN 19
#define LED_PIN 5

// WiFi configuration
const char* ssid = "salma syahla";  // Ganti dengan SSID WiFi kamu
const char* password = "salmacantik";  // Ganti dengan password WiFi kamu

// MQTT Broker configuration
const char* mqtt_server = "broker.hivemq.com";  // Ganti dengan broker yang kamu pilih
const int mqtt_port = 1883;  // Port broker MQTT
const char* mqtt_topic = "sensor/jarak";  // Topik untuk mengirimkan data jarak

WiFiClient espClient;
PubSubClient mqttClient(espClient);

void setup() {
  Serial.begin(115200);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(LED_PIN, OUTPUT);

  // Setup Wi-Fi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi...");
  }
  Serial.println("Connected to WiFi");

  // Setup Blynk
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, password);

  // Setup MQTT
  mqttClient.setServer(mqtt_server, mqtt_port);
  mqttClient.setCallback(mqttCallback);
}

void loop() {
  if (!mqttClient.connected()) {
    reconnect();  // Jika tidak terhubung, coba untuk terhubung kembali
  }
  mqttClient.loop();

  // Mengukur jarak dengan sensor ultrasonik
  long duration, distance;
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  duration = pulseIn(ECHO_PIN, HIGH);
  
  // Hitung jarak
  distance = (duration / 2) / 29.1;

  // Menampilkan jarak di Serial Monitor
  Serial.print("Jarak: ");
  Serial.print(distance);
  Serial.println(" cm");

  // Kirim data jarak ke Blynk (V3)
  Blynk.virtualWrite(V3, distance);

  // Kirim data jarak ke MQTT
  String payload = String(distance);
  mqttClient.publish(mqtt_topic, payload.c_str());

  // Kirim status LED dan buzzer
  if (distance >= 45 && distance <= 100) {
    Serial.println("Distance is between 45 and 100 cm, turning on LED and buzzer");
    digitalWrite(LED_PIN, HIGH);  // Menyalakan LED fisik
    digitalWrite(BUZZER_PIN, HIGH);  // Menyalakan buzzer
    Blynk.virtualWrite(V4, 255);  // Menyalakan LED di aplikasi Blynk
  } else {
    digitalWrite(LED_PIN, LOW);  // Mematikan LED fisik
    digitalWrite(BUZZER_PIN, LOW);  // Mematikan buzzer
    Blynk.virtualWrite(V4, 0);  // Mematikan LED di aplikasi Blynk
  }

  delay(100); // Tunggu sebentar sebelum pengukuran berikutnya
}

void reconnect() {
  while (!mqttClient.connected()) {
    Serial.print("Attempting MQTT connection...");
    if (mqttClient.connect("ESP32_Sender")) {
      Serial.println("connected");
      mqttClient.subscribe(mqtt_topic);  // Subscribe ke topik
    } else {
      Serial.print("failed, rc=");
      Serial.print(mqttClient.state());
      Serial.println(" try again in 5 seconds");
      delay(5000);
    }
  }
}

// Callback ketika menerima pesan MQTT
void mqttCallback(char* topic, byte* payload, unsigned int length) {
  // Menangani pesan yang diterima
  payload[length] = '\0';  // Menambahkan karakter null terminator
  String message = String((char*)payload);

  Serial.print("Received message: ");
  Serial.println(message);

  // Kamu bisa menambahkan kode untuk menangani pesan yang diterima, misalnya mengubah status LED/buzzer
}
