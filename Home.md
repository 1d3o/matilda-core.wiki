Welcome to the matilda-core wiki!

# Installazione

Il processo di installazione di Matilda Core rispetta l'installazione standard di un [Rails Engine](https://guides.rubyonrails.org/engines.html). Le sole variazioni riguardano la gestione dei moduli front-end al fine di permettere la personalizzazione e gestione degli assets tramite Webpack e Sass.
Per la piena compatibilità si richiede l'utilizzo di **jsbundling-rails** e **cssbundling-rails** (automaticamente configurati inizializzando un app con il comando **rails new myapp -j webpack --css sass**).

1. Aggiungere la gemma **"matilda_core"** al Gemfile

```ruby
# /Gemfile
gem 'matilda_core', git: 'https://github.com/1d3o/matilda-core'
```

2. Installare ed eseguire le migrazioni

```shell
rails matilda_core:install:migrations
rails db:migrate
```

3. Installare le dipendenze font-end nel proprio progetto attraverso l'installazione del front-end

```shell
rails matilda_core:install:front
```

4. Creare un file di configurazione in **/config/initializers/matilda_core.rb** e inserire il seguente codice

```ruby
MatildaCore.configure do |config|
  # Qui si possono sovrascrivere le configurazioni
end
```

5. Aggiungere le rotte sul file **/config/routes.rb**

```ruby
Rails.application.routes.draw do
  # ...
  mount MatildaCore::Engine => '/matilda/core'
end
```

6. Aggiungere il modulo javascript tra le dipendenze nel package.json
