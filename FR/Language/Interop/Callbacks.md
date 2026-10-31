# Fournir un callback ou appeler une adresse C

Une API système peut appeler une fonction Silex ou fournir elle-même une
table de fonctions.

## Exposer une fonction sans capture

`C.function_address(callback)` renvoie une adresse d'entrée respectant l'ABI C
de la cible. La fonction doit être résolue à la compilation et sans capture ;
un alias local immuable conserve cette possibilité. Une référence de méthode
statique telle que `Handlers.on_event` peut aussi être inférée sans annotation
de type. Une méthode liée à une instance transporte son récepteur et ne convient
pas à cette entrée C sans capture. Une valeur reçue à
l'exécution ou un alias mutable ne fournit pas ce contrat. Une fonction
générique est spécialisée explicitement avec
`C.function_address<T...>(callback)`.

La signature accepte les scalaires C, les pointeurs d'interopérabilité et les
paramètres records plats décrits ci-dessous. Le résultat reste un scalaire C,
un pointeur ou `void`. Un callback anonyme sans capture est également admis
lorsque le compilateur peut en résoudre la fonction.

`C.object_address(value)` et `C.object_from_address<T>(address)` transportent
l'identité d'une classe à travers le contexte opaque d'un callback système.
L'objet doit rester vivant jusqu'à ce que le système ait fini d'utiliser ce
contexte.

Ces opérations sont réservées aux adaptateurs privés. Elles ne transforment pas
les adresses en valeurs publiques du langage.

L'adresse C désigne un adaptateur distinct de la valeur de fonction Silex
ordinaire. Il traduit les registres, les arguments sur pile et les résultats
flottants, puis préserve les registres non volatils de l'ABI native. Conserver
une valeur de fonction ordinaire et exposer son entrée C ne change donc pas
la façon de l'appeler depuis Silex.

## Appeler une entrée de table

```sx
let method = C.load<uint>(vtable, 24 as uint)
let result = C.call<func(uint, int32) int32>(method, object, value)
```

`C.call<func(...) T>` applique l'ABI C de la cible à une adresse de fonction
`uint`. La signature est vérifiée à la compilation. Les scalaires entiers ou
flottants, `C.Pointer<T>`, `C.MutablePointer<T>` et `void` en retour suivent
les mêmes règles que `C.function`.

Les paramètres de `C.call` et des callbacks peuvent aussi être des structures
ou tuples plats non vides, dont chaque champ est de type `int`, `uint` ou
`float64`. Ces valeurs sont passées par valeur dans l'ordre de déclaration,
avec des champs de huit octets alignés sur huit octets. L'adaptateur doit
vérifier que cette disposition correspond exactement au type de l'API C.
Le compilateur choisit la transmission native en registres, sur pile ou par
copie indirecte selon la cible.

Les classes, protocoles, héritages, ressources, collections et records imbriqués
ne font pas partie de cette surface. Les résultats records et les paramètres
records de `C.function` ne sont pas admis. Le backend LLVM expérimental refuse
actuellement les callbacks records et les appels C indirects ; employer le
backend natif pour ces opérations.

Résoudre la table, maintenir son propriétaire en vie et valider l'adresse
restent entièrement la responsabilité de l'adaptateur.

[Revenir à l'interopérabilité](README.md) ·
[Connaître les limites](Limits.md)
