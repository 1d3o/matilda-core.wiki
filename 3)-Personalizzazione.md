# Personalizzazione

Tutto l'aspetto estetico dell'applicativo può essere personalizzato sovrascrivendo o personalizzando il CSS.
In fase di installazione il comando **rails matilda_core:install:front** viene utilizzato per copiare tutti i sorgenti in **/vendor/matilda_core**. I sorgenti NON DEVONO MAI ESSERE MODIFICATI perchè nel caso di aggiornamenti del modulo rieseguendo lo stesso comando i vecchi sorgenti vengono sovrascritti da quelli nuovi.

## Importare i sogenti JS e SCSS

Per importare direttamente i sorgenti Javascript e SCSS del modulo seguire i seguenti punti:

1. Modificare il file **/app/javascript/packs/matilda.js** sostituendo l'import aggiunto in fase di installazione del modulo e aggiungendo l'import di un proprio file Javascript e SCSS:

```javascript
// import 'matilda_core.js'
import 'matilda_core/loader_assets.js'

import '../style/main.scss'
import '../scripts/main.js'
```

2. Modificare il file **/app/javascript/style/main.scss** in modo da importare il main file CSS del modulo:

```scss
@import 'matilda_core/style/main';
```

3. Modificare il file **/app/javascript/scripts/main.js** in modo da importare il main file javascript del modulo:

```javascript
import 'matilda_core/scripts/main'
```

A questo punto è possibile aggiungere il proprio codice CSS o Javascript all'interno dei file **/app/javascript/style/main.scss** e **/app/javascript/scripts/main.js**.

## Sovrascrivere le variabili SCSS di ant-design

Il front-end di Matilda è sviluppato attraverso lo UI-Kit Ant design. Per sovrascrivere le variabili di stile del modulo è necessario aggiungere a webpacker il supporto a ***less*** attraverso la modifica di una serie di files.

Modificare il file **babel.config.js** con il seguente codice:

```javascript
plugins:[
  ...otherPlugins, 
  ["import", {libraryName: "antd", style: true} ] // add this
].filter(Boolean)
```

Modificare il file **config/webpacker.yml** con il seguente codice:

```yml
default: &default
  ... 
  extensions: 
    - ... 
    - .less              //add this
    - .module.less       //add this
````

Creare un nuovo file **config/webpack/matildaTheme.js** con il seguente codice:

```javascript
const getStyleRule = require('@rails/webpacker/package/utils/get_style_rule')
const { getThemeVariables } = require('antd/dist/theme')

module.exports = getStyleRule(/\.less$/i, false, [
  {
    loader: 'less-loader',
    options: {
      lessOptions: {
        modifyVars: {
          ...getThemeVariables({
            dark: true,
            compact: true,
          }),
          'primary-color': "#39c486", 
        },
        javascriptEnabled: true
      }
    },
  }
])
```

Modificare il file **config/webpack/environment.js** con il seguente codice:

```javascript
const matildaTheme = require('./matildaTheme')
environment.loaders.prepend('style', matildaTheme)
```

Source: https://medium.com/@gauravrakheja002/how-to-use-ant-design-dark-mode-in-rails-webpacker-react-8bcae73e9fe
