## Configurazione

Le configurazioni disponibili sono documentate nel file sorgente [**lib/matilda_core/config.rb**](https://github.com/ideonetwork/matilda-core/blob/master/lib/matilda_core/config.rb).

Per configurare il modulo creare un file **/config/initializers/matilda_core.rb**:

```ruby
MatildaCore.configure do |config|
  config.global_title = 'My App Name'
end
```

### Modificare la configurazione di MatildaCore

A volte risulta necessario modificare la configurazione di base di MatildaCore e/o di altri engine che ne espandono le funzionalità.
MatildaCore imposta la sua configurazione sul file [**lib/matilda_core/engine.rb**](https://github.com/ideonetwork/matilda-core/blob/master/lib/matilda_core/engine.rb) attraverso l'impostazione di una serie di inizializers (uno per impostazione).

Per modificare o sovrascrivere la sua configurazione è necessario impostare un nuovo initializer (per esempio sul file di config/application.rb) da eseguire successivamente a quelli del modulo.

Esempio: rimuovere il ruolo "Administrator" di MatildaCore

```ruby
module MyRailsApp
  class Application < Rails::Application
 
    # Initialize configuration defaults for originally generated Rails version.
    config.load_defaults 6.0

    # Inizializer per sovrascrivere la configurazione di MatildaCore.
    initializer 'edit_matilda_core_permissions_roles', after: 'matilda_core.add_memberships_permissions_roles' do |app|
      MatildaCore.config.memberships_permissions_roles = MatildaCore.config.memberships_permissions_roles.reject { |p| p[:name] == 'matilda_core.admin' }
    end
  end
end

´´´