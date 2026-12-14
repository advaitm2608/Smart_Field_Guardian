/* SMART FIELD GUARDIAN - STEP 7 (buzzer alarm + new melody), includes all earlier steps
   Board: ESP32 Dev Module, Serial Monitor 115200 baud
   Distance <= 7 cm -> the tune plays (and repeats) until the object moves away. */

#include <DHT.h>
#include <LiquidCrystal.h>

#define DHTPIN 4
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);
unsigned long lastDht = 0;
float temperature = 0, humidity = 0;
bool dhtOK = false;

LiquidCrystal lcd(32, 33, 25, 26, 27, 14);   // RS, E, D4, D5, D6, D7
unsigned long lastLcd = 0;

#define CONTRAST_PIN 5                 // LCD pin 3 (V0) is wired to D5
#define CONTRAST_CH  0                 // PWM channel 0 -> timer 0 (20 kHz)
const int CONTRAST_DEFAULT = 100;      // 0 to 255: bigger = fainter, smaller = darker
int contrast = CONTRAST_DEFAULT;

#define LDR_PIN 34
unsigned long lastLdr = 0;
int light = 0;

#define SERVO_PIN 13
#define SERVO_CH  4                    // PWM channel 4 -> timer 2 (50 Hz)

// ---- Settings you can change (use your Step 3 readings) ----
const int  BRIGHT_ON  = 2500;   // above this = too bright, close the shade
const int  BRIGHT_OFF = 2000;   // below this = fine, open the shade
const int  OPEN_ANGLE  = 0;
const int  SHADE_ANGLE = 90;
const bool SHADE_WHEN_BRIGHT = true;  // false = shade closes when the LDR is COVERED

bool shadeClosed = false;

#define TRIG_PIN 18
#define ECHO_PIN 19                    // Echo -> pot pin A, pot wiper -> D19, pot pin B -> GND
unsigned long lastDist = 0;
long distanceCm = -1;

// ---- Buzzer ----
#define BUZZER_PIN 23
#define BUZZER_CH  6                   // PWM channel 6 -> timer 3 (its own timer)
const bool BUZZER_ACTIVE = false;      // from the Step 7 test: true = active, false = passive
const int  ALARM_CM   = 7;             // distance <= this -> the tune plays
bool alarmOn = false;

// LCD pages: 0 = DHT11, 1 = light + shade, 2 = HC-SR04
const int NUM_PAGES = 3;
int page = 0;
unsigned long lastPage = 0;

// Move servo: angle 0-180 -> pulse 500-2400 us -> PWM duty (14-bit, 50 Hz)
void servoWrite(int angle) {
  angle = constrain(angle, 0, 180);
  int us = 500 + (angle * 1900L) / 180;
  int duty = (us * 16384L) / 20000;
  ledcWrite(SERVO_PIN, duty);
}

int readLight() {
  long sum = 0;
  for (int i = 0; i < 10; i++) {
    sum += analogRead(LDR_PIN);
    delay(2);
  }
  return sum / 10;               // average of 10 readings = steadier
}

long readDistanceCm() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);        // send a 10 microsecond pulse
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000);   // wait up to 30 ms for the echo
  if (duration < 100) return -1;                     // too short = noise, treat as no echo
  return duration * 0.0343 / 2;                      // microseconds to cm
}

void setContrast(int v) {
  contrast = constrain(v, 0, 255);
  ledcWrite(CONTRAST_PIN, contrast);
  Serial.print("[LCD] Contrast = ");
  Serial.println(contrast);
}

// Type a number (0-255), or + or -, in the Serial Monitor and press Enter
void handleSerial() {
  if (!Serial.available()) return;
  String s = Serial.readStringUntil('\n');
  s.trim();
  if (s == "+") setContrast(contrast + 5);
  else if (s == "-") setContrast(contrast - 5);
  else if (s.length() > 0 && isDigit(s[0])) setContrast(s.toInt());
}

void showLines(const char* l1, const char* l2) {
  char a[17], b[17];
  snprintf(a, sizeof(a), "%-16s", l1);   // pad to 16 characters so old text is erased
  snprintf(b, sizeof(b), "%-16s", l2);
  lcd.setCursor(0, 0);
  lcd.print(a);
  lcd.setCursor(0, 1);
  lcd.print(b);
}

// ---------------- BUZZER FUNCTIONS ----------------
// Note frequencies in Hz (named NOTE_xxx so they never clash with the ESP32 pin names A4, A5, D5 ...)
#define NOTE_F4  349
#define NOTE_G4  392
#define NOTE_A4  440
#define NOTE_AS4 466
#define NOTE_C5  523
#define NOTE_D5  587
#define NOTE_F5  698
#define NOTE_G5  784
#define NOTE_A5  880
#define NOTE_AS5 932

// The tune (passive buzzer). melody[] = note frequencies in Hz (0 = silent rest).
// Every note lasts the same time (NOTE_MS), followed by a short gap (NOTE_GAP_MS).
const int melody[] = {
  NOTE_A4,0,NOTE_A4,NOTE_A4,NOTE_C5,0,NOTE_AS4,NOTE_A4,
  NOTE_G4,0,NOTE_G4,NOTE_AS5,NOTE_A5,NOTE_AS5,NOTE_A5,NOTE_AS5,
  NOTE_G4,0,NOTE_G4,NOTE_AS5,NOTE_A5,NOTE_AS5,NOTE_A5,NOTE_AS5,

  NOTE_AS4,NOTE_AS4,NOTE_AS4,NOTE_AS4,
  NOTE_AS4,NOTE_AS4,NOTE_AS4,NOTE_AS4,
  NOTE_AS4,NOTE_AS4,NOTE_AS4,NOTE_AS4,
  NOTE_AS4,NOTE_AS4,NOTE_AS4,NOTE_AS4,
  NOTE_AS4,NOTE_AS4,NOTE_AS4,NOTE_AS4,

  NOTE_D5,NOTE_D5,NOTE_D5,NOTE_D5,
  NOTE_C5,NOTE_C5,NOTE_C5,NOTE_C5,
  NOTE_F5,NOTE_F5,NOTE_F5,NOTE_F5,
  NOTE_G5,NOTE_G5,NOTE_G5,NOTE_G5,
  NOTE_G5,NOTE_G5,NOTE_G5,NOTE_G5,
  NOTE_G5,NOTE_G5,NOTE_G5,NOTE_G5,

  NOTE_C5,NOTE_AS4,NOTE_A4,NOTE_F4,
  NOTE_G4,0,NOTE_G4,NOTE_D5,
  NOTE_C5,0,NOTE_AS4,0,
  NOTE_A4,0,NOTE_A4,NOTE_A4,
  NOTE_C5,0,NOTE_AS4,NOTE_A4,

  NOTE_G4,0,NOTE_G4,NOTE_AS5,
  NOTE_A5,NOTE_AS5,NOTE_A5,NOTE_AS5,
  NOTE_G4,0,NOTE_G4,NOTE_AS5,
  NOTE_A5,NOTE_AS5,NOTE_A5,NOTE_AS5,

  NOTE_G4,0,NOTE_G4,NOTE_D5,
  NOTE_C5,0,NOTE_AS4,0,
  NOTE_A4,0,NOTE_A4,NOTE_A4,
  NOTE_C5,0,NOTE_AS4,NOTE_A4,
  NOTE_G4,0,NOTE_G4,NOTE_AS5,
  NOTE_A5,NOTE_AS5,NOTE_A5,NOTE_AS5,
  NOTE_G4,0,NOTE_G4,NOTE_AS5,
  NOTE_A5,NOTE_AS5,NOTE_A5,NOTE_AS5
};
const int NOTE_COUNT = sizeof(melody) / sizeof(melody[0]);   // counts the notes for you

const int NOTE_MS     = 187;           // how long each note lasts (750 / 4)
const int NOTE_GAP_MS = 56;            // silence after each note (same rhythm as your melody code)
const int STARTUP_NOTES = 24;          // start-up plays only the first 24 notes (change to NOTE_COUNT for the whole tune)

void buzzerOff() {
  if (BUZZER_ACTIVE) digitalWrite(BUZZER_PIN, LOW);
  else               ledcWriteTone(BUZZER_PIN, 0);
}

// Play one note and wait for it (used only for the start-up tune)
void playNote(int freq, int ms) {
  ledcWriteTone(BUZZER_PIN, freq);
  delay(ms);
  ledcWriteTone(BUZZER_PIN, 0);
  delay(NOTE_GAP_MS);                  // tiny gap between notes
}

// Start-up tune. Passive buzzer = the melody. Active buzzer cannot change
// pitch, so it gives 3 quick beeps instead.
void playStartupTune() {
  if (BUZZER_ACTIVE) {
    for (int i = 0; i < 3; i++) {
      digitalWrite(BUZZER_PIN, HIGH);
      delay(100);
      digitalWrite(BUZZER_PIN, LOW);
      delay(100);
    }
  } else {
    for (int i = 0; i < STARTUP_NOTES && i < NOTE_COUNT; i++) {
      if (melody[i] == 0) delay(NOTE_MS + NOTE_GAP_MS);   // rest
      else playNote(melody[i], NOTE_MS);
    }
  }
}

// ---- Alarm tune that plays while the object is too close ----
// It runs in small steps (no waiting), so the other sensors keep working and
// the tune stops as soon as the object moves away. The tune repeats while close.
bool tunePlaying = false, inGap = false;
int  noteIdx = 0;
unsigned long noteStart = 0;
const int REPEAT_PAUSE_MS = 600;       // silence between repeats of the tune

void startNote(int i) {
  ledcWriteTone(BUZZER_PIN, melody[i]);    // frequency 0 = silent rest
}

void updateAlarmTune(bool wantPlay, unsigned long now) {
  if (BUZZER_ACTIVE) {                 // active buzzer: fast beeps while close
    digitalWrite(BUZZER_PIN, (wantPlay && (now / 150) % 2 == 0) ? HIGH : LOW);
    return;
  }
  if (!wantPlay) {                     // object moved away: stop at once
    if (tunePlaying) {
      tunePlaying = false;
      buzzerOff();
    }
    return;
  }
  if (!tunePlaying) {                  // object just came close: start the tune
    tunePlaying = true;
    inGap = false;
    noteIdx = 0;
    noteStart = now;
    startNote(0);
  } else if (!inGap && now - noteStart >= (unsigned long)NOTE_MS) {
    buzzerOff();                       // note finished: short gap
    inGap = true;
    noteStart = now;
  } else if (inGap) {
    unsigned long gap = (noteIdx == NOTE_COUNT - 1) ? REPEAT_PAUSE_MS : NOTE_GAP_MS;
    if (now - noteStart >= gap) {
      noteIdx = (noteIdx + 1) % NOTE_COUNT;   // next note (back to the start after the last)
      inGap = false;
      noteStart = now;
      startNote(noteIdx);
    }
  }
}

void setup() {
  Serial.begin(115200);
  Serial.setTimeout(50);

  // Each PWM gets its OWN channel (and therefore its own timer)
  ledcAttachChannel(CONTRAST_PIN, 20000, 8, CONTRAST_CH);
  setContrast(CONTRAST_DEFAULT);

  ledcAttachChannel(SERVO_PIN, 50, 14, SERVO_CH);
  servoWrite(OPEN_ANGLE);

  if (BUZZER_ACTIVE) {
    pinMode(BUZZER_PIN, OUTPUT);
    digitalWrite(BUZZER_PIN, LOW);
  } else {
    ledcAttachChannel(BUZZER_PIN, 2000, 10, BUZZER_CH);   // passive buzzer: PWM tone
    ledcWriteTone(BUZZER_PIN, 0);
  }

  dht.begin();
  lcd.begin(16, 2);
  showLines("Smart Field", "Guardian");
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);            // the pot divider already holds the pin low
  delay(500);
  playStartupTune();                   // tune once at start-up
  delay(500);
  Serial.println("[LCD] Type a number 0-255 (or + / -) and press Enter to change contrast");
}

void loop() {
  unsigned long now = millis();
  handleSerial();

  // ---- Step 1: DHT11 (every 2 s) ----
  if (now - lastDht >= 2000) {
    lastDht = now;
    float h = dht.readHumidity();
    float t = dht.readTemperature();
    if (isnan(h) || isnan(t)) {
      dhtOK = false;
      Serial.println("[DHT11] read failed - check wiring");
    } else {
      dhtOK = true;
      humidity = h;
      temperature = t;
      Serial.print("[DHT11] Temperature: ");
      Serial.print(t);
      Serial.print(" C   Humidity: ");
      Serial.print(h);
      Serial.println(" %");
    }
  }

  // ---- Step 4: LDR controls servo shade (every 200 ms) ----
  if (now - lastLdr >= 200) {
    lastLdr = now;
    light = readLight();
    int level = SHADE_WHEN_BRIGHT ? light : 4095 - light;
    if (!shadeClosed && level > BRIGHT_ON) {
      shadeClosed = true;
      servoWrite(SHADE_ANGLE);
    } else if (shadeClosed && level < BRIGHT_OFF) {
      shadeClosed = false;
      servoWrite(OPEN_ANGLE);
    }
    Serial.print("[LDR] Light: ");
    Serial.print(light);
    Serial.println(shadeClosed ? "  -> SHADE CLOSED" : "  -> shade open");
  }

  // ---- Step 6 + 7: HC-SR04 distance (every 300 ms) and buzzer alarm ----
  if (now - lastDist >= 300) {
    lastDist = now;
    distanceCm = readDistanceCm();
    if (distanceCm < 0) {
      Serial.println("[HC-SR04] No echo");
    } else {
      Serial.print("[HC-SR04] Distance: ");
      Serial.print(distanceCm);
      Serial.println(" cm");
    }

    // tune plays while the object is at or closer than ALARM_CM
    bool tooClose = (distanceCm >= 0 && distanceCm <= ALARM_CM);
    if (tooClose && !alarmOn) {
      alarmOn = true;
      Serial.println("[BUZZER] ALARM ON");
    } else if (!tooClose && alarmOn) {
      alarmOn = false;
      Serial.println("[BUZZER] alarm off");
    }
  }

  // ---- Step 7: play the tune while the alarm is on ----
  updateAlarmTune(alarmOn, now);

  // ---- LCD shows one sensor at a time (page changes every 2.5 s) ----
  if (now - lastLcd >= 250) {
    lastLcd = now;
    char l1[24], l2[24];
    if (alarmOn) {
      snprintf(l1, sizeof(l1), "!! TOO CLOSE !!");
      snprintf(l2, sizeof(l2), "%ld cm", distanceCm);
    } else {
      if (now - lastPage >= 2500) {
        lastPage = now;
        page = (page + 1) % NUM_PAGES;
      }
      switch (page) {
        case 0:   // DHT11
          if (dhtOK) {
            snprintf(l1, sizeof(l1), "Temp: %.1f C", temperature);
            snprintf(l2, sizeof(l2), "Humidity: %.0f %%", humidity);
          } else {
            snprintf(l1, sizeof(l1), "DHT11 no data");
            snprintf(l2, sizeof(l2), "check wiring");
          }
          break;
        case 1:   // light + shade
          snprintf(l1, sizeof(l1), "Light: %d", light);
          snprintf(l2, sizeof(l2), "Shade: %s", shadeClosed ? "CLOSED" : "OPEN");
          break;
        default:  // HC-SR04
          snprintf(l1, sizeof(l1), "Distance:");
          if (distanceCm >= 0) snprintf(l2, sizeof(l2), "%ld cm", distanceCm);
          else                 snprintf(l2, sizeof(l2), "No echo");
          break;
      }
    }
    showLines(l1, l2);
  }
}