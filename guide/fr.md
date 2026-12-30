# Pung

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · [English](../guide/en.md) · **Français** · [Español](../guide/es.md) · [Tiếng Việt](../guide/vi.md) · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)

<p align="center"><img width="760" src="../docs/assets/voice-to-page.jpg" alt="Dictez là où se trouve le curseur"></p>

## Dictez là où se trouve le curseur

Pung transforme vos paroles en texte modifiable. Vous choisissez les services de transcription et de révision.

**[Guide de configuration ↗](https://iameteor.github.io/Pung/fr.html#setup)** · [Aperçu de l’interface](https://iameteor.github.io/Pung/fr.html#features) · [MIT](../LICENSE)

> Les fonctions varient selon la plateforme. Les captures montrent l’interface en chinois simplifié de l’édition macOS distribuée directement par l’équipe de Pung. Les captures d’écran utilisent des données de démonstration.

### Exemple

| À l’oral | Après révision |
| --- | --- |
| Euh, on se réunit mercredi, ah non, jeudi à trois heures de l’après-midi. Pensez à apporter la doc de l’API. | On se réunit jeudi à 15 h. Pensez à apporter la documentation de l’API. |

## Premiers pas sur Mac

### 1. Première ouverture

Si Pung est déjà installé sur votre Mac, ouvrez l’application et autorisez l’accès au micro. Accordez aussi l’autorisation d’accessibilité pour utiliser le raccourci à une touche et le collage automatique dans les autres apps.

### 2. Choisir un service de reconnaissance vocale

Dans les réglages, ouvrez « 识别与模型 ». La reconnaissance de macOS fonctionne sans clé. Pour la transcription en temps réel d’Alibaba Cloud Model Studio, saisissez votre clé API DashScope, autorisez l’envoi de l’audio et testez la connexion.

**ASR personnalisé** — Pour un service ASR personnalisé, utilisez une API de transcription compatible avec OpenAI et sans authentification. Indiquez l’URL et le nom du modèle, puis lancez le test audio. Utilisez HTTPS sur Internet.

### 3. Connecter un modèle de langage

Activez « 整理与翻译 ». Choisissez un fournisseur et ouvrez « 连接设置 ». Indiquez le modèle et votre clé API. Vérifiez le destinataire, autorisez l’envoi du texte et du lexique, puis enregistrez et testez la connexion. Pour une simple transcription, ignorez cette étape.

<p align="center"><img width="680" src="../docs/assets/connect.png" alt="Que faut-il renseigner pour chaque service ?"></p>

### 4. Dicter une phrase

<kbd>Ctrl</kbd> → <img src="../docs/assets/listening.png" height="24" alt="Dictée"> → <kbd>Ctrl</kbd>

Placez le curseur dans un champ vide. Appuyez sur Ctrl à gauche, dites une phrase, puis appuyez de nouveau et vérifiez le résultat. Fermez les autres apps de dictée qui utilisent la même touche.

<p align="center"><img width="680" src="../docs/assets/shortcuts.png" alt="Raccourcis clavier"></p>

## Fonctionnalités

### Dictée

Sur Mac, appuyez sur la touche Ctrl de gauche pour commencer, puis à nouveau pour terminer. Pung colle le texte révisé dans le champ actif. Si le collage échoue, vous pouvez copier le texte.

<p align="center"><img width="700" src="../docs/assets/result.png" alt="Après révision"></p>

### Traduction

Sur Mac, cliquez sur le bouton de traduction pour choisir parmi 16 langues cibles. Pour traduire une seule dictée, le raccourci par défaut est Option + Maj + E.

<p align="center"><img width="680" src="../docs/assets/translate.png" alt="Traduction"></p>

<details><summary>Langues de sortie</summary>

<p align="center"><img width="680" src="../docs/assets/preferences.png" alt="Langues de sortie"></p>

</details>

### Questions à voix haute

Cliquez sur « 百科问答 » pour lire la réponse dans la fenêtre principale. Avec le raccourci dédié, elle apparaît dans une fenêtre flottante. Vous pouvez la copier. Pung ne la colle pas automatiquement et ne consulte pas le Web.

<p align="center"><img width="420" src="../docs/assets/ask.png" alt="Questions à voix haute"></p>

## Confidentialité et données

Vous seul lancez l’enregistrement. Selon vos réglages, Pung envoie l’audio ou le texte aux services choisis, qui peuvent facturer le traitement ou conserver les données. Ne publiez jamais vos clés API. Une fois le traitement terminé, la version de production ne garde que le texte. En cas d’échec, l’audio reste sur votre appareil pour un nouvel essai.

## En cas de problème

Si le texte ne s’insère pas automatiquement, vérifiez l’autorisation d’accessibilité et gardez la fenêtre d’origine au premier plan. Au besoin, copiez le texte depuis l’historique après avoir vérifié qu’il n’est pas déjà dans le champ.

Indiquez votre système d’exploitation, la version de Pung et les étapes pour reproduire le problème. Ne joignez jamais de clés API, d’enregistrements privés, d’adresses complètes de service ou de captures contenant des données personnelles.

---

Ce dépôt contient uniquement une présentation et un guide d’utilisation. Il ne contient ni l’application Pung ni son code source. La licence MIT s’applique uniquement à la documentation publique et ne couvre pas l’application.

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · [English](../guide/en.md) · **Français** · [Español](../guide/es.md) · [Tiếng Việt](../guide/vi.md) · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)
