# TP7 - Commande de Pizza

## 📋 Objectif Global
Créer un formulaire de commande de pizza progressif avec validation, styling et interactivité jQuery.

---

## ✅ **Question 1 - Structure HTML de base**

**Objectif :** Créer la structure HTML du formulaire avec tous les champs.

**Fichier :** [Q1.html](Q1.html)

**Contenu :**
- Header avec logo et titre "SEN PIZZERIA"
- Section Pizza (sélection type + quantité + supplément huile)
- Section Boisson (sélection type + quantité)
- Section Coordonnées (nom, téléphone, adresse, email, commentaires)
- Bouton "Envoyer"

---

## 🎨 **Question 2 - Styling CSS**

**Objectif :** Ajouter du CSS pour styliser le formulaire.

**Fichier :** [Q3.html](Q3.html) (contient le CSS intégré)

**Style appliqué :**
- **Header :** Fond rouge (#ff6347), texte blanc, centré
- **Main :** Largeur max 800px, fond blanc, ombre légère
- **Sections :** Titres avec fond beige (#ffe4d8), bordure gauche rouge
- **Inputs :** Largeur 100%, padding, bordure arrondie
- **Bouton :** Fond rouge, texte blanc, hover assombri
- **Images :** Border-radius 5px, alignement inline-block

---

## ✔️ **Question 3 - Validation des champs**

**Objectif :** Ajouter des contrôles de validation HTML5 et du feedback visuel.

**Fichier :** [Q3.html](Q3.html)

**Validations :**

| Champ | Contrôle | Implémentation |
|-------|----------|---|
| **Nom** | Obligatoire | `required` |
| **Téléphone** | 10 chiffres | `required`, `pattern="[0-9]{10}"` |
| **Adresse** | Obligatoire | `required` |
| **Email** | Format email | `type="email"` (optionnel) |
| **Quantités** | Minimum 0 | `type="number"`, `min="0"` |

*Réponse Question 3 (résumé simple)

Champs numériques :
Sans contrôle, on peut entrer des valeurs invalides.
On corrige cela en fixant des limites (par exemple : quantité ≥ 0).

Champs textes :
Pour éviter des saisies incorrectes, on utilise des champs obligatoires et des indications (placeholders).

Numéro de téléphone :
On impose un format de saisie (ex : 10 chiffres) pour éviter les valeurs non valides.

Champs obligatoires :
Les champs nom, téléphone et adresse sont rendus obligatoires.
Grâce au CSS, leur apparence change selon qu'ils sont valides ou non (bordure rouge/verte*).

**Feedback visuel CSS :**
```css
input[required]:invalid {
    border: 2px solid red;
}

input[required]:valid {
    border: 2px solid green;
}
```

---

## 💬 **Question 4 - Fenêtre popup jQuery**

**Objectif :** Afficher une fenêtre popup avec les informations du formulaire au clic sur "Envoyer".

**Fichier :** [Q4.html](Q4.html)

**Fonctionnalité :**
- Récupération de toutes les valeurs du formulaire avec jQuery
- Affichage dans une `alert()` avec formatage texte
- Affiche :
  - Nom, téléphone, adresse, email
  - Type et quantité de pizza
  - Supplément d'huile (Oui/Non)
  - Type et quantité de boisson
  - Commentaires

**Code jQuery :**
```javascript
$("#envoyer").click(function () {
    let nom = $("#nom").val();
    let telephone = $("#telephone").val();
    // ... récupération de tous les champs
    alert("Nom : " + nom + "\nTéléphone : " + telephone + ...);
});
```

---

## 🚀 **Question 5 - Version finale complète**

**Objectif :** Combiner tous les éléments précédents dans une version finale.

**Fichier :** [Q5.html](Q5.html)

**Inclut :**
- ✅ Structure HTML complète (Q1)
- ✅ Styling CSS professionnel (Q2)
- ✅ Validation HTML5 avec feedback visuel (Q3)
- ✅ Interactivité jQuery avec popup (Q4)

**Ressources utilisées :**
- jQuery 3.6.0 CDN
- Images dans le dossier `images/`

---

## 📁 Structure du projet

```
TP7/
├── Q1.html           (Structure HTML)
├── Q3.html           (HTML + CSS)
├── Q4.html           (HTML + CSS + jQuery)
├── Q5.html           (Version finale complète)
├── README.md         (Ce fichier)
└── images/
    ├── logo.jpg
    ├── margherita.jpg
    ├── pepperoni.jpg
    ├── vegetarienne.jpg
    ├── coca.jpg
    ├── eau.jpg
    ├── juspomme.jpg
    └── biere.jpg
```

---

## 🔑 Points clés

- **Validation HTML5** : Utilisation d'attributs natifs (`required`, `pattern`, `type`)
- **Feedback visuel** : Bordures rouges/vertes pour la validation
- **jQuery** : Récupération et affichage des données
- **Responsive** : Layout centré avec max-width
- **Accessibilité** : Labels associés aux inputs, alt text sur images

