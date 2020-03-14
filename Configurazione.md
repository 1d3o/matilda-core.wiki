## Configurazione

Le configurazioni disponibili sono documentate nel file sorgente [**lib/matilda_core/config.rb**](https://github.com/ideonetwork/matilda-core/blob/master/lib/matilda_core/config.rb).

Per configurare il modulo creare un file **/config/initializers/matilda_core.rb**:

```ruby
MatildaCore.configure do |config|
  config.global_title = 'My App Name'
end
```
