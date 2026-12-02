# SEB-CLINDOEIL-MIDI-MÉLO

Les yeux jouent une mélodie : l'ouverture des paupières (détectée par MediaPipe Face Landmarker) est répartie sur une gamme.

Sorties : **Audio (piano)**, **MIDI** (note ou contrôleur), **OSC** (entier 0–127).

## Utilisation en ligne (GitHub Pages)
- **Audio** : fonctionne partout.
- **MIDI** : Chrome / Edge uniquement (Web MIDI). Activer le « Pilote IAC » dans Configuration audio et MIDI > Studio MIDI, puis choisir le port « Bus IAC 1 » dans l'app et l'activer comme entrée MIDI dans Ableton Live ou GarageBand. Safari ne gère pas Web MIDI.
- **OSC** et port virtuel « SEB-CLINDOEIL » : exigent le serveur local (`lancer.command`, Node.js), la page en ligne tente de s'y connecter sur `localhost:8802` (non garanti : certains navigateurs bloquent cette connexion ou demandent l'autorisation d'accéder au réseau local). Pour un résultat sûr, utiliser la version locale ci-dessous.

## Utilisation locale (Mac)
Double-clic sur `lancer.command` : serveur Node + page sur http://localhost:8802/ . Le port MIDI virtuel « SEB-CLINDOEIL » apparaît tout seul dans Live et GarageBand.

Piano : Salamander Grand Piano (A. Holm, CC BY 3.0) via Tone.js. Détection : MediaPipe (Google, Apache 2.0). Licence : CC BY-NC 4.0.
