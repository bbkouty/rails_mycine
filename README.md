# 🎬 MYciné – Mini Allociné en Rails
MYciné est une application d’entraînement Ruby on Rails permettant de manipuler un modèle Movie.
Elle permet de créer, modifier, afficher et supprimer des films directement depuis la console Rails, et de remplir la base avec un seed de 100 films générés avec Faker.
# 📌 Prérequis
- Avant de lancer le projet, assure-toi d’avoir installé :
- Ruby ≥ 3.0.0
- Rails ≥ 7.x
- Bundler
- Une base de données SQLite3 (par défaut avec Rails)
- Git (optionnel, pour cloner le repo)
# 🚀 Installation
1. Clone ce projet :
````
git clone <github repository>
cd rails_mycine
````
2. Installe les gems :
````
bundle install
````
3. Crée la base de données et applique les migrations :
```
rails db:create db:migrate
```
4. (Optionnel) Ajoute les seeds de test (100 films Faker) :
```
rails db:seed
```
# 🛠 Utilisation
## Lancer la console Rails
```
rails console
```
## Exemples de manipulation
- Créer un film :
```
Movie.create(name: "Beowulf", year: 2007, genre: "fantastique", synopsis: "Un héros affronte un monstre.", director: "Robert Zemeckis", mycine_rating: 2.9, my_rating: nil, already_seen: false)
```
- Modifier un film :
```
beowulf = Movie.find_by(name: "Beowulf")
beowulf.update(mycine_rating: 4.7) if beowulf
```
- Supprimer un film :
```
Movie.first.destroy
```
- Afficher tous les films avec table_print :
```
tp Movie.all, :id, :name, :year, :genre, :already_seen, :mycine_rating, :my_rating
```
# 📂 Structure du projet
```
rails_mycine/
│
├── app/
│   ├── models/
│   │   └── movie.rb
│   ├── controllers/
│   └── views/
│
├── db/
│   ├── migrate/
│   │   └── 2025xxxx_create_movies.rb
│   └── seeds.rb
│
├── Gemfile
├── Gemfile.lock
├── README.md
└── ...
```
