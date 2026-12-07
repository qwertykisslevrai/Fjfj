#include <WiFi.h>
#include <WebServer.h>
#include <DNSServer.h>
#include <ESP_Mail_Client.h>

// 1. Wi-Fi avec accès Internet (pour envoyer le mail)
const char* sta_ssid = "TON_WIFI_BOX";
const char* sta_pass = "MOT_DE_PASSE_BOX";

// 2. Nom du réseau Wi-Fi diffusé par l'ESP32
const char* ap_ssid = "ESP32-Mot";

// 3. Configuration mail (Gmail)
#define SMTP_HOST "smtp.gmail.com"
#define SMTP_PORT 465
#define SENDER_EMAIL "qwertykiss98@gmail.com"
#define APP_PASSWORD "xxxx xxxx xxxx xxxx" // Mot de passe d'application Google (16 lettres)
#define RECIPIENT_EMAIL "qwertykiss98@gmail.com"

DNSServer dnsServer;
WebServer server(80);
SMTPSession smtp;

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta charset="UTF-8">
  <title>Envoyer un mot</title>
</head>
<body style="font-family:sans-serif; text-align:center; margin-top:60px;">
  <h2>Entre un mot</h2>
  <form action="/send" method="POST">
    <input type="text" name="mot" placeholder="Ton mot..." required style="padding:10px; font-size:16px;">
    <br><br>
    <button type="submit" style="padding:10px 24px; font-size:16px;">Envoyer</button>
  </form>
</body>
</html>
)rawliteral";

bool envoyerEmail(String mot) {
  Session_Config config;
  config.server.host_name = SMTP_HOST;
  config.server.port = SMTP_PORT;
  config.login.email = SENDER_EMAIL;
  config.login.password = APP_PASSWORD;
  config.time.ntp_server = "pool.ntp.org";

  SMTP_Message message;
  message.sender.name = "ESP32";
  message.sender.email = SENDER_EMAIL;
  message.subject = "Nouveau mot recu depuis l'ESP32";
  message.addRecipient("Moi", RECIPIENT_EMAIL);
  message.text.content = ("Mot recu : " + mot).c_str();

  if (!smtp.connect(&config)) {
    return false;
  }

  bool ok = MailClient.sendMail(&smtp, &message);
  smtp.closeSession();
  return ok;
}

void handleRoot() {
  server.send(200, "text/html", index_html);
}

void handleSend() {
  if (server.hasArg("mot")) {
    String mot = server.arg("mot");
    if (envoyerEmail(mot)) {
      server.send(200, "text/html", "<h3>Mot envoye a qwertykiss98@gmail.com !</h3><a href='/'>Envoyer un autre mot</a>");
    } else {
      server.send(500, "text/html", "<h3>Echec de l'envoi du mail.</h3><a href='/'>Reessayer</a>");
    }
  } else {
    server.send(400, "text/plain", "Champ manquant");
  }
}

void setup() {
  Serial.begin(115200);

  WiFi.mode(WIFI_AP_STA);
  WiFi.softAP(ap_ssid);
  WiFi.begin(sta_ssid, sta_pass);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWi-Fi box connecte !");
  Serial.print("IP Point d'Acces : ");
  Serial.println(WiFi.softAPIP());

  dnsServer.start(53, "*", WiFi.softAPIP());

  server.on("/", handleRoot);
  server.on("/send", HTTP_POST, handleSend);
  server.onNotFound(handleRoot);
  server.begin();
}

void loop() {
  dnsServer.processNextRequest();
  server.handleClient();
}
