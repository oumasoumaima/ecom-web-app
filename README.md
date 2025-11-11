# EcomWebApp

Une application e-commerce complète développée avec Angular pour la gestion de produits, clients et factures.

## 📸 Captures d'écran

### Gestion des produits
![Liste des produits](screenshots/products.png)
*Interface de gestion des produits avec fonctionnalités CRUD*

### Gestion des clients
![Liste des clients](screenshots/customer.png)
*Module de gestion des clients et leurs informations*

### Factures
![Liste des factures](screenshots/bills.png)
*Vue d'ensemble des factures générées*

### Détails de facture
![Détails facture](screenshots/bills-details.png)
*Vue détaillée d'une facture avec lignes de produits*

---

## 🚀 Démarrage rapide

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 19.2.19.

### Serveur de développement

Pour démarrer un serveur local de développement, exécutez :

```bash
ng serve
```

Une fois le serveur démarré, ouvrez votre navigateur et naviguez vers `http://localhost:4200/`. L'application se rechargera automatiquement lorsque vous modifierez les fichiers source.

## 🛠️ Génération de code

Angular CLI inclut des outils puissants de génération de code. Pour générer un nouveau composant, exécutez :

```bash
ng generate component component-name
```

Pour une liste complète des schémas disponibles (tels que `components`, `directives`, ou `pipes`), exécutez :

```bash
ng generate --help
```

## 📦 Build

Pour construire le projet, exécutez :

```bash
ng build
```

Cela compilera votre projet et stockera les artefacts de build dans le répertoire `dist/`. Par défaut, le build de production optimise votre application pour la performance et la vitesse.

## 🧪 Tests unitaires

Pour exécuter les tests unitaires avec le test runner [Karma](https://karma-runner.github.io), utilisez la commande suivante :

```bash
ng test
```

## 🔍 Tests end-to-end

Pour les tests end-to-end (e2e), exécutez :

```bash
ng e2e
```

Angular CLI n'inclut pas de framework de test end-to-end par défaut. Vous pouvez choisir celui qui correspond à vos besoins.

## 📁 Structure du projet

```
EcomWebApp/
├── screenshots/          # Captures d'écran de l'application
│   ├── products.png
│   ├── customer.png
│   ├── bills.png
│   └── bill-details.png
├── src/
│   ├── app/
│   ├── assets/
│   └── ...
└── ...
```

## 📚 Ressources additionnelles

Pour plus d'informations sur l'utilisation d'Angular CLI, y compris les références de commandes détaillées, visitez la page [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli).
