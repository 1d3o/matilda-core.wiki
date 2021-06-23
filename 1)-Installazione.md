Matilda Core è il modulo principale per la creazione di pannelli di amministrazione in Ruby on Rails.

# Installazione

Il processo di installazione di Matilda Core rispetta l'installazione standard di un [Rails Engine](https://guides.rubyonrails.org/engines.html). Le sole variazioni riguardano la gestione dei moduli front-end al fine di permettere la personalizzazione e gestione degli assets tramite Webpacker.

1. Installare nel progetto la gemma **"react-rails"** (non necessaria nel caso di installazione della versione legacy)

2. Aggiungere la gemma **"matilda_core"** al Gemfile

```ruby
# /Gemfile
gem 'matilda_core', git: 'https://github.com/ideonetwork/matilda-core'
```

3. Installare ed eseguire le migrazioni

```shell
rails matilda_core:install:migrations
rails db:migrate
```

3. Copiare le dipendenze font-end nel proprio progetto attraverso l'installazione del front-end

```shell
rails matilda_core:install:front
# rails matilda_core:install:front_legacy nel caso di installazione della versione legacy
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

6. Aggiungere sul file di configurazione di webpacker, nell'array **additional_paths** la path del modulo di Matilda

```yaml
default: &default
  #...
  additional_paths: ['vendor/matilda_core']
```