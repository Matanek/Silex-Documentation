# Définir un contrat avec un protocole

Un protocole déclare les méthodes qu'un type conforme expose. Une méthode sans
corps doit être fournie par le type ; une méthode avec corps offre un
comportement par défaut.

```sx
protocol Drawable {
    func draw()
}

struct Sprite:Drawable {
    func draw() {
        print("sprite")
    }
}

func main() {
    var drawable:Drawable = Sprite()
    drawable.draw()
}
```

La conformance est nominale : le type doit citer le protocole. Une méthode de
la bonne forme ne suffit pas à elle seule.

## Exiger une propriété

Un protocole peut demander une lecture, ou une lecture et une écriture, sans
imposer de stockage :

```sx
protocol Named {
    name:str { get }
}

protocol Renamable {
    name:str { get set }
}
```

Un champ `let` ou `var` compatible satisfait `{ get }`. Un champ `var` ou une
propriété `var` satisfait `{ get set }` ; son setter peut être implicite ou
explicite. `let` et `var` ne sont pas admis dans le protocole lui-même.
Consultez le [contrat complet des propriétés](Properties.md).

## Conserver une valeur conforme

```sx
var drawable:Drawable = Sprite()
drawable.draw()
```

Une valeur de protocole expose seulement les exigences du protocole. Une
structure est copiée dans cette valeur dynamique ; une classe conserve son
identité partagée. Les appels à travers une valeur de protocole sont traités
comme modifiables, donc un récepteur direct se déclare avec `var`.

Un module peut déclarer un helper recevant un protocole sans définir lui-même de
conformance concrète. Son corps reste vérifié même si le programme ne l’appelle
pas. Un appel effectif exige toujours une valeur nominalement conforme ; une
déclaration abstraite ne crée aucune implémentation par défaut.

Les arguments nommés d'un appel à travers le protocole utilisent les labels du
protocole, même si l'implémentation concrète nomme ses paramètres autrement.

## Fournir un comportement par défaut

Ajoutez un corps à une méthode pour permettre aux conformants de la réutiliser :

```sx
protocol Session {
    func title() str { return "Session" }
}

struct Legacy:Session {}

struct Editor:Session {
    func title() str { return "Editor" }
}

func main() {
    var legacy = Legacy()
    var editor:Session = Editor()
    print(legacy.title())
    print(editor.title())
}
```

Le programme affiche `Session`, puis `Editor`. Une implémentation explicite
remplace le défaut. Le choix reste identique sur une valeur concrète, dans une
fonction générique contrainte et à travers une valeur de protocole. Une classe
dérivée peut redéfinir une méthode par défaut héritée avec `override`.
La méthode fournie par défaut conserve la visibilité de sa déclaration dans le
protocole.

Le corps appartient au protocole : `self` expose ses exigences, et les labels
d'appels sont ceux de ses déclarations. Les membres propres au type conforme
n'y deviennent pas accessibles. Le corps conserve les droits de son module
fournisseur ; les appelants n'acquièrent pas ces droits. Il est vérifié même
sans conformant ou appel.

Une méthode retournant un optionnel avec `return null` permet d'ajouter une
capacité facultative sans modifier tous les conformants existants. Un type
qui la fournit retourne une valeur présente. Les mutations de structures
restent écrites dans le récepteur ; les classes gardent leur identité partagée.

Si plusieurs protocoles apportent des corps par défaut pour la même
signature, le type doit fournir une implémentation explicite. L'ordre des
conformances ne choisit pas un défaut. Une conformance ajoutée par extension
réutilise les défauts dans les fichiers qui activent cette extension.
La conformance est résolue dans la portée où elle est déclarée ; une extension
activée seulement par un appelant ne change pas ce choix.

## Contraindre une spécialisation

```sx
func render<T:Drawable>(value:T) {
    value.draw()
}

render(Sprite())
```

Le compilateur spécialise la fonction pour le type concret. À ce site d'appel,
le protocole ne crée donc aucun conteneur effacé. Un paramètre de type accepte
au plus une contrainte de protocole.

Une classe peut citer d'abord une unique classe de base, puis des protocoles.
Une structure cite seulement des protocoles. Une classe dérivée hérite des
conformances valides de sa base.

## Limites des déclarations

Les protocoles ne sont pas génériques et n'héritent pas d'autres protocoles.
Leurs méthodes ne déclarent ni paramètres de type ni valeurs par défaut de
paramètres. Les propriétés restent des exigences d'accès, sans corps. Une
méthode avec corps par défaut retourne une valeur possédée ou `void`, pas un
emprunt `@T` ou `&T`.

[Revenir aux types de données](README.md) ·
[Ajouter une conformance avec une extension](Extensions.md)
