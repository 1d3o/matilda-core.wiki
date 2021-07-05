# Personalizzazione

Tutto l'aspetto estetico dell'applicativo può essere personalizzato sovrascrivendo o personalizzando il CSS.
In fase di installazione il comando **rails matilda_core:install:front** viene utilizzato per copiare tutti i sorgenti in **/vendor/matilda_core**. I sorgenti NON DEVONO MAI ESSERE MODIFICATI perchè nel caso di aggiornamenti del modulo rieseguendo lo stesso comando i vecchi sorgenti vengono sovrascritti da quelli nuovi.

Durante l'esecuzione vengono automaticamente aggiunti due packs all'applicativo: **matilda_theme.js** e **matilda_core.js**. Il file **matilda_theme.js** può essere modificato per importare la propria personalizzazione delle variabili di Ant-design invece di quella ufficiale di Matilda Core.
