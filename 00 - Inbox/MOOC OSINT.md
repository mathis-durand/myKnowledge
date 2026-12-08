---
tags:
cssclasses:
  - literature-note
full-title:
abstract:
processed: false
---
- **Identifier des vulnérabilités exposées publiquement** (exemple : interfaces d’administration mal configurées).
- Suivre la **cybercriminalité émergente** sur les forums underground et les places de marché du darkweb.
- **Cartographier la surface d’attaque numérique** d’une organisation.
- Détecter des **fuites de données** en circulation (credentials dumpés, informations confidentielles…).
- Surveiller l’évolution de **groupes d’intérêt** ou de menaces.
- Comprendre les **dynamiques de conflit** à travers les traces numériques.
- **Cartographier les écosystèmes d’influence** (réseaux, affiliations).
- Produire de la **conscience situationnelle (ou SA en anglais pour situation awareness)**; c'est la compréhension en temps réel d’une situation géopolitique.

# Méthodologie de l'OSINT

- **Définir la question de renseignement** : Que cherche-t-on ? Pourquoi ? Quel est l'objectif ?
- **Identifier les sources potentielles** : Où cette information est-elle susceptible d'exister ?
- **Rechercher** : utiliser des techniques avancées de recherche, des outils spécialisés, du web scraping contrôlé.
- **Vérifier** : croiser les sources, évaluer la fiabilité.
- **Analyser** : donner du sens aux données brutes.
- **Présenter** : rédiger un rapport clair et sourcé.

# Ce qui est interdit

L’absence d’un "code de l’OSINT" ne signifie pas que tout est permis. Voici quelques **zones interdites** à bien intégrer :
- Collecter des informations par des moyens frauduleux (ex : usurpation d’identité, prétexting).
- Exploiter des bases de données piratées ou publiées illégalement (même si accessibles en ligne).
- Accéder à des ressources protégées par mot de passe sans autorisation.
- Violer sciemment les CGU de plateformes (ex : scraper massivement un réseau social sans autorisation explicite).

### La posture éthique du praticien OSINT

Au-delà du respect formel du droit, le praticien OSINT doit cultiver une **éthique professionnelle forte**.
Règles essentielles :
- Ne jamais chercher à "piéger" une cible.
- Ne pas exposer publiquement des informations sensibles sans motif légitime.
- Respecter la vie privée même lorsque la loi autorise l’accès à certaines données.
- Toujours évaluer les conséquences potentielles de la diffusion des informations collectées.
**Le respect de la vie privée ne se mesure pas uniquement en termes juridiques : il engage aussi la responsabilité morale de l’enquêteur.**

# Cycle du renseignement

➡️ **Planification**  
➡️ **Collecte**  
➡️ **Traitement**  
➡️ **Analyse**  
➡️ **Diffusion**

![Cycle du renseignement](https://mooc.osintfr.com/pluginfile.php/37/mod_book/chapter/16/Cycle-rens%20%281%29.png)

---

### 1️⃣ **Planification et définition des besoins**

🎯 Cette première étape consiste à **définir clairement l’objectif** de la recherche.  
Que cherche-t-on ? Pourquoi ? Pour qui ?

👉 Bien formuler les besoins permet de **cibler efficacement la collecte** et d’éviter de se perdre dans l’abondance des données disponibles.

---

### 2️⃣ **Collecte des données**

🕵️‍♂️ La collecte consiste à **rassembler les informations pertinentes** à partir de sources ouvertes, notamment :
- Réseaux sociaux
- Sites web
- Forums
- Articles de presse
- Bases de données publiques
👉 Il ne s’agit pas encore d’interpréter, mais de **réunir**.

---

### 3️⃣ **Traitement des données**

🧹 Les données collectées sont souvent **brutes**, **désorganisées**, **parfois en doublon**, et pas toujours fiables.
Cette étape permet de :
- Trier les données
- Supprimer les redondances
- Valider leur fiabilité
- Structurer l’information pour la rendre **exploitable**

👉 C’est le passage obligé entre “bruit” et “signal”.

---

### 4️⃣ **Analyse et interprétation**

🧠 L’analyse donne du sens à la collecte.  
Il s’agit ici de :
- Interpréter les informations
- Croiser les sources
- Identifier des signaux faibles
- Émettre des hypothèses
- Dégager des **tendances ou conclusions** pertinentes en lien avec l’objectif initial

👉 Cette phase transforme **les données en renseignement**.

---

### 5️⃣ **Diffusion du renseignement**

📤 Dernière étape : **présenter le résultat** de manière claire et adaptée.
Cela peut prendre la forme d’un :
- Rapport écrit
- Brief oral
- Présentation visuelle
- Fiche synthétique

👉 Le but est de **communiquer efficacement** le résultat aux décideurs ou aux parties prenantes.

# Biais
- **Biais de confirmation** : On préfère les informations qui vont dans le sens de ce qu’on croit.  
    Par exemple, si on pense qu’un événement est vrai, on va chercher des preuves qui le confirment et ignorer celles qui disent le contraire.
    
- **Biais de disponibilité** : On donne plus d’importance aux informations qu’on a vues récemment ou qui nous ont marquées.  
    Par exemple, si on voit une vidéo choc, on peut penser que c’est plus important qu’une information plus neutre.
    
- **Biais de ressemblance** : On croit qu’une information est vraie parce qu’elle ressemble à ce qu’on attend ou à ce qu’on a déjà vu, même si ce n’est pas exact.
    
- **Biais de présentation** : La façon dont une information est écrite ou montrée (par exemple, avec des images émouvantes ou des titres accrocheurs) peut nous faire croire qu’elle est plus crédible qu’elle ne l’est.

- **Posez-vous des questions** :  
    Demandez-vous toujours : _« Est-ce que je crois ça parce que c’est vrai ou parce que ça me plaît ? »_  
    Essayez de trouver des informations qui contredisent votre idée.
    
- **Cherchez plusieurs sources** :  
    Ne regardez pas qu’un seul site ou réseau social.  
    Comparez différentes informations pour avoir une vue plus complète.
    
- **Prenez votre temps** :  
    Suivez une méthode claire pour analyser, par exemple, vérifier _qui_ a écrit l’information et _pourquoi_.
    
- **Parlez avec d’autres personnes** :  
    Discutez de ce que vous avez trouvé avec quelqu’un d’autre pour avoir un autre point de vue.
    
- **Faites attention au style** :  
    Si une information est présentée avec des mots forts ou des images émouvantes, demandez-vous si ça ne cherche pas à vous influencer.


# Sécurité de l'enquêteur

- 1️⃣ **Prévenir les représailles**
- 2️⃣ **Préserver la neutralité de l’enquête**
- 3️⃣ **Protéger la confidentialité du travail**

🛡️ 1. **Protection de l’identité**

- Utiliser des **identités de travail compartimentées**.
- Ne jamais enquêter en utilisant son compte personnel ou son IP domestique.
- Cloisonner strictement les contextes : ce que je fais pour l’OSINT ne doit pas se mêler à ma vie privée.

🔒 2. **Protection des appareils**

- Systèmes d’exploitation sécurisés (ex : Linux configuré, Whonix, Qubes OS, Exegol pour les cas les plus sensibles).
- Utilisation d’environnements virtualisés ou en sandbox.
- Antivirus et outils d’analyse en temps réel pour les documents suspects.
-Tails OS, Exegoll, Quebes OS

🌍 3. **Protection de la navigation**

- Utilisation de **réseaux privés virtuels (VPN)** fiables. **Exemples recommandés :** ProtonVPN, Mullvad, IVPN.
- Usage raisonné de navigateurs "**configurés**" et en mode "**compartimenté**" (ex : navigateur dédié à chaque mission, isolé du navigateur personnel, création de profils, ...).
- Si besoin : recours à Tor ou à des proxies avancés, en conscience des limites de ces outils.

🗄️ 4. **Gestion des traces numériques**

- Nettoyage régulier des cookies et caches (utilisation d'extensions comme Cookie Autodelete).
- Surveillance de ses propres métadonnées laissées sur les fichiers.
- Utilisation d’outils de chiffrement pour les échanges sensibles.
TOR, uBlock Origin, Privacy Badger, NoScript, CanvasBlocker, Cookie AutoDelete

**"Il n’y a pas d’OSINT efficace sans OpSec."**


# Les principaux opérateurs à maîtriser

🎯 `site:` — cibler un domaine

**Exemple :**  
`site:osintfr.com`  
→ Recherche uniquement sur le site spécifié.

Cas d’usage :

- Explorer la totalité d’un site même si celui-ci a une navigation complexe ou ne possède pas de moteur de recherche interne.

📄 `filetype:` — cibler un type de fichier

**Exemple :**  
`filetype:pdf`  
→ Recherche uniquement les fichiers PDF.

Autres formats utiles :
- `filetype:xlsx` → fichiers Excel (souvent des bases de données en clair !)
- `filetype:docx` → documents Word
- `filetype:pptx` → présentations

🗣️ `"expression exacte"` — recherche d’une phrase précise

**Exemple :**  
`"plan de continuité des activités 2024"`

Utilisé pour :
- retrouver des citations,
- traquer des mentions précises d’une entité,
- détecter des documents.

📝 `intitle:` — cibler le titre des pages

**Exemple :**  
`intitle:rapport`

Utilisé pour :
- explorer les pages internes peu référencées,
- repérer des rapports, des documents non liés en navigation.

# Moteurs de recherche

#### **🔍 Bing (Microsoft)**

- Excellent complément à Google.
- Particulièrement reconnu pour l'indexation de certains réseaux sociaux comme Instagram
- Index légèrement différent → certains fichiers ou pages sont visibles sur Bing et pas sur Google.
- Prise en charge d’une partie des opérateurs avancés de Google.
- Moins de personnalisation géographique → bon pour certaines recherches internationales.

#### **🔍 DuckDuckGo**

- Moteur axé sur le respect de la vie privée.
- Ne trace pas l’utilisateur → pas de personnalisation des résultats.
- Agrège les résultats de plusieurs sources, dont Bing.
- Moins riche en opérateurs avancés, mais certains basiques sont pris en charge (site:, filetype:, ...).
- Idéal pour éviter les bulles de filtres.

#### 🔍 **Yandex** (Russie)

- Très utile pour les recherches orientées vers le web russophone ou les pays de la CEI.
- Index très différent de celui de Google.
- Très performant en **recherche d’images inversée** (meilleur que Google sur certains cas).
- Bon support des opérateurs avancés mais avec quelques spécificités syntaxiques (exemple: `mime` qui remplace `filetype`).

#### 🔍 **Baidu** (Chine)

- Principal moteur de recherche en Chine.
- Couvre le web chinois bien au-delà de ce que Google ou Bing permettent de voir.
- Indispensable pour les recherches orientées vers la sphère sinophone (sites chinois, réseaux d’entreprises, bases de données locales).
- Interface et documentation majoritairement en chinois → nécessite l’utilisation d’outils de traduction pour les non sinophones.
- Support partiel des opérateurs avancés classiques (`site:`, `filetype:`), mais leur comportement peut différer significativement.
- Fortement censuré → certains contenus sensibles peuvent être absents de l’index.

#### 🔍 **Mojeek**

- Moteur totalement indépendant, sans influence des géants du numérique.
- Index propre → utile pour diversifier vos sources.
- Moins riche en opérateurs mais complément intéressant.

#### 🔍 **Startpage**

- Proxy privé pour Google.
- Permet d’obtenir les résultats Google **sans être tracé** ni personnalisé.
- Idéal pour voir les résultats Google "propres", par exemple après avoir mené une enquête avec une autre identité.

# Réseaux sociaux

#### 🕵️‍♂️ **Sherlock**

- Outil en ligne de commande.
- Permet de vérifier rapidement si un **pseudonyme / username** est enregistré sur plusieurs centaines de plateformes (Twitter, Instagram, Reddit, GitHub, etc.).
- Très utile pour traquer une **identité numérique récurrente**.
- N’analyse pas les contenus mais localise les comptes.

**Exemple de cas d’usage** :
- Recouper un alias utilisé sur Telegram avec ses traces sur GitHub et Twitter.    

---

#### 🔎 **WhoPostedWhat**

- Outil spécialisé dans l’exploration avancée de **Facebook**.
- Permet de rechercher des **publications publiques** par date et mot-clé.
- Très utile car l’interface classique de recherche Facebook est notoirement inefficace pour ce type de recherches.

**Limites** :
- Ne permet pas d’accéder à des publications non publiques.
- Peut être bloqué par Facebook pour usage abusif → prudence.

**Cas d’usage** :
- Reconstituer la chronologie d’un événement public à travers les posts.
- Identifier les sources d’une rumeur virale.


# Scraping

Extension

- **Web Scraper.io** est une **extension Chrome**

???
- **Maltego Community Edition (CE)**
- **SpiderFoot OSS**

Python

```python
from bs4 import BeautifulSoup  
import requests

url = "[https://example.com](https://example.com)"
page = requests.get(url)
soup = BeautifulSoup(page.content, "html.parser")

for link in soup.find_all("a"): 
    print(link.get("href"))
```


# Analyse

1️⃣ Identifier les informations clés

Il faut d’abord filtrer l’information collectée pour extraire ce qui est :
- **significatif** par rapport à votre objectif,
- **vérifié** ou **recoupé**,
- **neutre** (données factuelles, sans biais interprétatif).

**Conseil :** ne pas confondre "volume" et "valeur" → une seule donnée pertinente vaut parfois plus que 1.000 lignes inutiles.

2️⃣ Détecter les relations et les patterns

L’enquêteur OSINT ne lit pas des données comme un tableau Excel — il les **relie**.
Exemples :
- Une adresse email qui réapparaît sur plusieurs forums.
- Un pseudo utilisé à la fois sur un réseau social et sur GitHub.
- Un nom de domaine lié à plusieurs sites au contenu similaire.

👉 C’est cette capacité à **établir les connexions** qui fait la force de l’analyse OSINT.

#### 3️⃣ Hiérarchiser les informations

L’analyse passe aussi par un **classement** des données selon :
- leur **fiabilité** (source, date, contexte),
- leur **pertinence** (par rapport à la cible ou la question initiale),
- leur **niveau de sensibilité** (ce qui peut être publié vs ce qui doit rester confidentiel).

**Grille d’évaluation possible :**

- 🔵 Niveau 1 : info vérifiée, source officielle.
- 🟡 Niveau 2 : info plausible, source partiellement fiable.
- 🔴 Niveau 3 : info douteuse ou invérifiable.


4️⃣ Identifier les incohérences

Une bonne analyse doit aussi mettre en lumière les **zones d’ombre ou les contradictions**.

Exemples :

- Deux dates incohérentes sur un même profil.
- Une société prétendument fermée, mais toujours active sur les réseaux sociaux.
- Un alias qui change de style ou de fuseau horaire en fonction du site.

👉 Ces dissonances sont souvent **des signaux faibles très intéressants**.

### Outils recommandés pour l’analyse manuelle

#### 🧠 Mind mapping (ex : **Miro**, **XMind**, **MindMeister**)

Idéal pour structurer des hypothèses, cartographier les relations, segmenter les flux d’informations.

Exemples :
- Arborescence autour d’un nom de domaine.
- Cartographie d’un réseau de profils sociaux.

#### 📊 Tableaux de synthèse

Utile pour **croiser et comparer** les données extraites :

- par cible,
- par type de donnée (email, pseudo, domaine…),
- par source.

Recommandé : Google Sheets ou LibreOffice Calc → permet de partager le travail avec une équipe et garder une traçabilité claire.

#### 🕸️ Visualisation de graphes (ex. : **Osintracker V2**)

**Osintracker V2** est une plateforme OSINT qui permet de :

- **organiser visuellement** les entités collectées,
- **créer des liens manuellement ou automatiquement** entre ces entités,
- générer des **graphes relationnels légers** mais lisibles,
- **annoter les nœuds** pour garder une trace du raisonnement.

C’est un **excellent compromis** entre simplicité et puissance :  
→ accessible sans formation technique, mais suffisamment flexible pour des enquêtes approfondies.

**Conseil geek :** commencez petit (5-6 entités), puis enrichissez progressivement pour garder le graphe lisible.

### Méthode combinée : analyser en trois couches

1️⃣ **Données brutes** (fichiers CSV, notes terrain, captures d’écran)  
2️⃣ **Synthèse** (tableaux, mind maps, fiches identités)  
3️⃣ **Structuration graphique** (graphes, timelines, frises relationnelles)

Cette approche en couches permet de passer du **désordre initial à une narration OSINT claire et fiable**.

---
https://mooc.osintfr.com/mod/book/view.php?id=11