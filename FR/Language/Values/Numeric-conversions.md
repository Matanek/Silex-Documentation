# Convertir un nombre

L'opérateur `as` convertit une valeur numérique vers le type demandé. La
conversion est contrôlée : Silex l'interrompt si le type cible ne peut pas
représenter la valeur sans perte.

## Demander une conversion explicite

Ce programme convertit le même entier en `uint8` et en `float64` :

```sx
func main() {
    let count = 42
    let byte = count as uint8
    let precise = count as float64

    print(byte)
    print(precise)
}
```

Il affiche :

```text
42
42.0
```

Le type cible vient après `as`. Le compilateur déduit donc `uint8` pour
`byte` et `float64` pour `precise`.

## Comprendre le contrôle effectué

Une conversion explicite doit conserver la valeur exacte. Par exemple,
`255 as uint8` réussit, tandis que `256 as uint8` échoue parce qu'un `uint8`
ne peut pas contenir `256`. De même, un nombre à virgule ne peut devenir un
entier que s'il se trouve dans sa plage et ne possède aucune partie
fractionnaire.

Certaines conversions qui élargissent le type sont implicites, notamment
`int8` vers `int64`, `uint8` vers `uint64` et `float32` vers `float64`. Les
autres changements de famille ou de largeur peuvent exiger `as`. Vous pouvez
aussi l'écrire lorsqu'une conversion implicite gagnerait à rester visible.

`as` ne convertit que des valeurs numériques. Il ne sert pas à transformer un
nombre en texte ni à changer le type d'une autre valeur.

## Arrondir volontairement une précision flottante

`round_float<T>(value)` convertit un nombre vers `float32` ou `float64` en
acceptant explicitement l’arrondi. Le type cible est obligatoire ; `float`
désigne `float32`. Fragment :

```sx
let precise:float64 = 0.1
let rounded = round_float<float32>(precise)

assert(rounded == 0.1)
assert((rounded as float64) != precise)
```

Le résultat est le nombre représentable le plus proche dans le format cible.
Une égalité entre deux valeurs représentables choisit celle dont le dernier
bit est pair.
La conversion conserve les zéros signés, produit les sous-normaux ou zéro en
cas de sous-dépassement et produit un infini lorsque le résultat arrondi dépasse
la plage finie du format. Les infinis et NaN sont propagés ; aucun contenu précis
de NaN n’est garanti. Entre formats flottants, une conversion de même largeur
ou un élargissement ne perd pas de précision.

L’argument peut aussi s’écrire `value:precise`. L’entrée peut être entière ou
flottante ; la cible doit être flottante. Cette opération ne sert pas à
arrondir un nombre à l’entier. `as` conserve son contrôle sans perte ; employer
`round_float` rend l’acceptation de l’arrondi explicite. Cette fonction
intrinsèque s’emploie directement, pas comme une valeur fonction.

[Revenir aux valeurs](README.md) ·
[Choisir un type intégré](Built-in-types.md)
