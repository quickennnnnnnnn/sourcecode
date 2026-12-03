#include <Wire.h>
#include <WiFi.h>
#include <Firebase.h>
#include "secrets.h"

#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// ---------------- OLED ----------------
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32
#define OLED_RESET -1
#define OLED_ADDR 0x3C

Adafruit_SSD1306 display(
  SCREEN_WIDTH,
  SCREEN_HEIGHT,
  &Wire,
  OLED_RESET
);

// ---------------- FIREBASE ----------------
Firebase fb(REFERENCE_URL);

bool wifiConnected = false;
bool gameRecordSaved = false;

// Player name entered on the laptop dashboard
String activePlayerName = "Player";

// ---------------- ESP32 PINS ----------------
const byte BOP_PIN      = 32;
const byte ENCODER_CLK  = 18;
const byte ENCODER_DT   = 19;
const byte PULL_PIN     = 27;

const byte BUZZER_PIN   = 26;
const byte GREEN_LED    = 25;
const byte RED_LED      = 33;
const byte YELLOW_LED   = 14;

// ---------------- GAME SETTINGS ----------------
const byte START_LIVES = 3;
const byte COMMANDS_PER_ROUND = 10;

const unsigned long START_TIME_MS = 10000;
const unsigned long MIN_TIME_MS = 1000;
const unsigned long TIME_DECREASE_PER_ROUND_MS = 1000;

const unsigned long BUTTON_DEBOUNCE_MS = 35;
const unsigned long WRONG_MESSAGE_MS = 1000;
const unsigned long CORRECT_MESSAGE_MS = 700;
const unsigned long ENCODER_GUARD_MS = 40;

// ---------------- GAME STATE ----------------
enum GameState {
  WAITING_TO_START,
  PLAYING,
  FEEDBACK,
  GAME_OVER
};

enum Action {
  ACTION_BOP,
  ACTION_LEFT,
  ACTION_RIGHT,
  ACTION_PULL
};

GameState gameState = WAITING_TO_START;
Action currentAction = ACTION_BOP;

byte lives = START_LIVES;
byte roundNumber = 1;
byte commandsCompletedThisRound = 0;
unsigned int score = 0;

// Firebase/dashboard statistics
unsigned int incorrectActions = 0;

unsigned int bopAttempts = 0;
unsigned int twistAttempts = 0;
unsigned int pullAttempts = 0;

unsigned int bopCorrect = 0;
unsigned int twistCorrect = 0;
unsigned int pullCorrect = 0;

unsigned long totalReactionTime = 0;
unsigned int reactionSamples = 0;

unsigned long commandStartTime = 0;
unsigned long feedbackStartTime = 0;
unsigned long commandTimeLimit = START_TIME_MS;

bool feedbackWasCorrect = false;
bool gameOverBopArmed = false;

// ---------------- DEBOUNCED INPUTS ----------------
struct DebouncedInput {
  byte pin;
  bool stableState;
  bool lastRawState;
  unsigned long lastChangeTime;
};

DebouncedInput bopInput = {BOP_PIN, HIGH, HIGH, 0};
DebouncedInput pullInput = {PULL_PIN, HIGH, HIGH, 0};

bool pressedEvent(DebouncedInput &input) {
  bool rawState = digitalRead(input.pin);
  unsigned long now = millis();

  if (rawState != input.lastRawState) {
    input.lastRawState = rawState;
    input.lastChangeTime = now;
  }

  if (now - input.lastChangeTime >= BUTTON_DEBOUNCE_MS) {
    if (rawState != input.stableState) {
      input.stableState = rawState;

      // INPUT_PULLUP: LOW means pressed.
      if (input.stableState == LOW) {
        return true;
      }
    }
  }

  return false;
}

// ---------------- ROTARY ENCODER ----------------
int encoderState = 0;
int encoderTransitionCount = 0;
unsigned long lastEncoderActionTime = 0;

const int8_t encoderTable[16] = {
   0, -1,  1,  0,
   1,  0,  0, -1,
  -1,  0,  0,  1,
   0,  1, -1,  0
};

void syncEncoder() {
  encoderState = (digitalRead(ENCODER_CLK) << 1) |
                  digitalRead(ENCODER_DT);
  encoderTransitionCount = 0;
}

int readEncoderAction() {
  int currentState = (digitalRead(ENCODER_CLK) << 1) |
                      digitalRead(ENCODER_DT);

  if (currentState == encoderState) {
    return 0;
  }

  int index = (encoderState << 2) | currentState;
  encoderTransitionCount += encoderTable[index];
  encoderState = currentState;

  if (encoderTransitionCount >= 4) {
    encoderTransitionCount = 0;

    if (millis() - lastEncoderActionTime >= ENCODER_GUARD_MS) {
      lastEncoderActionTime = millis();
      return 1;
    }
  } else if (encoderTransitionCount <= -4) {
    encoderTransitionCount = 0;

    if (millis() - lastEncoderActionTime >= ENCODER_GUARD_MS) {
      lastEncoderActionTime = millis();
      return -1;
    }
  }

  return 0;
}

// ---------------- DISPLAY ----------------
const char* actionName(Action action) {
  switch (action) {
    case ACTION_BOP:   return "BOP";
    case ACTION_LEFT:  return "TWIST LEFT";
    case ACTION_RIGHT: return "TWIST RIGHT";
    case ACTION_PULL:  return "PULL";
  }

  return "";
}

void showCentered(
  const char *line1,
  const char *line2 = "",
  const char *line3 = ""
) {
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);

  display.setCursor(0, 0);
  display.println(line1);

  if (line2[0] != '\0') {
    display.setCursor(0, 11);
    display.println(line2);
  }

  if (line3[0] != '\0') {
    display.setCursor(0, 22);
    display.println(line3);
  }

  display.display();
}

void showCommand() {
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);

  display.setCursor(0, 0);
  display.print("R");
  display.print(roundNumber);
  display.print(" Lives:");
  display.print(lives);
  display.print(" Score:");
  display.print(score);

  display.setCursor(0, 11);
  display.println(actionName(currentAction));

  unsigned long elapsed = millis() - commandStartTime;
  unsigned long remaining =
      (elapsed >= commandTimeLimit) ? 0 : commandTimeLimit - elapsed;

  display.setCursor(0, 22);
  display.print("Time: ");
  display.print(remaining / 1000.0, 1);
  display.print("s");

  display.display();
}

void showGameOver() {
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);

  display.setCursor(0, 0);
  display.println("GAME OVER");

  display.setCursor(0, 11);
  display.print("Score: ");
  display.print(score);

  display.setCursor(22, 22);
  display.print("BOP TO RESTART");

  display.display();
}

// ---------------- LED AND BUZZER ----------------
void setLights(bool red, bool green, bool yellow) {
  digitalWrite(RED_LED, red ? HIGH : LOW);
  digitalWrite(GREEN_LED, green ? HIGH : LOW);
  digitalWrite(YELLOW_LED, yellow ? HIGH : LOW);
}

void stopFeedback() {
  noTone(BUZZER_PIN);
  setLights(false, false, false);
}

void playGameOverTone() {
  tone(BUZZER_PIN, 900);
  delay(180);

  tone(BUZZER_PIN, 650);
  delay(180);

  tone(BUZZER_PIN, 400);
  delay(350);

  noTone(BUZZER_PIN);
}

// ---------------- FIREBASE ----------------
void connectWiFi() {
  Serial.println();
  Serial.println("Connecting to Wi-Fi...");

  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  unsigned long startTime = millis();
  const unsigned long WIFI_TIMEOUT_MS = 15000;

  while (WiFi.status() != WL_CONNECTED &&
         millis() - startTime < WIFI_TIMEOUT_MS) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();

  if (WiFi.status() == WL_CONNECTED) {
    wifiConnected = true;

    Serial.println("Wi-Fi connected.");
    Serial.print("ESP32 IP address: ");
    Serial.println(WiFi.localIP());
  } else {
    wifiConnected = false;
    Serial.println("Wi-Fi connection failed.");
    Serial.println("The game will still run, but records cannot be uploaded.");
  }
}

// Update the current game's status in Firebase.
void updateFirebaseGameStatus(const String& status) {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("Cannot update game status: Wi-Fi is not connected.");
    return;
  }

  int responseCode = fb.setString(
    "game/current/status",
    status
  );

  Serial.print("Game status update response code: ");
  Serial.println(responseCode);

  if (responseCode == 200) {
    Serial.print("Firebase game status updated to: ");
    Serial.println(status);
  } else {
    Serial.println("ERROR: Could not update Firebase game status.");
  }
}

// Read the player name saved by the laptop dashboard.
// The dashboard writes the name to: game/current/playerName
void readPlayerNameFromFirebase() {
  if (WiFi.status() != WL_CONNECTED) {
    activePlayerName = "Player";
    Serial.println("No Wi-Fi connection. Using default player name.");
    return;
  }

  showCentered("PLEASE WAIT", "Loading...", "");

  Serial.println("Reading player name from Firebase...");

  String receivedName = "";

  int responseCode = fb.getString(
    "game/current/playerName",
    receivedName
  );

  Serial.print("Player-name read response code: ");
  Serial.println(responseCode);

  receivedName.trim();

  if (responseCode == 200 &&
      receivedName.length() > 0 &&
      receivedName != "null" &&
      receivedName != "undefined") {
    activePlayerName = receivedName;
  } else {
    activePlayerName = "Player";
  }

  Serial.print("Player name for this game: ");
  Serial.println(activePlayerName);
}

// Escape characters inside a JSON string value.
String escapeJsonStringContents(const String& input) {
  String output;
  output.reserve(input.length() + 20);

  for (unsigned int i = 0; i < input.length(); i++) {
    char c = input[i];

    switch (c) {
      case '"':
        output += "\\\"";
        break;

      case '\\':
        output += "\\\\";
        break;

      case '\n':
        output += "\\n";
        break;

      case '\r':
        output += "\\r";
        break;

      case '\t':
        output += "\\t";
        break;

      default:
        output += c;
        break;
    }
  }

  return output;
}

void saveGameRecordToFirebase() {
  if (gameRecordSaved) {
    Serial.println("Game record was already saved.");
    return;
  }

  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("Cannot save game record: Wi-Fi is not connected.");
    return;
  }

  unsigned long averageReactionTime = 0;

  if (reactionSamples > 0) {
    averageReactionTime = totalReactionTime / reactionSamples;
  }

  // These are session labels, not actual calendar dates.
  String sessionDate = "Session-" + String(millis());
  String gameId = "ESP32-" + String(millis());

  String escapedPlayerName = escapeJsonStringContents(activePlayerName);

  // Build a valid JSON object for Firebase.
  String recordJson = "{";

  recordJson += "\"gameId\"😕"" + gameId + "\",";
  recordJson += "\"playerName\"😕"" + escapedPlayerName + "\",";
  recordJson += "\"score\":" + String(score) + ",";
  recordJson += "\"rounds\":" + String(roundNumber) + ",";
  recordJson += "\"correctActions\":" + String(score) + ",";
  recordJson += "\"incorrectActions\":" + String(incorrectActions) + ",";
  recordJson += "\"averageReactionTime\":" + String(averageReactionTime) + ",";

  // Action-specific attempt totals required by the Practice Coach.
  recordJson += "\"bopAttempts\":" + String(bopAttempts) + ",";
  recordJson += "\"twistAttempts\":" + String(twistAttempts) + ",";
  recordJson += "\"pullAttempts\":" + String(pullAttempts) + ",";

  // Action-specific correct totals.
  recordJson += "\"bopCorrect\":" + String(bopCorrect) + ",";
  recordJson += "\"twistCorrect\":" + String(twistCorrect) + ",";
  recordJson += "\"pullCorrect\":" + String(pullCorrect) + ",";

  recordJson += "\"date\"😕"" + sessionDate + "\",";
  recordJson += "\"status\"😕"Completed\"";
  recordJson += "}";

  showCentered("PLEASE WAIT", "Saving record...", "");

  Serial.println("Saving game record to Firebase...");
  Serial.println(recordJson);

  int responseCode = fb.pushJson(
    "game/history",
    recordJson
  );

  Serial.print("Firebase save response code: ");
  Serial.println(responseCode);

  if (responseCode == 200) {
    gameRecordSaved = true;
    Serial.println("SUCCESS: Game record saved to game/history.");
  } else {
    Serial.println("ERROR: Game record was not saved.");
    Serial.println("Check the Firebase response code and database rules.");
  }
}

// ---------------- ACTION ATTEMPT TRACKING ----------------

// Count each time a command is presented to the player.
// Left and right are both counted as TWIST.
void countCurrentActionAttempt() {
  if (currentAction == ACTION_BOP) {
    bopAttempts++;
  } else if (currentAction == ACTION_LEFT ||
             currentAction == ACTION_RIGHT) {
    twistAttempts++;
  } else if (currentAction == ACTION_PULL) {
    pullAttempts++;
  }
}

// ---------------- GAME FLOW ----------------
void enterGameOver() {
  gameState = GAME_OVER;

  stopFeedback();
  showGameOver();

  // Play the Game Over sound BEFORE any Firebase requests.
  playGameOverTone();

  // A fresh press is required: release BOP first,
  // then press it again to restart.
  gameOverBopArmed = false;

  showCentered("PLEASE WAIT", "Finishing game...", "");
  updateFirebaseGameStatus("completed");

  // Save this game once when it ends.
  saveGameRecordToFirebase();

  showGameOver();
}

void startNewCommand() {
  currentAction = (Action)random(0, 4);

  // Count this newly displayed command as an attempt.
  countCurrentActionAttempt();

  commandStartTime = millis();
  gameState = PLAYING;

  setLights(false, false, true);
  syncEncoder();
  showCommand();
}

void startGame() {
  // Read the name entered on the laptop when BOP is pressed.
  readPlayerNameFromFirebase();

  showCentered("PLEASE WAIT", "Starting game...", "");
  updateFirebaseGameStatus("playing");

  lives = START_LIVES;
  roundNumber = 1;
  commandsCompletedThisRound = 0;
  score = 0;
  commandTimeLimit = START_TIME_MS;

  // Reset statistics for this new game.
  incorrectActions = 0;

  bopAttempts = 0;
  twistAttempts = 0;
  pullAttempts = 0;

  bopCorrect = 0;
  twistCorrect = 0;
  pullCorrect = 0;

  totalReactionTime = 0;
  reactionSamples = 0;

  gameRecordSaved = false;

  stopFeedback();
  syncEncoder();
  startNewCommand();
}

void showWrongAction() {
  feedbackWasCorrect = false;
  feedbackStartTime = millis();
  gameState = FEEDBACK;

  setLights(true, false, false);
  showCentered("WRONG ACTION", "Life lost", "Try again...");
  tone(BUZZER_PIN, 250, 250);
}

void showTimeoutMessage() {
  feedbackWasCorrect = false;
  feedbackStartTime = millis();
  gameState = FEEDBACK;

  setLights(true, false, false);
  showCentered("TIME'S UP!", "Life lost", "Try again...");
  tone(BUZZER_PIN, 250, 250);
}

void showCorrectMessage() {
  feedbackWasCorrect = true;
  feedbackStartTime = millis();
  gameState = FEEDBACK;

  setLights(false, true, false);
  showCentered("CORRECT!", "", "");
  tone(BUZZER_PIN, 1200, 120);
}

void handleAction(Action action) {
  if (gameState != PLAYING) {
    return;
  }

  if (action == currentAction) {
    score++;
    commandsCompletedThisRound++;

    // Record reaction time for correct actions.
    totalReactionTime += millis() - commandStartTime;
    reactionSamples++;

    // Count the correct action type.
    if (action == ACTION_BOP) {
      bopCorrect++;
    } else if (action == ACTION_LEFT || action == ACTION_RIGHT) {
      twistCorrect++;
    } else if (action == ACTION_PULL) {
      pullCorrect++;
    }

    showCorrectMessage();
  } else {
    incorrectActions++;

    if (lives > 0) {
      lives--;
    }

    if (lives == 0) {
      enterGameOver();
      return;
    }

    showWrongAction();
  }
}

void handleTimeout() {
  // A timeout counts as an incorrect action.
  incorrectActions++;

  if (lives > 0) {
    lives--;
  }

  if (lives == 0) {
    enterGameOver();
    return;
  }

  showTimeoutMessage();
}

void finishFeedback() {
  stopFeedback();

  if (feedbackWasCorrect) {
    if (commandsCompletedThisRound >= COMMANDS_PER_ROUND) {
      commandsCompletedThisRound = 0;
      roundNumber++;

      if (commandTimeLimit > MIN_TIME_MS) {
        commandTimeLimit -= TIME_DECREASE_PER_ROUND_MS;

        if (commandTimeLimit < MIN_TIME_MS) {
          commandTimeLimit = MIN_TIME_MS;
        }
      }
    }

    // Correct action advances to the next command.
    startNewCommand();
  } else {
    // Wrong action or timeout repeats the same command
    // with a fresh timer after the feedback message.
    // Count the repeated command as another attempt.
    countCurrentActionAttempt();

    commandStartTime = millis();
    gameState = PLAYING;

    setLights(false, false, true);
    syncEncoder();
    showCommand();
  }
}

// ---------------- SETUP ----------------
void setup() {
  Serial.begin(115200);
  delay(500);

  pinMode(BOP_PIN, INPUT_PULLUP);
  pinMode(PULL_PIN, INPUT_PULLUP);

  pinMode(ENCODER_CLK, INPUT_PULLUP);
  pinMode(ENCODER_DT, INPUT_PULLUP);

  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
  pinMode(YELLOW_LED, OUTPUT);

  stopFeedback();

  Wire.begin(21, 22);

  if (!display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR)) {
    Serial.println("OLED initialization failed.");

    while (true) {
      delay(100);
    }
  }

  display.clearDisplay();
  display.display();

  randomSeed(micros());
  syncEncoder();

  connectWiFi();

  // Avoid leaving Firebase at "playing" after an ESP32 reset.
  if (WiFi.status() == WL_CONNECTED) {
    showCentered("PLEASE WAIT", "Starting up...", "");
    updateFirebaseGameStatus("waiting");
  }

  showCentered("BOP TO START", "", "");
}

// ---------------- MAIN LOOP ----------------
void loop() {
  bool bopPressed = pressedEvent(bopInput);
  bool pullPressed = pressedEvent(pullInput);

  if (gameState == WAITING_TO_START) {
    if (bopPressed) {
      startGame();
    }
    return;
  }

  if (gameState == GAME_OVER) {
    // Do not advance or replace the Game Over screen.
    // Wait for BOP to be released, then detect a new press.
    if (digitalRead(BOP_PIN) == HIGH) {
      gameOverBopArmed = true;
    }

    if (gameOverBopArmed && bopPressed) {
      gameOverBopArmed = false;
      startGame();
    } else {
      showGameOver();
    }

    return;
  }

  if (gameState == FEEDBACK) {
    unsigned long displayTime = feedbackWasCorrect
                                  ? CORRECT_MESSAGE_MS
                                  : WRONG_MESSAGE_MS;

    if (millis() - feedbackStartTime >= displayTime) {
      finishFeedback();
    }

    return;
  }

  if (gameState == PLAYING) {
    int encoderAction = readEncoderAction();

    if (millis() - commandStartTime >= commandTimeLimit) {
      handleTimeout();
      return;
    }

    if (bopPressed) {
      handleAction(ACTION_BOP);
    } else if (pullPressed) {
      handleAction(ACTION_PULL);
    } else if (encoderAction < 0) {
      handleAction(ACTION_LEFT);
    } else if (encoderAction > 0) {
      handleAction(ACTION_RIGHT);
    }

    static unsigned long lastDisplayUpdate = 0;

    if (gameState == PLAYING &&
        millis() - lastDisplayUpdate >= 100) {
      lastDisplayUpdate = millis();
      showCommand();
    }
  }
}
Israel
Israel sent 6 photos
12:22 AM
You sent
Edited
Yown kompleto rekados
Thank you po
Israel
tikma perd
5:57 AM
Israel
INDEX.HTML
Israel

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>IoT Final Project | Bop Twist Pull</title>

    <link rel="stylesheet" href="style.css">

    <!-- ==========================================
         FIREBASE APP CHECK DEBUG MODE
         Must run before script.js initializes Firebase.
    =========================================== -->
    <script>
        self.FIREBASE_APPCHECK_DEBUG_TOKEN = true;
    </script>
</head>

<body>
    <div class="app">

        <!-- SIDEBAR -->
        <aside class="sidebar">

            <div class="brand">
                <div class="brand-icon">BTP</div>

                <div>
                    <h2>Bop Twist Pull</h2>
                    <p>IoT Game System</p>
                </div>
            </div>

            <div class="sidebar-label">MENU</div>

            <nav class="navigation">

                <a href="#" class="nav-link active" data-page="dashboard">
                    <span>▦</span> Dashboard
                </a>

                <a href="#" class="nav-link" data-page="leaderboard">
                    <span>♛</span> Leaderboard
                </a>

                <a href="#" class="nav-link" data-page="history">
                    <span>◷</span> Game History
                </a>

                <a href="#" class="nav-link" data-page="statistics">
                    <span>▤</span> Statistics
                </a>

            </nav>

            <div class="sidebar-bottom">

                <div class="device-status">
                    <span class="status-dot offline" id="deviceStatusDot"></span>

                    <div>
                        <strong>ESP32 Device</strong>
                    </div>
                </div>

                <p class="sidebar-footer">IoT Final Project</p>

            </div>

        </aside>

        <!-- MAIN CONTENT -->
        <main class="main-content">

            <!-- TOPBAR -->
            <header class="topbar">

                <div>
                    <p class="eyebrow">GAME MONITORING SYSTEM</p>
                    <h1 id="pageTitle">Dashboard</h1>
                </div>

                <div class="topbar-right">

                    <div class="connection-badge" id="connectionStatus">
                        <span class="status-dot offline"></span>Game Data
                    </div>

                    <div class="profile">

                        <div class="avatar">A</div>

                        <div>
                            <strong>Administrator</strong>
                            <p>Game Monitor</p>
                        </div>

                    </div>

                </div>

            </header>

            <!-- ==========================================
                 DASHBOARD PAGE
            =========================================== -->
            <section class="page active" id="dashboardPage">

                <!-- WELCOME BANNER -->
                <div class="welcome-banner">

                    <div>
                        <p class="eyebrow">WELCOME TO THE CONTROL PANEL</p>
                        <h2>Game Overview</h2>
                        <p>Monitor player performance and game activity.</p>
                    </div>

                    <div class="banner-icon">🎮</div>

                </div>

                <!-- PLAYER NAME ENTRY -->
                <div class="panel player-name-panel">

                    <div class="panel-header">

                        <div>
                            <h3>Enter Player Name</h3>

                            <p>
                                Enter the name on this laptop before the
                                player starts the game on the ESP32.
                            </p>
                        </div>

                    </div>

                    <form id="playerNameForm">

                        <label for="playerNameInput">Player name</label>

                        <input
                            type="text"
                            id="playerNameInput"
                            name="playerName"
                            maxlength="40"
                            placeholder="Enter player name"
                            autocomplete="off"
                            required
                        >

                        <button type="submit" id="savePlayerNameButton">
                            Save Player Name
                        </button>

                        <p
                            id="playerNameStatus"
                            role="status"
                            aria-live="polite"
                        >
                            Enter a name, then save it before pressing BOP on the ESP32.
                        </p>

                    </form>

                </div>

                <!-- STAT CARDS -->
                <div class="stats-grid">

                    <div class="stat-card">

                        <div class="stat-header">
                            <span>Total Games</span>
                            <span class="stat-icon blue">▦</span>
                        </div>

                        <h2 id="totalGames">0</h2>
                        <p>Completed games</p>

                    </div>

                    <div class="stat-card">

                        <div class="stat-header">
                            <span>Total Players</span>
                            <span class="stat-icon purple">♙</span>
                        </div>

                        <h2 id="totalPlayers">0</h2>
                        <p>Unique players</p>

                    </div>

                    <div class="stat-card">

                        <div class="stat-header">
                            <span>Highest Score</span>
                            <span class="stat-icon orange">★</span>
                        </div>

                        <h2 id="highestScore">0</h2>
                        <p>Best performance</p>

                    </div>

                    <div class="stat-card">

                        <div class="stat-header">
                            <span>Average Score</span>
                            <span class="stat-icon green">↗</span>
                        </div>

                        <h2 id="averageScore">0</h2>
                        <p>Average per game</p>

                    </div>

                </div>

                <!-- GAME ACTIVITY -->
                <div class="content-grid">

                    <div class="panel activity-panel">

                        <div class="panel-header">

                            <div>
                                <h3>Recent Games</h3>
                                <p>Latest recorded game sessions</p>
                            </div>

                            <button class="text-button" data-page="history">
                                View All →
                            </button>

                        </div>

                        <div class="table-container">

                            <table>

                                <thead>
                                    <tr>
                                        <th>PLAYER</th>
                                        <th>SCORE</th>
                                        <th>ROUNDS</th>
                                        <th>ACCURACY</th>
                                        <th>STATUS</th>
                                        <th>ACTION</th>
                                    </tr>
                                </thead>

                                <tbody id="recentGamesTable"></tbody>

                            </table>

                        </div>

                    </div>

                    <!-- LEADERBOARD PREVIEW -->
                    <div class="panel leaderboard-panel">

                        <div class="panel-header">

                            <div>
                                <h3>Top Players</h3>
                                <p>Highest recorded scores</p>
                            </div>

                            <button class="text-button" data-page="leaderboard">
                                View All →
                            </button>

                        </div>

                        <div id="leaderboardPreview"></div>

                    </div>

                </div>

                <!-- GAME ACTION STATISTICS -->
                <div class="panel action-panel">

                    <div class="panel-header">

                        <div>
                            <h3>Game Action Performance</h3>
                            <p>Correct and incorrect actions</p>
                        </div>

                    </div>

                    <div class="action-grid">

                        <div class="action-stat">

                            <div class="action-title">
                                <span class="action-circle bop">B</span>
                                <strong>BOP</strong>
                            </div>

                            <h2 id="bopCount">0</h2>
                            <p>Total successful actions</p>

                        </div>

                        <div class="action-stat">

                            <div class="action-title">
                                <span class="action-circle twist">T</span>
                                <strong>TWIST</strong>
                            </div>

                            <h2 id="twistCount">0</h2>
                            <p>Total successful actions</p>

                        </div>

                        <div class="action-stat">

                            <div class="action-title">
                                <span class="action-circle pull">P</span>
                                <strong>PULL</strong>
                            </div>

                            <h2 id="pullCount">0</h2>
                            <p>Total successful actions</p>

                        </div>

                    </div>

                </div>

                <!-- PRACTICE COACH -->
                <div class="panel coach-panel">

                    <div class="panel-header">

                        <div>
                            <h3>Practice Coach</h3>
                            <p>
                                Review action performance and find what
                                to practice next.
                            </p>
                        </div>

                    </div>

                    <div class="coach-controls">

                        <label for="coachPlayerSelect">
                            Choose player
                        </label>

                        <select id="coachPlayerSelect">
                            <option value="">All players</option>
                        </select>

                    </div>

                    <div
                        class="coach-recommendation"
                        id="coachRecommendation"
                        aria-live="polite"
                    >
                        Play more games to receive a practice recommendation.
                    </div>

                </div>

                <!-- PLAYER PROGRESS -->
                <div class="panel progress-panel">

                    <div class="panel-header">

                        <div>
                            <h3>Player Progress</h3>
                            <p>
                                Compare recent game performance with
                                earlier games.
                            </p>
                        </div>

                    </div>

                    <div
                        class="coach-progress"
                        id="coachProgress"
                        aria-live="polite"
                    >
                        Progress information will appear when enough
                        game records are available.
                    </div>

                </div>

            </section>

            <!-- ==========================================
                 LEADERBOARD PAGE
            =========================================== -->
            <section class="page" id="leaderboardPage">

                <div class="panel">

                    <div class="panel-header">

                        <div>
                            <h3>Leaderboard</h3>
                            <p>Rankings based on highest game scores</p>
                        </div>

                    </div>

                    <div class="table-container">

                        <table>

                            <thead>
                                <tr>
                                    <th>RANK</th>
                                    <th>PLAYER</th>
                                    <th>HIGH SCORE</th>
                                    <th>GAMES PLAYED</th>
                                    <th>AVERAGE SCORE</th>
                                </tr>
                            </thead>

                            <tbody id="leaderboardTable"></tbody>

                        </table>

                    </div>

                </div>

            </section>

            <!-- ==========================================
                 GAME HISTORY PAGE
            =========================================== -->
            <section class="page" id="historyPage">

                <div class="panel">

                    <div class="panel-header">

                        <div>
                            <h3>Game History</h3>
                            <p>All recorded game sessions</p>
                        </div>

                    </div>

                    <div class="table-container">

                        <table>

                            <thead>
                                <tr>
                                    <th>PLAYER</th>
                                    <th>DATE</th>
                                    <th>SCORE</th>
                                    <th>ROUNDS</th>
                                    <th>CORRECT</th>
                                    <th>INCORRECT</th>
                                    <th>REACTION TIME</th>
                                    <th>ACTION</th>
                                </tr>
                            </thead>

                            <tbody id="historyTable"></tbody>

                        </table>

                    </div>

                </div>

            </section>

            <!-- ==========================================
                 STATISTICS PAGE
            =========================================== -->
            <section class="page" id="statisticsPage">

                <!-- STAT CARDS -->
                <div class="stats-grid">

                    <div class="stat-card">

                        <div class="stat-header">
                            <span>Correct Actions</span>
                            <span class="stat-icon green">✓</span>
                        </div>

                        <h2 id="correctActions">0</h2>

                    </div>

                    <div class="stat-card">

                        <div class="stat-header">
                            <span>Incorrect Actions</span>
                            <span class="stat-icon orange">!</span>
                        </div>

                        <h2 id="incorrectActions">0</h2>

                    </div>

                    <div class="stat-card">

                        <div class="stat-header">
                            <span>Average Reaction Time</span>
                            <span class="stat-icon blue">◷</span>
                        </div>

                        <h2 id="averageReactionTime">0 ms</h2>

                    </div>

                    <div class="stat-card">

                        <div class="stat-header">
                            <span>Overall Accuracy</span>
                            <span class="stat-icon purple">%</span>
                        </div>

                        <h2 id="overallAccuracy">0%</h2>

                    </div>

                </div>

                <!-- ACTION STATISTICS -->
                <div class="panel">

                    <div class="panel-header">

                        <div>
                            <h3>Action Statistics</h3>
                            <p>
                                Successful BOP, TWIST, and PULL actions
                            </p>
                        </div>

                    </div>

                    <div class="action-grid">

                        <div class="action-stat">

                            <div class="action-title">
                                <span class="action-circle bop">B</span>
                                <strong>BOP</strong>
                            </div>

                            <h2 id="statisticsBop">0</h2>

                        </div>

                        <div class="action-stat">

                            <div class="action-title">
                                <span class="action-circle twist">T</span>
                                <strong>TWIST</strong>
                            </div>

                            <h2 id="statisticsTwist">0</h2>

                        </div>

                        <div class="action-stat">

                            <div class="action-title">
                                <span class="action-circle pull">P</span>
                                <strong>PULL</strong>
                            </div>

                            <h2 id="statisticsPull">0</h2>

                        </div>

                    </div>

                </div>

            </section>

            <!-- FOOTER -->
            <footer>
                <p>Bop, Twist &amp; Pull IoT Game Monitoring System</p>
            </footer>

        </main>

    </div>

    <!-- ==========================================
         MAIN DASHBOARD JAVASCRIPT
         Firebase App Check debug mode is configured
         above, before this module is loaded.
    =========================================== -->
    <script type="module" src="script.js"></script>

</body>
</html>
Israel

/*
    BOP TWIST PULL
    DASHBOARD DATA, AI PRACTICE COACH, AND PROGRESS DISPLAY
*/

import {
    generatePracticeCoachSuggestion
} from "./firebase-service.js";

// ==========================================
// SAMPLE GAME DATA
// ==========================================

export const gameRecords = [
    {
        gameId: "GAME-001",
        playerName: "Player 01",
        score: 18,
        rounds: 20,
        correctActions: 18,
        incorrectActions: 2,
        averageReactionTime: 850,
        bopCorrect: 6,
        twistCorrect: 7,
        pullCorrect: 5,
        date: "2026-11-18 10:30",
        status: "Completed"
    },
    {
        gameId: "GAME-002",
        playerName: "Player 02",
        score: 15,
        rounds: 20,
        correctActions: 17,
        incorrectActions: 3,
        averageReactionTime: 920,
        bopCorrect: 5,
        twistCorrect: 6,
        pullCorrect: 6,
        date: "2026-11-18 10:15",
        status: "Completed"
    },
    {
        gameId: "GAME-003",
        playerName: "Player 03",
        score: 12,
        rounds: 20,
        correctActions: 15,
        incorrectActions: 5,
        averageReactionTime: 1100,
        bopCorrect: 4,
        twistCorrect: 6,
        pullCorrect: 5,
        date: "2026-11-18 09:50",
        status: "Completed"
    },
    {
        gameId: "GAME-004",
        playerName: "Player 01",
        score: 20,
        rounds: 20,
        correctActions: 19,
        incorrectActions: 1,
        averageReactionTime: 780,
        bopCorrect: 7,
        twistCorrect: 6,
        pullCorrect: 6,
        date: "2026-11-18 09:30",
        status: "Completed"
    },
    {
        gameId: "GAME-005",
        playerName: "Player 04",
        score: 10,
        rounds: 20,
        correctActions: 14,
        incorrectActions: 6,
        averageReactionTime: 1300,
        bopCorrect: 5,
        twistCorrect: 4,
        pullCorrect: 5,
        date: "2026-11-18 09:00",
        status: "Completed"
    }
];

// ==========================================
// HELPER FUNCTIONS
// ==========================================

function toNumber(value) {
    const number = Number(value);
    return Number.isFinite(number) ? number : 0;
}

function escapeHTML(value) {
    return String(value ?? "")
        .replaceAll("&", "&amp;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;")
        .replaceAll('"', "&quot;")
        .replaceAll("'", "&#039;");
}

function hasValue(object, key) {
    return Object.prototype.hasOwnProperty.call(object, key) &&
        object[key] !== null &&
        object[key] !== undefined &&
        object[key] !== "";
}

function normalizeGameRecord(record, index = 0) {
    const game = record && typeof record === "object"
        ? record
        : {};

    return {
        recordId: game.id || game.recordId || null,

        id: game.id || game.gameId || GAME-${index + 1},
        gameId: game.gameId || game.id || GAME-${index + 1},
        playerName: game.playerName || "Unknown Player",

        score: toNumber(game.score),
        rounds: toNumber(game.rounds),
        correctActions: toNumber(game.correctActions),
        incorrectActions: toNumber(game.incorrectActions),
        averageReactionTime: toNumber(game.averageReactionTime),

        bopCorrect: toNumber(game.bopCorrect),
        twistCorrect: toNumber(game.twistCorrect),
        pullCorrect: toNumber(game.pullCorrect),

        bopAttempts: hasValue(game, "bopAttempts")
            ? toNumber(game.bopAttempts)
            : null,
        twistAttempts: hasValue(game, "twistAttempts")
            ? toNumber(game.twistAttempts)
            : null,
        pullAttempts: hasValue(game, "pullAttempts")
            ? toNumber(game.pullAttempts)
            : null,

        bopMisses: hasValue(game, "bopMisses")
            ? toNumber(game.bopMisses)
            : null,
        twistMisses: hasValue(game, "twistMisses")
            ? toNumber(game.twistMisses)
            : null,
        pullMisses: hasValue(game, "pullMisses")
            ? toNumber(game.pullMisses)
            : null,

        bopAverageReactionTime: hasValue(game, "bopAverageReactionTime")
            ? toNumber(game.bopAverageReactionTime)
            : null,
        twistAverageReactionTime: hasValue(game, "twistAverageReactionTime")
            ? toNumber(game.twistAverageReactionTime)
            : null,
        pullAverageReactionTime: hasValue(game, "pullAverageReactionTime")
            ? toNumber(game.pullAverageReactionTime)
            : null,

        date: game.date || "",
        timestamp: game.timestamp || "",
        createdAt: game.createdAt || "",
        status: game.status || "Completed"
    };
}

// ==========================================
// DATE AND TIME HELPERS
// ==========================================

function getGameTimestamp(game) {
    const dateValue =
        game.date ||
        game.timestamp ||
        game.createdAt ||
        "";

    if (dateValue === "") {
        return getFirebaseKeyTimestamp(game.id);
    }

    if (typeof dateValue === "number") {
        const timestamp = dateValue < 1000000000000
            ? dateValue * 1000
            : dateValue;

        return Number.isFinite(timestamp)
            ? timestamp
            : getFirebaseKeyTimestamp(game.id);
    }

    const dateString = String(dateValue).trim();
    const normalizedDate = dateString.includes("T")
        ? dateString
        : dateString.replace(" ", "T");

    const parsedDate = Date.parse(normalizedDate);

    return Number.isFinite(parsedDate)
        ? parsedDate
        : getFirebaseKeyTimestamp(game.id);
}

// Firebase push IDs contain their creation time in the first 8 characters.
function getFirebaseKeyTimestamp(firebaseKey) {
    const key = String(firebaseKey || "");
    const alphabet =
        "-0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ_abcdefghijklmnopqrstuvwxyz";

    if (key.length < 😎 {
        return 0;
    }

    let timestamp = 0;

    for (let i = 0; i < 8; i++) {
        const digit = alphabet.indexOf(key[i]);

        if (digit < 0) {
            return 0;
        }

        timestamp = timestamp * 64 + digit;
    }

    return timestamp > 0 ? timestamp : 0;
}

function sortNewestFirst(records) {
    return [...records].sort((a, b) => {
        return getGameTimestamp(b) - getGameTimestamp(a);
    });
}

function calculateAccuracy(game) {
    const correct = toNumber(game.correctActions);
    const incorrect = toNumber(game.incorrectActions);
    const total = correct + incorrect;

    return total > 0
        ? Math.round((correct / total) * 100)
        : 0;
}

function renderEmptyTable(table, columnCount, message) {
    if (!table) return;

    table.innerHTML = `
        <tr>
            <td colspan="${columnCount}" class="empty-state">
                ${escapeHTML(message)}
            </td>
        </tr>
    `;
}

function setTextContent(elementId, value) {
    const element = document.getElementById(elementId);

    if (element) {
        element.textContent = value;
    }
}

function renderDeleteButton(game) {
    if (!game.recordId) {
        return <span>—</span>;
    }

    return `
        <button
            type="button"
            class="delete-game-button"
            data-delete-game="${escapeHTML(game.recordId)}"
            data-player-name="${escapeHTML(game.playerName)}"
            data-game-score="${game.score}"
        >
            Delete
        </button>
    `;
}

// ==========================================
// CALCULATE DASHBOARD STATISTICS
// ==========================================

export function calculateStatistics(records) {
    const safeRecords = Array.isArray(records)
        ? records.map((record, index) =>
            normalizeGameRecord(record, index)
        )
        : [];

    const totalGames = safeRecords.length;

    const uniquePlayers = new Set(
        safeRecords.map(game => game.playerName)
    );

    const totalScore = safeRecords.reduce(
        (sum, game) => sum + game.score,
        0
    );

    const highestScore = totalGames > 0
        ? Math.max(...safeRecords.map(game => game.score))
        : 0;

    const averageScore = totalGames > 0
        ? Math.round((totalScore / totalGames) * 10) / 10
        : 0;

    const correctActions = safeRecords.reduce(
        (sum, game) => sum + game.correctActions,
        0
    );

    const incorrectActions = safeRecords.reduce(
        (sum, game) => sum + game.incorrectActions,
        0
    );

    const totalActions = correctActions + incorrectActions;

    const accuracy = totalActions > 0
        ? Math.round((correctActions / totalActions) * 100)
        : 0;

    const averageReactionTime = totalGames > 0
        ? Math.round(
            safeRecords.reduce(
                (sum, game) => sum + game.averageReactionTime,
                0
            ) / totalGames
        )
        : 0;

    const bopCount = safeRecords.reduce(
        (sum, game) => sum + game.bopCorrect,
        0
    );

    const twistCount = safeRecords.reduce(
        (sum, game) => sum + game.twistCorrect,
        0
    );

    const pullCount = safeRecords.reduce(
        (sum, game) => sum + game.pullCorrect,
        0
    );

    return {
        totalGames,
        totalPlayers: uniquePlayers.size,
        highestScore,
        averageScore,
        correctActions,
        incorrectActions,
        accuracy,
        averageReactionTime,
        bopCount,
        twistCount,
        pullCount
    };
}

// ==========================================
// DASHBOARD STAT CARDS
// ==========================================

export function renderDashboardStats(records) {
    const stats = calculateStatistics(records);

    setTextContent("totalGames", stats.totalGames);
    setTextContent("totalPlayers", stats.totalPlayers);
    setTextContent("highestScore", stats.highestScore);
    setTextContent("averageScore", stats.averageScore);

    setTextContent("bopCount", stats.bopCount);
    setTextContent("twistCount", stats.twistCount);
    setTextContent("pullCount", stats.pullCount);

    setTextContent("correctActions", stats.correctActions);
    setTextContent("incorrectActions", stats.incorrectActions);

    setTextContent(
        "averageReactionTime",
        ${stats.averageReactionTime} ms
    );

    setTextContent(
        "overallAccuracy",
        ${stats.accuracy}%
    );

    setTextContent("statisticsBop", stats.bopCount);
    setTextContent("statisticsTwist", stats.twistCount);
    setTextContent("statisticsPull", stats.pullCount);
}

// ==========================================
// RECENT GAMES TABLE
// ==========================================

export function renderRecentGames(records) {
    const table = document.getElementById("recentGamesTable");

    if (!table) {
        console.warn('Dashboard element "recentGamesTable" was not found.');
        return;
    }

    const safeRecords = Array.isArray(records)
        ? records.map((record, index) =>
            normalizeGameRecord(record, index)
        )
        : [];

    const recentGames = sortNewestFirst(safeRecords).slice(0, 5);

    if (recentGames.length === 0) {
        renderEmptyTable(table, 6, "No game records available yet.");
        return;
    }

    table.innerHTML = recentGames.map(game => {
        const accuracy = calculateAccuracy(game);

        return `
            <tr>
                <td>${escapeHTML(game.playerName)}</td>
                <td class="score">${game.score}</td>
                <td>${game.rounds}</td>
                <td>${accuracy}%</td>
                <td>
                    <span class="status completed">
                        ${escapeHTML(game.status)}
                    </span>
                </td>
                <td>${renderDeleteButton(game)}</td>
            </tr>
        `;
    }).join("");
}

// ==========================================
// LEADERBOARD CALCULATIONS
// ==========================================

export function calculateLeaderboard(records) {
    const safeRecords = Array.isArray(records)
        ? records.map((record, index) =>
            normalizeGameRecord(record, index)
        )
        : [];

    const players = {};

    safeRecords.forEach(game => {
        const playerName = game.playerName;

        if (!players[playerName]) {
            players[playerName] = {
                playerName,
                highScore: 0,
                totalScore: 0,
                gamesPlayed: 0
            };
        }

        const player = players[playerName];

        player.highScore = Math.max(player.highScore, game.score);
        player.totalScore += game.score;
        player.gamesPlayed++;
    });

    return Object.values(players)
        .map(player => ({
            ...player,
            averageScore: player.gamesPlayed > 0
                ? Math.round(
                    (player.totalScore / player.gamesPlayed) * 10
                ) / 10
                : 0
        }))
        .sort((a, b) => b.highScore - a.highScore);
}

// ==========================================
// LEADERBOARD PREVIEW
// ==========================================

export function renderLeaderboardPreview(records) {
    const container = document.getElementById("leaderboardPreview");

    if (!container) {
        console.warn('Dashboard element "leaderboardPreview" was not found.');
        return;
    }

    const players = calculateLeaderboard(records).slice(0, 5);

    if (players.length === 0) {
        container.innerHTML = `
            <div class="empty-state">No players available yet.</div>
        `;
        return;
    }

    container.innerHTML = players.map((player, index) => {
        const rankClass = ["first", "second", "third"][index] || "";

        return `
            <div class="leaderboard-item">
                <div class="rank ${rankClass}">${index + 1}</div>

                <div class="player-info">
                    <strong>${escapeHTML(player.playerName)}</strong>
                    <p>
                        ${player.gamesPlayed}
                        ${player.gamesPlayed === 1 ? "game" : "games"} played
                    </p>
                </div>

                <div class="player-score">${player.highScore}</div>
            </div>
        `;
    }).join("");
}

// ==========================================
// FULL LEADERBOARD
// ==========================================

export function renderLeaderboard(records) {
    const table = document.getElementById("leaderboardTable");

    if (!table) {
        console.warn('Dashboard element "leaderboardTable" was not found.');
        return;
    }

    const players = calculateLeaderboard(records);

    if (players.length === 0) {
        renderEmptyTable(table, 5, "No leaderboard records available yet.");
        return;
    }

    table.innerHTML = players.map((player, index) => `
        <tr>
            <td>${index + 1}</td>
            <td>${escapeHTML(player.playerName)}</td>
            <td class="score">${player.highScore}</td>
            <td>${player.gamesPlayed}</td>
            <td>${player.averageScore}</td>
        </tr>
    `).join("");
}

// ==========================================
// GAME HISTORY
// ==========================================

export function renderGameHistory(records) {
    const table = document.getElementById("historyTable");

    if (!table) {
        console.warn('Dashboard element "historyTable" was not found.');
        return;
    }

    const safeRecords = Array.isArray(records)
        ? records.map((record, index) =>
            normalizeGameRecord(record, index)
        )
        : [];

    const sortedGames = sortNewestFirst(safeRecords);

    if (sortedGames.length === 0) {
        renderEmptyTable(table, 8, "No game history available yet.");
        return;
    }

    table.innerHTML = sortedGames.map(game => `
        <tr>
            <td>${escapeHTML(game.playerName)}</td>
            <td>${escapeHTML(game.date || "—")}</td>
            <td class="score">${game.score}</td>
            <td>${game.rounds}</td>
            <td>${game.correctActions}</td>
            <td>${game.incorrectActions}</td>
            <td>${game.averageReactionTime} ms</td>
            <td>${renderDeleteButton(game)}</td>
        </tr>
    `).join("");
}

// ==========================================
// PRACTICE COACH DATA
// ==========================================

const ACTIONS = [
    {
        key: "bop",
        label: "BOP",
        correctField: "bopCorrect",
        attemptsField: "bopAttempts",
        missesField: "bopMisses",
        reactionField: "bopAverageReactionTime"
    },
    {
        key: "twist",
        label: "TWIST",
        correctField: "twistCorrect",
        attemptsField: "twistAttempts",
        missesField: "twistMisses",
        reactionField: "twistAverageReactionTime"
    },
    {
        key: "pull",
        label: "PULL",
        correctField: "pullCorrect",
        attemptsField: "pullAttempts",
        missesField: "pullMisses",
        reactionField: "pullAverageReactionTime"
    }
];

function getActionStats(records, action) {
    let correct = 0;
    let attempts = 0;
    let reactionTotal = 0;
    let reactionCount = 0;
    let recordsWithActionData = 0;

    records.forEach(game => {
        const actionAttempts = game[action.attemptsField];

        // Do not guess attempts from overall incorrect counts.
        if (actionAttempts === null) {
            return;
        }

        recordsWithActionData++;
        attempts += actionAttempts;
        correct += game[action.correctField];

        const reaction = game[action.reactionField];

        if (
            reaction !== null &&
            reaction > 0 &&
            game[action.correctField] > 0
        ) {
            reactionTotal += reaction * game[action.correctField];
            reactionCount += game[action.correctField];
        }
    });

    const accuracy = attempts > 0
        ? Math.round((correct / attempts) * 100)
        : null;

    const averageReactionTime = reactionCount > 0
        ? Math.round(reactionTotal / reactionCount)
        : null;

    return {
        correct,
        attempts,
        misses: Math.max(0, attempts - correct),
        accuracy,
        averageReactionTime,
        recordsWithActionData
    };
}

function getPlayerRecords(records, playerName) {
    return records
        .filter(game => game.playerName === playerName)
        .sort((a, b) => getGameTimestamp(a) - getGameTimestamp(b));
}

// Latest records received from Firebase/dashboard initialization.
let latestCoachRecords = [];

function getSelectedPlayerStats() {
    const select = document.getElementById("coachPlayerSelect");
    const playerName = select?.value || "";

    if (!playerName) {
        return null;
    }

    const playerRecords = getPlayerRecords(
        latestCoachRecords,
        playerName
    );

    if (playerRecords.length === 0) {
        return null;
    }

    const actions = ACTIONS.map(action => {
        const stats = getActionStats(playerRecords, action);

        return {
            action: action.label,
            correct: stats.correct,
            attempts: stats.attempts,
            misses: stats.misses,
            accuracy: stats.accuracy,
            averageCorrectReactionTime: stats.averageReactionTime
        };
    });

    return {
        playerName,
        gamesPlayed: playerRecords.length,
        actions
    };
}

// ==========================================
// AI PRACTICE COACH BUTTON
// ==========================================

function ensureAiCoachButton() {
    const recommendation = document.getElementById("coachRecommendation");

    if (!recommendation) {
        return null;
    }

    let button = document.getElementById("generateAiCoachButton");

    if (button) {
        return button;
    }

    button = document.createElement("button");
    button.type = "button";
    button.id = "generateAiCoachButton";
    button.textContent = "Generate AI Suggestion";
    button.style.marginTop = "12px";
    button.style.padding = "10px 16px";
    button.style.border = "none";
    button.style.borderRadius = "8px";
    button.style.cursor = "pointer";
    button.style.fontWeight = "600";

    recommendation.insertAdjacentElement("afterend", button);

    button.addEventListener("click", async () => {

        // Prevent duplicate requests while one is processing.
        if (button.disabled) {
            return;
        }

        const playerStats = getSelectedPlayerStats();

        if (!playerStats) {
            recommendation.textContent =
                "Select a player with completed games first.";
            return;
        }

        const hasEnoughData = playerStats.actions.some(action =>
            action.attempts >= 3 && action.accuracy !== null
        );

        if (!hasEnoughData) {
            recommendation.textContent =
                "Not enough action-specific data yet. Complete a game using the updated ESP32 sketch. At least 3 recorded attempts for one action are needed for an AI suggestion.";
            return;
        }

        // Disable the button before sending the request.
        button.disabled = true;
        button.textContent = "Generating...";
        button.style.opacity = "0.6";
        button.style.cursor = "not-allowed";

        recommendation.textContent =
            "Generating an AI practice suggestion from this player's recorded game data...";

        try {

            const suggestion =
                await generatePracticeCoachSuggestion(playerStats);

            // Firebase returns a user-friendly message for quota
            // and other Gemini errors, so display the returned text.
            recommendation.textContent = suggestion;

        } catch (error) {

            console.error(
                "AI Practice Coach request failed:",
                error
            );

            const errorMessage = String(
                error?.message || error || ""
            ).toLowerCase();

            if (
                errorMessage.includes("app check") ||
                errorMessage.includes("403") ||
                errorMessage.includes("permission")
            ) {

                recommendation.textContent =
                    "The AI request was blocked. Check Firebase AI Logic setup and App Check configuration.";

            } else {

                recommendation.textContent =
                    "The AI suggestion could not be generated. Check your internet connection and Firebase AI Logic setup, then try again.";
            }

        } finally {

            // Always re-enable the button after the request finishes.
            button.disabled = false;
            button.textContent = "Generate AI Suggestion";
            button.style.opacity = "1";
            button.style.cursor = "pointer";
        }
    });

    return button;
}

// ==========================================
// PLAYER OPTIONS
// ==========================================

function renderCoachPlayerOptions(records) {
    const select = document.getElementById("coachPlayerSelect");

    if (!select) return;

    latestCoachRecords = records;

    const currentValue = select.value;

    const names = [...new Set(
        records.map(game => game.playerName)
    )].sort((a, b) => a.localeCompare(b));

    select.innerHTML = `
        <option value="">Select a player</option>
        ${names.map(name => `
            <option value="${escapeHTML(name)}">
                ${escapeHTML(name)}
            </option>
        `).join("")}
    `;

    if (names.includes(currentValue)) {
        select.value = currentValue;
    } else if (names.length > 0) {
        select.value = names[0];
    } else {
        select.value = "";
    }

    ensureAiCoachButton();

    if (!select.dataset.coachListenerAdded) {
        select.addEventListener("change", () => {
            renderPracticeCoach(latestCoachRecords);
            renderPlayerProgress(latestCoachRecords);
        });

        select.dataset.coachListenerAdded = "true";
    }
}

// ==========================================
// RULE-BASED PRACTICE COACH SUGGESTION
// ==========================================

function renderPracticeCoach(records) {
    const container = document.getElementById("coachRecommendation");

    if (!container) return;

    const select = document.getElementById("coachPlayerSelect");
    const playerName = select?.value || "";
    const playerRecords = getPlayerRecords(records, playerName);

    if (!playerName || playerRecords.length === 0) {
        container.textContent =
            "Select a player with completed games to receive practice suggestions.";
        return;
    }

    const actionStats = ACTIONS.map(action => ({
        ...action,
        stats: getActionStats(playerRecords, action)
    }));

    const availableActions = actionStats.filter(action =>
        action.stats.accuracy !== null &&
        action.stats.attempts >= 3
    );

    if (availableActions.length === 0) {
        container.textContent =
            "Not enough action-specific data yet. Play and complete a game using the updated ESP32 sketch. At least 3 recorded attempts for an action are needed for a suggestion.";
        return;
    }

    // Lowest accuracy is the primary practice target.
    // If accuracy ties, use slower average correct reaction time.
    availableActions.sort((a, b) => {
        if (a.stats.accuracy !== b.stats.accuracy) {
            return a.stats.accuracy - b.stats.accuracy;
        }

        const aTime = a.stats.averageReactionTime ?? Infinity;
        const bTime = b.stats.averageReactionTime ?? Infinity;

        return bTime - aTime;
    });

    const target = availableActions[0];
    const stats = target.stats;

    let suggestion =
        Practice ${target.label}: ${stats.accuracy}% accuracy across ${stats.attempts} prompted attempts.;

    if (stats.misses > 0) {
        suggestion +=  There were ${stats.misses} misses on this action.;
    }

    if (stats.averageReactionTime !== null) {
        suggestion +=
             Average correct response time: ${stats.averageReactionTime} ms.;
    }

    suggestion +=
        " Focus on recognizing this prompt and responding accurately.";

    container.textContent = suggestion;
}

// ==========================================
// PROGRESS OVER TIME
// ==========================================

function getPeriodStats(games) {
    const correct = games.reduce(
        (sum, game) => sum + game.correctActions,
        0
    );

    const incorrect = games.reduce(
        (sum, game) => sum + game.incorrectActions,
        0
    );

    const total = correct + incorrect;

    const accuracy = total > 0
        ? Math.round((correct / total) * 100)
        : null;

    const reactionTimes = games
        .map(game => game.averageReactionTime)
        .filter(value => value > 0);

    const averageReactionTime = reactionTimes.length > 0
        ? Math.round(
            reactionTimes.reduce((sum, value) => sum + value, 0) /
            reactionTimes.length
        )
        : null;

    return {
        games: games.length,
        accuracy,
        averageReactionTime
    };
}

function formatChange(value, unit = "%") {
    if (value === null || !Number.isFinite(value)) {
        return "Not enough data";
    }

    const sign = value > 0 ? "+" : "";
    return ${sign}${value}${unit};
}

function renderPlayerProgress(records) {
    const container = document.getElementById("coachProgress");

    if (!container) return;

    const select = document.getElementById("coachPlayerSelect");
    const playerName = select?.value || "";
    const playerRecords = getPlayerRecords(records, playerName);

    if (playerRecords.length < 4) {
        container.textContent =
            "Play at least 4 games to begin comparing progress.";
        return;
    }

    // Compare the most recent 3 games with the 3 games before them.
    const recentGames = playerRecords.slice(-3);
    const previousGames = playerRecords.slice(-6, -3);

    if (previousGames.length === 0) {
        container.textContent =
            "Play more games to compare recent performance with earlier games.";
        return;
    }

    const recent = getPeriodStats(recentGames);
    const previous = getPeriodStats(previousGames);

    const accuracyChange =
        recent.accuracy !== null && previous.accuracy !== null
            ? recent.accuracy - previous.accuracy
            : null;

    const reactionChange =
        recent.averageReactionTime !== null &&
        previous.averageReactionTime !== null
            ? recent.averageReactionTime - previous.averageReactionTime
            : null;

    let message =
        Comparing the latest ${recent.games} game(s) with the previous ${previous.games} game(s). ;

    if (accuracyChange !== null) {
        if (accuracyChange > 0) {
            message +=
                Accuracy improved by ${accuracyChange} percentage points. ;
        } else if (accuracyChange < 0) {
            message +=
                Accuracy decreased by ${Math.abs(accuracyChange)} percentage points. ;
        } else {
            message += "Accuracy stayed the same. ";
        }
    } else {
        message += "There isn't enough accuracy data to compare. ";
    }

    if (reactionChange !== null) {
        if (reactionChange < 0) {
            message +=
                Average reaction time improved by ${Math.abs(reactionChange)} ms.;
        } else if (reactionChange > 0) {
            message +=
                Average reaction time increased by ${reactionChange} ms.;
        } else {
            message += "Average reaction time stayed the same.";
        }
    } else {
        message += " There isn't enough reaction-time data to compare.";
    }

    container.textContent = message;
}

function renderPracticeAndProgress(records) {
    renderCoachPlayerOptions(records);
    renderPracticeCoach(records);
    renderPlayerProgress(records);
}

// ==========================================
// INITIALIZE DASHBOARD
// ==========================================

export function initializeDashboard(records = gameRecords) {
    const safeRecords = Array.isArray(records)
        ? records.map((record, index) =>
            normalizeGameRecord(record, index)
        )
        : [];

    renderDashboardStats(safeRecords);
    renderRecentGames(safeRecords);
    renderLeaderboardPreview(safeRecords);
    renderLeaderboard(safeRecords);
    renderGameHistory(safeRecords);

    renderPracticeAndProgress(safeRecords);

    console.log(
        Dashboard initialized with ${safeRecords.length} game record(s).
    );
}
Israel
import { initializeDashboard } from "./js/dashboard.js";

import {
    saveCurrentPlayerName,
    listenToGameRecords,
    deleteGameRecord
} from "./js/firebase-service.js";

// ==========================================
// PAGE NAVIGATION
// ==========================================

const navLinks = document.querySelectorAll(".nav-link");
const pages = document.querySelectorAll(".page");
const pageTitle = document.getElementById("pageTitle");

const pageTitles = {
    dashboard: "Dashboard",
    leaderboard: "Leaderboard",
    history: "Game History",
    statistics: "Statistics"
};

function showPage(pageName) {
    pages.forEach(page => {
        page.classList.remove("active");
    });

    navLinks.forEach(link => {
        link.classList.remove("active");
    });

    const selectedPage =
        document.getElementById(pageName + "Page");

    if (selectedPage) {
        selectedPage.classList.add("active");
    }

    const selectedLink =
        document.querySelector(
            .nav-link[data-page="${pageName}"]
        );

    if (selectedLink) {
        selectedLink.classList.add("active");
    }

    if (pageTitle) {
        pageTitle.textContent =
            pageTitles[pageName] || "Dashboard";
    }
}

// ==========================================
// SIDEBAR EVENTS
// ==========================================

navLinks.forEach(link => {
    link.addEventListener("click", event => {
        event.preventDefault();

        showPage(link.dataset.page);
    });
});

// ==========================================
// VIEW ALL BUTTONS
// ==========================================

document.querySelectorAll("[data-page]").forEach(button => {
    button.addEventListener("click", event => {
        const pageName = button.dataset.page;

        if (!pageName) {
            return;
        }

        event.preventDefault();
        showPage(pageName);
    });
});

// ==========================================
// SAVE PLAYER NAME FROM LAPTOP
// ==========================================

const playerNameForm = document.getElementById("playerNameForm");
const playerNameInput = document.getElementById("playerNameInput");
const playerNameStatus = document.getElementById("playerNameStatus");
const savePlayerNameButton = document.getElementById("savePlayerNameButton");

if (playerNameForm) {
    playerNameForm.addEventListener("submit", async event => {
        event.preventDefault();

        const playerName = playerNameInput.value.trim();

        if (!playerName) {
            playerNameStatus.textContent =
                "Please enter a player name.";
            return;
        }

        if (playerName.length > 40) {
            playerNameStatus.textContent =
                "Player name must be 40 characters or fewer.";
            return;
        }

        savePlayerNameButton.disabled = true;
        playerNameStatus.textContent = "Saving player name...";

        try {
            await saveCurrentPlayerName(playerName);

            playerNameStatus.textContent =
                Saved "${playerName}". The player can now press BOP on the ESP32 to start.;

            playerNameInput.value = "";
        } catch (error) {
            console.error("Could not save player name:", error);

            playerNameStatus.textContent =
                "Could not save the name. Check the Firebase connection and database rules.";
        } finally {
            savePlayerNameButton.disabled = false;
        }
    });
}

// ==========================================
// DELETE ONE GAME RECORD
// Works in Recent Games and Game History
// ==========================================

document.addEventListener("click", async event => {
    const deleteButton = event.target.closest("[data-delete-game]");

    if (!deleteButton) {
        return;
    }

    const recordId = deleteButton.dataset.deleteGame;
    const playerName = deleteButton.dataset.playerName || "this player";
    const score = deleteButton.dataset.gameScore || "0";

    if (!recordId) {
        alert("This game record does not have a valid Firebase ID.");
        return;
    }

    const confirmed = confirm(
        Delete this game record?\n\nPlayer: ${playerName}\nScore: ${score}\n\nThis action cannot be undone.
    );

    if (!confirmed) {
        return;
    }

    deleteButton.disabled = true;
    deleteButton.textContent = "Deleting...";

    try {
        await deleteGameRecord(recordId);

        // The Firebase listener will update the tables and statistics.
    } catch (error) {
        console.error("Could not delete game record:", error);

        alert(
            "Could not delete this game record. Check your Firebase connection and database rules."
        );

        deleteButton.disabled = false;
        deleteButton.textContent = "Delete";
    }
});

// ==========================================
// AUTOMATIC FIREBASE GAME-HISTORY UPDATES
// ==========================================

function startDashboard() {
    console.log("Starting Firebase game-history listener...");

    listenToGameRecords(
        records => {
            console.log(
                Firebase updated: ${records.length} game records received.
            );

            initializeDashboard(records);
        },
        error => {
            console.error(
                "Dashboard could not receive Firebase updates:",
                error
            );
        }
    );
}

startDashboard();

console.log("Bop Twist Pull dashboard loaded.");
console.log("Current mode: Firebase realtime updates");
