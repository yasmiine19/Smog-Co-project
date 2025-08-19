# Smog-Co-project
Toegankelijke gebarenapp ontwikkeld in teamverband voor Smog&amp;Co (vzw). Onderdeel van Integration Project 2, Odisee Toegepaste Informatica.


# 🤟 SMOG&CO – Gebarenapp

> **Opmerking:** Dit is een **documentatierepository**. De code zelf wordt niet publiek gedeeld wegens afspraken met de opdrachtgever (Smog&Co).  
> In deze repo vind je **uitleg, context, en screenshots** van de applicatie.

---

## 🎯 Doel

**Smog&Co** ondersteunt communicatie via gebaren voor:
- Mensen met een beperking
- Anderstaligen
- Ouderen
- Baby’s en jonge kinderen  

De app maakt **correcte gebaren** toegankelijk en voorkomt dat gebruikers foute gebaren leren via onbetrouwbare bronnen.  
Gebruikers kunnen **snel gebaren opzoeken, video’s bekijken, filteren per categorie en favorieten opslaan.**

**Opdrachtgever:** Pieter Wieers (directeur Smog&Co)  
**Academiejaar:** 2024–2025 – Integration Project 2 – Toegepaste Informatica  

---

## ✨ Functionaliteiten

### 📱 Frontend (User app)
- 🔎 **Zoeken met autosuggest**: typ een woord en vind direct het juiste gebaar.
- 🎬 **Video per gebaar**: elke term toont een demo-video en beschrijving.
- 🗂️ **Categorieën & concepten**: filteren per thema (natuur, gevoelens, eten …).
- ⭐ **Favorietenlijst**: vaak gebruikte gebaren bewaren.
- 🌙 **Light & Dark mode**: automatisch of handmatig instellen.
- 🌍 **Meertaligheid**: Nederlands, Frans en Engels.

📸 **Screenshots (Frontend):**
| Loading | Home | Zoeken |
|---------|------|--------|
| ![Loading](screenshots/loading.png) | ![Home](screenshots/home.png) | ![Zoeken](screenshots/zoeken.png) |

| Favorieten | Detailpagina | Video |
|------------|--------------|-------|
| ![Favorieten](screenshots/favorieten.png) | ![Gebaar detail](screenshots/gebarenpagina.png) | ![Video](screenshots/video-gebaar.png) |

| Categorie-filter | Instellingen |
|------------------|--------------|
| ![Categorie](screenshots/categorie.png) | ![Instellingen](screenshots/instellingen.png) |

---

### 🛠️ Backend (Beheeromgeving)
- ➕ **Toevoegen van gebaren** (naam, categorie, video-URL, concepten).
- ✏️ **Aanpassen van gebaren**.
- ❌ **Verwijderen van gebaren**.
- 📤 **Import/export via CSV** voor snelle bulkbewerking.
- 🔎 **Zoeken in bestaande gebaren**.

📸 **Screenshots (Backend):**
| Add new gesture | Gebarenlijst | Edit gesture |
|-----------------|--------------|--------------|
| ![Backend add](screenshots/backend.png) | ![Backend list](screenshots/backend1.png) | ![Backend edit](screenshots/backend2.png) |

---

## 🧑‍💻 Gebruikte technologieën
- **React Native + Expo** → mobiele frontend (Android & iOS)
- **Firebase** → opslag van video’s en data
- **Node.js + Express** → backend API
- **MongoDB** → database voor gebarenbeheer
- **GitHub** → versiebeheer & samenwerking

---

## 🚀 Resultaat
De app biedt gebruikers:
- Een **eenvoudige, toegankelijke interface** voor alle doelgroepen.
- Correcte gebaren via **video’s, pictogrammen en beschrijvingen**.
- **Persoonlijke favorietenlijst** en **categorie-filters**.
- Een schaalbare backend waarmee Smog&Co zelf gebaren kan beheren.


## 📚 Documentatie
Voor meer achtergrondinformatie en procesreflectie zie het **projectverslag (Integration Project 2)**.

---
