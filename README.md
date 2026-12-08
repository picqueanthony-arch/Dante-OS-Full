# Dante OS

**[Français](#français) · [English](#english)**

<p align="center">
  <img src="captures/core-1-linux.jpg" width="24%"> <img src="captures/core-2-bureau.jpg" width="24%"> <img src="captures/core-3-recettes.jpg" width="24%"> <img src="captures/core-6-agent.jpg" width="24%">
</p>
<p align="center">
  <img src="captures/1-bureau.jpg" width="24%"> <img src="captures/2-ruche.jpg" width="24%"> <img src="captures/3-effets.jpg" width="24%"> <img src="captures/4-bulles.jpg" width="24%">
</p>

<p align="center">
  🌐 <a href="https://danteos.fr">danteos.fr</a> · 💬 <a href="https://discord.gg/XcstyCwGuP">Discord</a> · 🟠 <a href="https://www.reddit.com/r/Dantes_OS/">r/Dantes_OS</a> · 📦 <a href="https://apkpure.com/p/com.dante">APKPure</a>
</p>

## Français

**Ton écran d'accueil devient un univers.**

Dante OS est un univers Android sombre et vivant : 38 modules (données en direct, actus, fichiers, SSH, musique, Dante IA sur le téléphone, Dante FX, Dante Engine…), sans publicité, sans statistiques, sans compte.

Sur un téléphone rooté, l'univers s'ouvre encore plus grand avec **Dante Core** : un vrai Linux (Debian) dans ton téléphone, ses outils, Kali, VS Code, les tâches programmées, la Fabrique… et **Genesis**.

✨ **Genesis** : tu dis ce que tu veux, ton téléphone le crée. Une galaxie à faire tourner du doigt, un convertisseur vidéo → MP3, un minuteur… Genesis prépare la demande, l'IA de ton choix écrit la mini-app, Dante la lance, et tu la poses sur ton bureau.

🔒 **Pas open source ?** Voici [pourquoi faire confiance à Dante OS](CONFIANCE.md) : ce qu'il ne fait pas, ce qui part sur Internet, et comment tout vérifier toi-même.

| | Sans root | **Téléphone rooté** |
|---|---|---|
| L'univers : bureau, dock, Ruche, effets, widgets | ✅ | ✅ |
| La plupart des modules, Dante IA, Dante FX, Dante Engine | ✅ | ✅ |
| Verrouiller et cacher tes applis (ton empreinte à l'ouverture) | ✅ | ✅ |
| Anti-arnaque : une carte te prévient quand un message ou un appel ressemble à une arnaque, et peut bloquer le démarchage | ✅ | ✅ |
| La Cage : Google enfermé à part, ton téléphone sans Google | ✅ | ✅ |
| Fantôme : tes applis par le réseau Tor (Dante Pro) | — | ✅ |
| Dante Core (Linux, outils, Kali, VS Code), Genesis | — | ✅ |

### Dante Core en images

<p align="center">
  <img src="captures/core-1-linux.jpg" width="32%"> <img src="captures/core-2-bureau.jpg" width="32%"> <img src="captures/core-3-recettes.jpg" width="32%">
</p>
<p align="center">
  <img src="captures/core-4-outils.jpg" width="32%"> <img src="captures/core-5-vscode.jpg" width="32%"> <img src="captures/core-6-agent.jpg" width="32%">
</p>
<p align="center">
  <img src="captures/core-7-genesis.jpg" width="32%"> <img src="captures/core-8-labo-ia.jpg" width="32%"> <img src="captures/core-9-kali.jpg" width="32%">
</p>

### Gratuit, et Dante Pro

L'univers est gratuit, pour toujours : bureau, dock et ses effets, widgets, dossiers, icônes. Tous les modules s'ouvrent et se voient.
**Dante Pro** (9,99 €, une seule fois) débloque les usages avancés : Dante Core, Dante IA, Dante Engine, Dante FX, sources illimitées, serveurs SMB/FTP/SFTP…

Dans Dante OS : **Dante Pro ▸ Payer avec PayPal** (écris ton adresse email dans le message), tu reçois ta clé par email, tu la colles dans Dante. Il faut Internet une fois pour l'activer ; ensuite elle marche pour toujours, même sans connexion, sur 3 téléphones.

### Installer

1. Télécharge **Dante-OS-6.4.0-Full.apk** dans [Releases](../../releases) (ou sur [APKPure](https://apkpure.com/p/com.dante)).
2. Ouvre l'APK et autorise l'installation depuis cette source.
3. Pour Dante Core, Genesis et les modules root : un téléphone rooté (Magisk ou KernelSU). Sans root, tout le reste marche.

Android 10 ou plus récent, téléphone ARM 64 bits. Testé sur OnePlus 13 (Android 16), Pixel et Fold (émulateurs Android 16 et 17).

**Vérifier que l'APK est le vrai** : empreinte SHA-256 du certificat de signature
`78:FE:D6:BF:09:A3:EF:4D:CD:B7:C2:5F:F8:8E:E5:DA:EF:36:85:71:FA:AE:72:88:BE:C4:4C:4E:6C:1B:82:D7`
(une copie re-signée par quelqu'un d'autre refuse les clés Dante Pro).

### Les compagnons de l'univers

- **Dante Tube** : des vidéos sans pub, avec gestes, vrai plein écran et thèmes Dante. **Depuis Dante OS 6, il est dans Dante OS** : rien à installer à part. Son bouton Télécharger a besoin du module **Dante DL** (Magisk, rooté seulement), dans [Releases](../../releases).
- **Dante Web** : le navigateur privé de l'univers (moteur Firefox, uBlock Origin intégré, pas de Google, coffre à mots de passe). **Dante-Web-1.2.2.apk** est dans [Releases](../../releases). Il marche seul sur n'importe quel Android 10+ ; avec Dante OS, il devient un module Dante.

### Bon usage

Les outils de sécurité de Dante Core (scan réseau, audit…) ne s'utilisent que sur **tes** appareils et **tes** réseaux.

Beau ne veut pas dire magique : plus tu bloques (pare-feu, filtre DNS, Ménage, Fantôme…), plus des applis peuvent arrêter de marcher. **Dante te prévient** quand un de ses modules empêche une appli de marcher, mais c'est toi qui décides.

### Confidentialité

Aucun traqueur, aucune statistique, aucune publicité. Tout est expliqué ici : **[politique de confidentialité](https://danteos.fr/dante-os-confidentialite/full.html)**.

Le code source de Dante OS n'est pas public : ce dépôt contient seulement l'appli, ses captures et cette page.
Dante OS a été imaginé et créé par Dante, qui teste chaque version sur son propre téléphone.
Contact : [dante@danteos.fr](mailto:dante@danteos.fr) · [Discord](https://discord.gg/XcstyCwGuP) · [r/Dantes_OS](https://www.reddit.com/r/Dantes_OS/)

---

## English

**Your home screen becomes a universe.**

Dante OS is a dark, living Android universe: 38 modules (live data, news, files, SSH, music, on-phone Dante AI, Dante FX, Dante Engine…), no ads, no analytics, no account.

On a rooted phone, the universe opens even wider with **Dante Core**: a real Linux (Debian) inside your phone, its tools, Kali, VS Code, scheduled tasks, the Workshop… and **Genesis**.

✨ **Genesis**: say what you want, your phone creates it. A galaxy you spin with your finger, a video → MP3 converter, a timer… Genesis writes the request, the AI of your choice writes the mini-app, Dante runs it, and you pin it to your desktop.

💬 The [Discord](https://discord.gg/XcstyCwGuP) is French-speaking: click « J'ai un téléphone rooté » (I have a rooted phone) to open the Root & Dante Core channels. [r/Dantes_OS](https://www.reddit.com/r/Dantes_OS/) welcomes posts in English.

🔒 **Not open source?** Here is [why you can trust Dante OS](CONFIANCE.md#english): what it does not do, what goes to the Internet, and how to check it all yourself.

| | Without root | **Rooted phone** |
|---|---|---|
| The universe: desktop, dock, Hive, effects, widgets | ✅ | ✅ |
| Most modules, Dante AI, Dante FX, Dante Engine | ✅ | ✅ |
| Lock and hide your apps (your fingerprint when opening) | ✅ | ✅ |
| Scam shield: a card warns you when a message or a call looks like a scam, and can block telemarketing | ✅ | ✅ |
| The Cage: Google locked away, your phone Google-free | ✅ | ✅ |
| Fantôme: your apps through the Tor network (Dante Pro) | — | ✅ |
| Dante Core (Linux, tools, Kali, VS Code), Genesis | — | ✅ |

### Dante Core in pictures

<p align="center">
  <img src="captures/core-1-linux.jpg" width="32%"> <img src="captures/core-2-bureau.jpg" width="32%"> <img src="captures/core-3-recettes.jpg" width="32%">
</p>
<p align="center">
  <img src="captures/core-4-outils.jpg" width="32%"> <img src="captures/core-5-vscode.jpg" width="32%"> <img src="captures/core-6-agent.jpg" width="32%">
</p>
<p align="center">
  <img src="captures/core-7-genesis.jpg" width="32%"> <img src="captures/core-8-labo-ia.jpg" width="32%"> <img src="captures/core-9-kali.jpg" width="32%">
</p>

### Free, and Dante Pro

The universe is free, for good: desktop, dock and its effects, widgets, folders, icons. Every module opens and can be explored.
**Dante Pro** (€9.99, once) unlocks the advanced use: Dante Core, Dante AI, Dante Engine, Dante FX, unlimited sources, SMB/FTP/SFTP servers…

In Dante OS: **Dante Pro ▸ Pay with PayPal** (write your email address in the message), you receive your key by email, you paste it in Dante. It needs the Internet once to activate; after that it works for good, even offline, on 3 phones.

### Install

1. Download **Dante-OS-6.4.0-Full.apk** from [Releases](../../releases) (or from [APKPure](https://apkpure.com/p/com.dante)).
2. Open the APK and allow installs from this source.
3. For Dante Core, Genesis and the root modules: a rooted phone (Magisk or KernelSU). Without root, everything else works.

Android 10 or newer, 64-bit ARM phone. Tested on OnePlus 13 (Android 16), Pixel and Fold (Android 16 and 17 emulators).

**Check the APK is genuine**: SHA-256 of the signing certificate
`78:FE:D6:BF:09:A3:EF:4D:CD:B7:C2:5F:F8:8E:E5:DA:EF:36:85:71:FA:AE:72:88:BE:C4:4C:4E:6C:1B:82:D7`
(a copy re-signed by someone else refuses Dante Pro keys).

### Companions of the universe

- **Dante Tube**: videos without ads, with gestures, true fullscreen and Dante themes. **Since Dante OS 6, it lives inside Dante OS**: nothing separate to install. Its download button needs the **Dante DL** module (Magisk, rooted only), in [Releases](../../releases).
- **Dante Web**: the private browser of the universe (Firefox engine, uBlock Origin built in, no Google, password vault). **Dante-Web-1.2.2.apk** is in [Releases](../../releases). It works on its own on any Android 10+; with Dante OS, it becomes a Dante module.

### Fair use

Dante Core's security tools (network scan, audit…) are only for **your** devices and **your** networks.

Beautiful doesn't mean magic: the more you block (firewall, DNS filter, Cleanup, Fantôme…), the more apps may stop working. **Dante gives you a heads-up** when one of its modules stops an app from working, but you're the one who decides.

### Privacy

No tracker, no statistics, no ads. Everything is explained here: **[privacy policy](https://danteos.fr/dante-os-confidentialite/full.html)**.

Dante OS source code is not public: this repository only holds the app, its screenshots and this page.
Dante OS was imagined and created by Dante, who tests every version on his own phone.
Contact: [dante@danteos.fr](mailto:dante@danteos.fr) · [Discord](https://discord.gg/XcstyCwGuP) · [r/Dantes_OS](https://www.reddit.com/r/Dantes_OS/)
