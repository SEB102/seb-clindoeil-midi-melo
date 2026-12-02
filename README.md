# SEB-CLINDOEIL-MIDI-MÉLO

Les yeux jouent une mélodie : l'ouverture des paupières (détectée par MediaPipe Face Landmarker) est répartie sur une gamme.

Sorties : **Audio (piano)**, **MIDI** (note ou contrôleur), **OSC** (entier 0–127). Une seule application pour Mac et Windows.

## Lancer (Mac ou Windows)
- **Mac** : double-clic sur `lancer.command`. Prérequis : Node.js.
- **Windows** : double-clic sur `LANCER.bat`. Prérequis : Node.js et loopMIDI.

La page s'ouvre sur http://localhost:8802/ . Utiliser Chrome, Edge ou Opéra (pas Safari ni Firefox : pas de Web MIDI).

## MIDI vers Ableton Live / GarageBand (même machine)
- **Mac** : le serveur crée le port virtuel « SEB-CLINDOEIL », visible tout seul dans Live et GarageBand. On peut aussi choisir un port Web MIDI (par exemple « Bus IAC 1 », après avoir activé le pilote IAC dans Configuration audio et MIDI).
- **Windows** : installer loopMIDI (https://www.tobias-erichsen.de/software/loopmidi.html), lancer le programme et créer un port. Dans l'app, sortie MIDI, accepter l'accès MIDI et choisir ce port. Dans Ableton Live : Préférences > Link, Tempo & MIDI, activer « Piste » et « Remote » sur l'entrée loopMIDI.

## OSC
Renseigner l'adresse IP, le port et l'adresse OSC (par défaut 127.0.0.1, 7400, /clindoeil). Passe par le serveur Node (Mac et Windows).

## Page en ligne (GitHub Pages)
- **Audio** : fonctionne partout.
- **MIDI** : Chrome / Edge / Opéra seulement (Web MIDI), avec IAC (Mac) ou loopMIDI (Windows).
- **OSC** et port virtuel « SEB-CLINDOEIL » : exigent le serveur local ; la page en ligne tente de s'y connecter (non garanti : certains navigateurs bloquent cette connexion). Pour un résultat sûr, utiliser la version locale.

## Limites
Sur iPhone, iPad et Android, seule la sortie Audio fonctionne : pas de Web MIDI vers un autre logiciel.

Piano : Salamander Grand Piano (A. Holm, CC BY 3.0) via Tone.js. Détection : MediaPipe (Google, Apache 2.0). Licence : CC BY-NC 4.0.
