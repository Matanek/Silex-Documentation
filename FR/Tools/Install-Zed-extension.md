# Installer l'extension Silex pour Zed

L'extension Silex pour Zed fournit la coloration syntaxique, les diagnostics,
la complétion et la navigation grâce au serveur lancé par `silex lsp`.

Installez la version publiée depuis le catalogue Zed. L'installation manuelle
depuis le dépôt reste disponible pour utiliser ou modifier une version de
développement.

## Préparer Silex

[Installez Silex](Installation.md), puis vérifiez que sa commande est
accessible :

```sh
silex --version
```

Le serveur de langage est fourni par Silex, séparément de l'extension. Sa
commande doit être accessible dans le `PATH` de l'utilisateur. Rust et Git ne
sont pas nécessaires pour l'installation depuis le catalogue.

Si Silex vient d'être ajouté au `PATH` pendant que Zed était ouvert, redémarrez
Zed afin que l'extension puisse trouver la commande.

## Installer depuis le catalogue Zed

Dans Zed :

1. ouvrez la vue **Extensions** avec `Cmd + Shift + X` sur macOS ou
   `Ctrl + Shift + X` sur Linux et Windows ;
2. recherchez **Silex**, puis cliquez sur **Install** ;
3. ouvrez un fichier `.sx`.

Zed sélectionne le langage Silex et démarre automatiquement `silex lsp`.

## Installer manuellement la version de développement

Installez Git et [Rust avec rustup](https://rust-lang.org/tools/install/), puis
préparez la cible utilisée par les extensions Zed :

```sh
rustup target add wasm32-wasip2
```

Clonez l'extension dans un dossier que vous conserverez :

```sh
git clone https://github.com/Matanek/Silex-Extension-Zed.git
```

Dans Zed :

1. ouvrez la palette de commandes ;
2. lancez `zed: install dev extension` ;
3. sélectionnez le dossier `Silex-Extension-Zed` qui contient
   `extension.toml`.

Ouvrez ensuite un fichier `.sx`. Zed doit sélectionner le langage Silex et
démarrer automatiquement `silex lsp`.

L'extension de développement prend le dessus sur la version du catalogue. Pour
revenir à la version publiée, désinstallez l'extension de développement depuis
la vue **Extensions**, puis installez la version du catalogue.

## Compléter les membres hérités

Dans une méthode de classe, tapez `self.` pour retrouver ses membres et les
membres accessibles de ses parents, y compris ceux d'un autre module. Les
membres protégés restent disponibles depuis une classe dérivée.

Dans le corps d'une classe dérivée, commencez à taper `over` pour compléter
`override`. Après `override ` ou `override func `, choisissez une méthode
héritée : la complétion insère sa signature et un corps à remplir. Les méthodes
privées, statiques, ajoutées par une extension ou déjà redéfinies sont exclues.

## Mettre l'extension à jour

Pour la version du catalogue, utilisez la vue **Extensions** de Zed.

Pour l'installation manuelle, récupérez la nouvelle version du dépôt :

```sh
git -C Silex-Extension-Zed pull --ff-only
```

Dans la palette de commandes de Zed, lancez ensuite
`zed: rebuild dev extension`.

Quelle que soit la méthode d'installation, si seule la commande `silex` a été
mise à jour, `editor: restart language server` suffit.

En cas d'échec du serveur ou de la compilation de l'extension, ouvrez le
journal avec `zed: open log` et vérifiez à nouveau `silex --version` dans un
terminal.

Consultez le [dépôt de l'extension](https://github.com/Matanek/Silex-Extension-Zed)
ainsi que les procédures officielles Zed pour
[installer une extension du catalogue](https://zed.dev/docs/extensions/installing-extensions)
et [installer une extension de développement](https://zed.dev/docs/extensions/developing-extensions#developing-an-extension-locally).

[Revenir aux outils](README.md) · [Installer l'extension pour VS Code](Install-VSCode-extension.md)
