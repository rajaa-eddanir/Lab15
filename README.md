# Analyse Dynamique Android : Inspection TLS/HTTPS et Gestion du SSL Pinning

---

## Contexte

Ce laboratoire porte sur l'analyse dynamique d'une application Android dans le cadre de l'interception du trafic HTTPS et du contournement du SSL Pinning. L'objectif est d'injecter un script Frida pour neutraliser les mecanismes de validation de certificat, puis de capturer les requetes en clair via un proxy d'interception (Burp Suite).

---

## Environnement de travail

| Composant | Detail |
|---|---|
| Outil d'instrumentation | Frida 17.9.1 |
| Proxy d'interception | Burp Suite |
| Cible | Application Android (emulateur / appareil physique) |
| Transport | Wi-Fi avec proxy manuel (192.168.100.57:8080) |
| Challenge | Certificate Pinning Bypass - Challenge 10 (HARD) |

---

## Etape 1 - Configuration du proxy Wi-Fi sur l'appareil Android

Le proxy HTTP est configure manuellement dans les parametres Wi-Fi de l'appareil Android pour rediriger tout le trafic vers Burp Suite.

![Configuration du proxy Wi-Fi Android](Lab_R/proxy%20config.png)

**Parametres appliques :**

- Proxy hostname : `192.168.100.57`
- Proxy port : `8080`
- Mode : Manuel

> Note : Le proxy HTTP est utilise par le navigateur, mais peut ne pas etre utilise automatiquement par les autres applications. Le trafic applicatif necessite donc un contournement supplementaire au niveau du SSL Pinning.

---

## Etape 2 - Verification du proxy dans Burp Suite

Avant d'injecter le script Frida, la connectivite du proxy est verifiee en naviguant depuis le navigateur de l'appareil Android. Une requete Google est interceptee et visible dans l'onglet Proxy > Intercept de Burp Suite.

![Confirmation du proxy via Burp Suite](Lab_R/confirm%20proxy.png)

La requete contient bien les en-tetes complets : `User-Agent`, `Cookie`, `Accept`, `Sec-Fetch-*`, ce qui confirme que le proxy est operationnel.

![Navigation de test depuis l'appareil](Lab_R/testweb.png)

---

## Etape 3 - Observation de l'echec initial du Certificate Pinning

Sans contournement actif, l'application refuse la connexion car le certificat de Burp Suite n'est pas reconnu comme ancre de confiance.

![Echec du certificate pinning - exception Java](Lab_R/certificate_pinning.png)

L'exception levee est :

```
java.security.cert.CertPathValidatorException: Trust anchor for certification path not found
```

Ce comportement confirme que l'application implemente un SSL Pinning actif, rendant l'interception impossible sans intervention.

---

## Etape 4 - Script Frida de contournement SSL

Le script `hello.js` est utilise pour patcher dynamiquement les mecanismes de validation TLS de l'application au moment de l'execution.

![Script Frida hello.js - SSLContext.init hook](Lab_R/script.png)

**Mecanismes couverts par le script :**

- **Anti-Exit** : bloque les appels a `System.exit()` pour empecher l'application de se terminer lors de la detection de l'instrumentation (utile pour les challenges de type "Uncrackable").
- **SSLContext.init** : surcharge l'initialisation du contexte SSL pour injecter un `TrustManager` permissif qui accepte tous les certificats.
- **X509TrustManager personnalise** : les methodes `checkClientTrusted`, `checkServerTrusted` et `getAcceptedIssuers` sont remplacees par des implementations vides ou neutres.
- **Hooks complementaires** : le script couvre egalement `com.android.org.conscrypt.TrustManagerImpl` et les `RootTrustManager` pour assurer une couverture universelle.

---

## Etape 5 - Injection du script et journaux Frida

Le script est injecte dans le processus cible via la commande suivante :

```bash
frida -H 127.0.0.1:27042 -p 7635 -l hello.js
```

![Journal Frida - SSL bypass confirme](Lab_R/log%20frida.png)

**Sortie console confirmant le bypass :**

```
[+] SSL bypass: Anti-Exit hook installe
[+] SSL bypass: SSLContext.init patched
[+] SSL bypass: com.android.org.conscrypt.TrustManagerImpl patched

[*] --- Universal SSL Pinning Bypass Installed ---
[*] --- Surveillance du trafic en cours... ---

[Remote::PID::7635] -> [+] SSL bypass: Custom TrustManager: android.security.net.config.RootTrustManager.checkServerTrusted
```

Chaque ligne `[+] SSL bypass:` confirme qu'un hook a ete installe avec succes sur un point de validation TLS different.

---

## Etape 6 - Bypass confirme et connexion HTTPS reussie

Apres injection du script, l'application peut etablir une connexion HTTPS sans rejeter le certificat de Burp Suite.

![Bypass reussi - Connexion HTTPS confirmee](Lab_R/bypass%20réussie.png)

Le message affiche en bas de l'ecran indique : **"Successful connection over HTTPS!"**, ce qui valide le succes du contournement.

---

## Etape 7 - Capture du trafic HTTPS dans Burp Suite

Les requetes HTTPS emises par l'application sont desormais visibles en clair dans Burp Suite, avec l'URL, les en-tetes et le corps de la reponse JSON.

![Requete HTTPS interceptee dans Burp Suite](Lab_R/confirmed.png)

**Detail de la requete interceptee :**

- Methode : `GET /json HTTP/1.1`
- Host : `httpbin.io`
- User-Agent : `okhttp/4.9.0`
- Reponse : `HTTP/1.1 200 OK` avec un corps JSON valide

La reponse contient un objet `slideshow` avec des metadonnees et des slides, confirme que la totalite du trafic applicatif est desormais accessible en clair.

---


