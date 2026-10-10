# Appeler une opération qui peut échouer

Déclarez une opération récupérable une seule fois avec `Result<T,E>`. Un appel
ordinaire donne la valeur `T` ; en cas d'échec, il déclenche un `panic`. Ajoutez
`try` lorsque vous voulez recevoir le `Result` et décider comment traiter l'erreur.

```sx
enum ParseError { invalid(str) }

func parse(text:str) Result<int,ParseError> {
    if text.count() == 0 {
        return Result<int,ParseError>.failure(ParseError.invalid("empty"))
    }
    return Result<int,ParseError>.success(42)
}

func main() {
    let answer = parse("42")
    print(answer)

    let result = try parse("")
    match result {
        success(value) => { print(value) }
        failure(error) => {
            match error { invalid(reason) => { print(reason) } }
        }
    }
}
```

Ce programme affiche `42`, puis `empty`. Les deux appels utilisent la même
fonction. Aucun préfixe `try_` ni deuxième implémentation n'est nécessaire.
Le type attendu autour de l'appel ne choisit pas le mode : une variable
`Result<int,ParseError>` doit recevoir `try parse(...)`, pas `parse(...)`.

## Conserver une erreur comme valeur

`try parse(text)` produit `Result<int,ParseError>` : `success(int)` ou
`failure(ParseError)`. La capture ne retourne pas automatiquement l'erreur
à la place de la fonction englobante. Elle ne capture pas les `panic` du corps
de la fonction, du receveur ou de ses arguments.

Dans ce fragment, `argument()` s'appelle normalement ; seul `parse(...)` est
capturé :

```sx
let result = try parse(argument())
```

La fonction, son receveur, ses arguments et valeurs par défaut s'évaluent
une seule fois. Les fonctions libres, méthodes et callbacks suivent la même
règle. Une référence de fonction garde sa signature déclarée `Result<T,E>`.

Une fonction qui retourne directement `T` s'appelle normalement. `try` sur
une expression qui ne fournit pas de `Result` est une erreur de compilation.
Une capture écrite seule comme instruction doit être utilisée, même avec
`Result<void,E>` ; examinez-la avec `match` ou conservez-la dans une variable.
L'appel ordinaire d'une opération `Result<void,E>` est une instruction sans
valeur : il continue sur `success()` et panique sur `failure(error)`.

## Traiter ou retourner l'erreur explicitement

`try … else` extrait la réussite et exécute une branche en cas d'échec.
Cette branche doit quitter le flux courant. Dans ce fragment, `load` retourne
explicitement la même erreur :

```sx
func load(text:str) Result<int,ParseError> {
    let value = try parse(text) else error {
        return Result<int,ParseError>.failure(error)
    }
    return Result<int,ParseError>.success(value + 1)
}
```

Liez `error` lorsque vous utilisez la valeur d'origine. Écrivez `else { ... }`
pour l'ignorer volontairement. Chaque chemin du bloc doit sortir avec
`return`, `break`, `continue` ou une autre terminaison garantie ; le bloc ne
fournit jamais de valeur de remplacement.

Pour transmettre le `Result` sans examiner son contenu, écrivez simplement
`return try parse(text)` depuis une fonction au même contrat de retour.

À la frontière d'une commande, la forme courte suivante remplace l'erreur
par un message `str` et le retourne depuis la fonction englobante :

```sx
func load_for_cli(text:str) Result<int,str> {
    let value = try parse(text) else error "cannot parse: $(text)"
    return Result<int,str>.success(value)
}
```

Le message est évalué une fois sur l'échec et jamais sur la réussite.
L'erreur d'origine n'est pas disponible dans cette forme.

## Transformer le type d'erreur

Ce fragment conserve le résultat de l'analyse, puis celui de la transformation :

```sx
enum AppError { input(ParseError) }

func convert(error:ParseError) AppError { return AppError.input(error) }

let config = try map_error(try parse(text), convert)
```

`map_error` appelle la transformation nommée exactement une fois sur l'échec
et jamais sur la réussite. Comme tout appel récupérable, son appel ordinaire
produit la réussite ou panique ; `try map_error(...)` conserve le nouveau Result.

## Garder les constructions et données Result

`Result<int,ParseError>.success(42)` et `.failure(error)` construisent des
valeurs Result. Une variable déjà de type Result reste une donnée quand on la
lit, la passe à une fonction ou la retourne.

L'extraction d'un appel ordinaire porte sur une seule couche : une opération
`Result<Result<int,E>,F>` produit un `Result<int,E>`. Un retour `Result<T?,E>`
produit `T?`. Un retour directement `Result<T,E>?` reste cet optionnel ; `try`
n'extrait pas l'optionnel pour chercher un Result à l'intérieur.

Un accès optionnel à une méthode récupérable suit le même choix : `source?.read()`
produit `T?`, et `try source?.read()` produit `Result<T,E>?`. Quand le receveur
est absent, la méthode n'est pas appelée.

Un échec fatal affiche l'erreur d'origine et le site d'appel. Il ne promet pas
le nettoyage des portées qu'une terminaison normale avec `return` effectuerait.

[Revenir aux fonctions](README.md) ·
[Choisir avec un enum et `match`](../Data-types/Enums.md)
