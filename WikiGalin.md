# WIKI PT2 GALIN KALINOV

## En aquesta wiki tindrem el document 2 documentat.

***
## Merging branches

##### ```git log --oneline```
La comanda ens mostre els diferents comits amb els seus hash i si el commit de ara mateix es HEAD -> master o algun altre. Hi han els logs del nostre repositori.
![](https://user-images.githubusercontent.com/71660913/95114981-0b615c80-0745-11eb-8936-f21fa2f271de.png)

##### ```git branch devel```
En aquesta comanda crearem una branca devel.

##### ```git log --oneline --decorate```
Aqui fem que la branca de devel es posi al mateix nivell que la master.
![](https://user-images.githubusercontent.com/71660913/95470188-c7f33200-0980-11eb-9517-98b25ed87950.png)

##### ```git checkout devel```
Canvie la branca master per devel i ara és sobre ella on fem els canvis.
![](https://user-images.githubusercontent.com/71660913/95470484-25877e80-0981-11eb-9fbc-e722ab4e0aa8.png)

##### ```git checkout master```
Canviem la branca que estem per la master.
![](https://user-images.githubusercontent.com/71660913/95471561-5c11c900-0982-11eb-9ba4-73c1734b1ee7.png)

##### ```git merge devel```
Fa que la branca devel es fusioni cap a la master.

##### ```git branc -d devel```
Esborre la branca devel.
![](https://user-images.githubusercontent.com/71660913/95471952-c0cd2380-0982-11eb-9d92-5431ebb1b046.png)

##### ```git add index.md```
Afegim un fitxer de nom index.md

##### ```git commit -m "missatge del commit" ```
Fem el commit i posem el misstage que volem després de fer un canvi.

![](https://user-images.githubusercontent.com/71660913/95472399-49e45a80-0983-11eb-8528-3426f75661c3.png)


***
## Branch Management
##### ```git branch```

