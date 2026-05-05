# LAB 16 : Inspection HTTPS Android : Désactivation du SSL Pinning avec Objection + Proxy (Burp/mitmproxy)
**Auteur :** Zaynab Bellafrikh (4IIR-G2)  
**Institution :** EMSI - École Marocaine des Sciences de l'Ingénieur  


> **Objectif** : Utiliser Objection (surcouche Frida) pour désactiver le SSL Pinning d'une application Android, intercepter son trafic HTTPS en clair via un proxy (Burp Suite / mitmproxy), et valider la capture des requêtes.

---

## Table des matières

1. [Objectifs](#objectifs)
2. [Prérequis](#prérequis)
3. [Vérifications rapides](#vérifications-rapides)
4. [Étape 1 — Installer Objection et Frida côté PC](#étape-1--installer-objection-et-frida-côté-pc)
5. [Étape 2 — Préparer l'appareil et démarrer frida-server](#étape-2--préparer-lappareil-et-démarrer-frida-server)
6. [Étape 3 — Configurer le proxy et installer la CA](#étape-3--configurer-le-proxy-et-installer-la-ca)
7. [Étape 4 — Lancer l'app avec Objection et désactiver le pinning](#étape-4--lancer-lapp-avec-objection-et-désactiver-le-pinning)
8. [Étape 5 — Validation](#étape-5--validation)
9. [Dépannage](#dépannage)
10. [Livrables](#livrables)

---

## Objectifs

- Installer et utiliser **Objection** (surcouche Frida) pour désactiver le SSL Pinning d'une app Android.
- Mettre en place un **proxy** (Burp Suite / mitmproxy) et installer le certificat CA sur l'appareil.
- Lancer l'app avec Objection et exécuter `android sslpinning disable` efficacement (spawn ou attach).
- **Valider** la capture du trafic HTTPS en clair et dépanner les cas courants.

---

## Prérequis

| Composant | Détail |
|-----------|--------|
| OS | Windows (PowerShell), macOS ou Linux |
| Python | 3.8+ avec `pip` |
| ADB | [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) |
| Frida | PC + `frida-server` Android — **versions identiques** |
| Appareil Android | Android 8+ avec **Débogage USB** activé |
| Proxy | Burp Suite ou mitmproxy sur le PC |

---

## Vérifications rapides

Avant de démarrer, assurez-vous que les outils de base sont bien installés et accessibles dans votre terminal :

```bash
python --version
pip --version
adb version
```

<img width="1190" height="235" alt="image" src="https://github.com/user-attachments/assets/42c30a7d-c3bf-454b-b3d4-aea5e286c47c" />

> Python 3.13.0, pip 26.1, ADB 1.0.41 — tout est en ordre.

---

## Étape 1 — Installer Objection et Frida côté PC

### Option recommandée (environnement isolé avec pipx)

```bash
pip install --user pipx
pipx ensurepath
pipx install objection
```

### Option via pip classique

```bash
pip install --upgrade objection frida frida-tools
```

### Vérification

```bash
objection --version
frida --version
python -c "import frida; print(frida.__version__)"
```

<img width="1478" height="600" alt="image" src="https://github.com/user-attachments/assets/da96721d-d25a-4479-b94a-394daaf77eef" />

<img width="784" height="677" alt="image" src="https://github.com/user-attachments/assets/e920532f-f063-41d7-9c8e-9959c830b7af" />


> Objection version 1.12.4 — installation réussie.

> **Note Windows :** si `objection` n'est pas reconnu, ajoutez le dossier `Scripts` de Python au PATH :
> `%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts`

---

## Étape 2 — Préparer l'appareil et démarrer frida-server

### 2.1 — Activer le Débogage USB et vérifier la connexion

```bash
adb devices
```

Acceptez l'empreinte de débogage sur l'appareil si demandé.

### 2.2 — Identifier l'architecture CPU

```bash
adb shell getprop ro.product.cpu.abi
# Exemple : x86, x86_64, arm64-v8a, armeabi-v7a
```

### 2.3 — Télécharger frida-server

Rendez-vous sur [https://github.com/frida/frida/releases](https://github.com/frida/frida/releases) et téléchargez :

```
frida-server-<même_version_que_frida_pc>-android-<arch>.xz
```

Décompressez l'archive (7-Zip sous Windows).

### 2.4 — Pousser et démarrer frida-server sur l'appareil

```bash
adb push frida-server-17.9.1-android-x86 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

<img width="1386" height="237" alt="image" src="https://github.com/user-attachments/assets/0824d7a2-45c6-4511-8abf-316693068cdf" />

> Fichier poussé (24.7 MB/s), permissions définies, serveur démarré en écoute.

### 2.5 — (Optionnel) Forwarding de ports

```bash
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### 2.6 — Vérifier la visibilité de l'appareil par Frida

```bash
frida-ps -Uai
```

<img width="808" height="687" alt="image" src="https://github.com/user-attachments/assets/e5132e28-b2e6-4844-acab-59485330944b" />

> L'appareil est détecté et les applications en cours d'exécution sont listées (PID, Nom, Identifiant).

> ** Versions alignées :** `frida --version` (PC) doit correspondre **exactement** à la version du `frida-server` téléchargé.

---

## Étape 3 — Configurer le proxy et installer la CA

### 3.1 — Configurer Burp Suite

Lancez Burp Suite sur le PC et configurez le listener proxy sur le port `8080` en écoutant sur **toutes les interfaces** :

<img width="826" height="562" alt="image" src="https://github.com/user-attachments/assets/5a4f8cb6-ab60-47dd-98e5-d48ab55b184c" />

> `Bind to port: 8080` — `Bind to address: All interfaces`

### 3.2 — Configurer le proxy Wi-Fi sur l'appareil Android

Sur le téléphone, allez dans **Paramètres Wi-Fi → Modifier le réseau** et renseignez :

- **Proxy :** Manuel
- **Hostname :** adresse IP du PC (ex: `192.168.8.74`)
- **Port :** `8080`

<img width="371" height="810" alt="image" src="https://github.com/user-attachments/assets/7d134391-4612-4978-b5e7-4b17a5dcc7b3" />

### 3.3 — Installer le certificat CA du proxy

- **Burp Suite :** visitez `http://burp` depuis le navigateur du téléphone pour télécharger le certificat, puis installez-le.
- **mitmproxy :** visitez `http://mitm.it` → choisissez Android → installez.

> **Remarques importantes :**
> - Le SSL Pinning désactivé ne remplace pas la présence d'une CA : l'app acceptera tout certificat validé par votre TrustManager permissif.
> - Si l'app ignore les CA utilisateur (Network Security Config restrictive), le patch Objection s'en charge en neutralisant OkHttp/TrustManagers.
> - **Validation rapide :** ouvrez un navigateur sur le téléphone et visitez un site HTTPS — les requêtes doivent apparaître dans Burp.

---

## Étape 4 — Lancer l'app avec Objection et désactiver le pinning

### 4.1 — Identifier le package de l'application cible

```bash
frida-ps -Uai
# PowerShell : frida-ps -Uai | Select-String -Pattern "firestorm"
```

<img width="973" height="110" alt="image" src="https://github.com/user-attachments/assets/61b47627-8797-4c34-a10f-edcf20eb55a7" />

> Dans cet exemple, l'app cible est `com.pwnsec.firestorm`.

### 4.2 — Stratégie 1 : Injection au démarrage (spawn) —  Recommandée

Utilisée quand l'app effectue le pinning très tôt au démarrage :

```bash
objection -g com.pwnsec.firestorm explore --startup-command "android sslpinning disable"
```


<img width="1435" height="412" alt="image" src="https://github.com/user-attachments/assets/308ea580-2528-4c62-9cdb-13a58585cfb7" />

> Objection démarre l'app, injecte Frida, et exécute automatiquement `android sslpinning disable`.

### 4.3 — Stratégie 2 : Attache à une app déjà ouverte (attach)

Utile si le spawn provoque un crash de l'application :

```bash
# Ouvrez l'app normalement sur le téléphone, puis :
objection -g com.pwnsec.firestorm explore

# Une fois dans la console Objection :
android sslpinning disable
```


<img width="1267" height="143" alt="image" src="https://github.com/user-attachments/assets/466e166f-8783-4ebf-8f38-91ff23cafd26" />

> Les hooks sont installés : `Custom TrustManager ready`, `TrustManagerImpl.verifyChain()` et `checkTrustedRecursive()` sont surchargés. Le job `android-sslpinning-disable` est enregistré.

### 4.4 — Commandes utiles dans la console Objection

```bash
help android sslpinning
android hooking search classes pin     # recherche de classes liées au pinning
android hooking list activities        # lister les activités de l'app
```

