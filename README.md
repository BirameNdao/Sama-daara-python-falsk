# 📖 Gestion d'une Daara

Application de bureau développée en **Java Swing** permettant de gérer une école coranique (Daara). Le projet a été réalisé dans le cadre d'un projet académique en respectant l'architecture **MVC** et l'utilisation de **Hibernate (JPA)** pour la persistance des données.

---

## ✨ Fonctionnalités

L'application permet de gérer :

- 👨‍🏫 Les maîtres
- 🕌 Les classes (Halqas)
- 👳 Les talibés
- 📚 Les progressions des talibés

Pour chaque module, il est possible de :

- ➕ Ajouter
- ✏️ Modifier
- ❌ Supprimer
- 🔍 Rechercher
- 📋 Lister
- 📄 Exporter les données au format CSV

---

## 🛠️ Technologies utilisées

- Java 21
- Java Swing
- Hibernate ORM (JPA)
- MySQL
- Maven
- Lombok
- Architecture MVC

---


## 🗄️ Base de données

Nom de la base :

```
daara
```

Les tables sont créées automatiquement grâce à Hibernate.

Tables :

- maitres
- classes
- talibes
- progressions

---

## ⚙️ Configuration

### 1. Installer

- Java JDK 21
- MySQL
- XAMPP (facultatif)

### 2. Créer la base

Créer une base nommée :

```
daara
```

### 3. Modifier le fichier

```
hibernate.cfg.xml
```

Exemple :

```xml
<property name="hibernate.connection.url">
jdbc:mysql://localhost:3306/daara
</property>

<property name="hibernate.connection.username">root</property>

<property name="hibernate.connection.password"></property>
```

---

## ▶️ Lancer le projet

Exécuter :

```
AppDaara.java
```

L'application ouvre une interface graphique permettant d'accéder aux différents modules.

---

## 📸 Modules disponibles

- Gestion des maîtres
- Gestion des classes
- Gestion des talibés
- Gestion des progressions

---

## 📄 Export CSV

Chaque module permet d'exporter la liste affichée dans un fichier CSV.

---

## 🎯 Objectifs pédagogiques

Ce projet met en pratique :

- Architecture MVC
- Hibernate ORM
- MySQL
- Java Swing
- DAO Pattern
- Gestion des exceptions personnalisées
- Relations JPA (OneToMany, ManyToOne)
- Export de données CSV

---

## 🚀 Auteur

BIRAME NDAO

Étudiant en Licence 2 Génie Logiciel.

---

## 📜 Licence

Projet réalisé à des fins pédagogiques.
