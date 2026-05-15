# MockInterview — Simulateur d'entretien IA

Prépare tes entretiens professionnels avec un recruteur IA réaliste. Mode vocal complet (micro + voix) ou mode texte. Feedback détaillé à la fin.

## Demo

> Déploie sur GitHub Pages ou Netlify pour avoir ton lien public.

## Features

- Entretien vocal complet — parle au micro, l'IA te répond à voix haute
- Transcription via Groq Whisper (whisper-large-v3)
- Synthèse vocale via Groq TTS (voix Celeste)
- 10 postes disponibles : Frontend, Backend, Data Science, PM, UX, DevOps...
- 3 niveaux : Junior, Intermédiaire, Senior
- 3 langues : Français, Anglais, Arabe
- Rapport final automatique : score global, communication, points forts, axes d'amélioration, verdict
- 100% gratuit — zéro serveur, zéro base de données

## Stack

- HTML / CSS / JS vanilla — aucune dépendance
- [Groq API](https://console.groq.com) — LLM + Whisper STT + TTS
- Modèle : `llama-3.3-70b-versatile`

## Setup

### 1. Clé API Groq (gratuite)

1. Va sur [console.groq.com](https://console.groq.com)
2. Crée un compte gratuit
3. Clique **API Keys** → **Create API Key**
4. Copie la clé `gsk_...`

### 2. Lancer l'app

**Option A — En local**

Ouvre simplement `index.html` dans Chrome ou Edge. C'est tout.

> ⚠️ Firefox bloque parfois le micro en local — utilise Chrome.

**Option B — GitHub Pages (gratuit)**

1. Fork ce repo ou upload les fichiers dans un nouveau repo GitHub
2. Va dans **Settings** → **Pages**
3. Source → `main` → `/ (root)` → Save
4. Ton site est live sur `https://USERNAME.github.io/mock-interview`

**Option C — Netlify (gratuit, le plus simple)**

1. Va sur [app.netlify.com/drop](https://app.netlify.com/drop)
2. Glisse le fichier `index.html` sur la page
3. Done — URL publique instantanée

## Utilisation

1. Choisis le poste, le niveau et la langue
2. Sélectionne le mode **Vocal** ou **Texte**
3. Entre ta clé Groq
4. Clique **Commencer l'entretien**
5. En mode vocal : clique sur le micro, parle, clique **Envoyer**
6. Après 7 questions → rapport automatique

## Limites Groq (tier gratuit)

| Modèle | Limite |
|--------|--------|
| llama-3.3-70b | 14 400 req/jour |
| whisper-large-v3 | 7 200 req/jour |
| playai-tts | 100 req/jour |

Largement suffisant pour un usage normal. Pour scaler, chaque utilisateur entre sa propre clé.

## Personnalisation

Tu peux facilement modifier dans `index.html` :
- Les postes disponibles → cherche `<select id="poste">`
- Le nombre de questions → cherche `const MAX_Q`
- La voix TTS → cherche `Celeste-PlayAI` (autres voix : Fritz-PlayAI, Aaliyah-PlayAI)
- Le prompt du recruteur → cherche `const sys =`

## License

MIT — fais-en ce que tu veux.
