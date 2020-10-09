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
Mostre les branques que tenim i la que te un (*) és la que s'utilitza.

![](https://user-images.githubusercontent.com/71660913/95473374-54ebba80-0984-11eb-902b-18232590b72e.png)

##### ```git branch -v```
Ens mostre totes les branques locals amb el ultim commit.

![](https://user-images.githubusercontent.com/71660913/95473630-95e3cf00-0984-11eb-9f1f-520d2cdecf1c.png)

##### ```git checkout -b new_branch```
Canviem a la nova branca "new_branch"

##### ```git branch --no-merged```
Nomes ensenye les branques no no estan fusionades.

![](https://user-images.githubusercontent.com/71660913/95475272-54ecba00-0986-11eb-8789-2745ba718b63.png)

##### ```git branch -d new_branch```
-d serveix per borrar una branca però si no esta fusionada del tot amb les altres ens mostrara un error.

![](https://user-images.githubusercontent.com/71660913/95475680-c4fb4000-0986-11eb-9282-e8c0673f55f1.png)

##### ```git branch -D new_branch```
Per arreglar el error anterior tenim que posar la -D per a que s'esborri. És com si la obliguesiss a borrar-se.

![](https://user-images.githubusercontent.com/71660913/95475882-faa02900-0986-11eb-82bb-55e7ba1b8133.png)

***
## Inspecting Changes

##### ```git log --oneline```
Ens mostre tota la info de les branques i els canvis que s'han fet en una linia.

![](https://user-images.githubusercontent.com/71660913/95476633-b8c3b280-0987-11eb-8ae6-02da5322a012.png)

##### ```cat index.md```
cat ensenya el que hi ha dins el fitxer index.md

![](https://user-images.githubusercontent.com/71660913/95476796-eb6dab00-0987-11eb-85f9-1f5bb00f12be.png)

##### ```git diff old_commit..new_commit```
El diff mostra la diferencia que hi ha hagut entre un commit i l'altre.

![](https://user-images.githubusercontent.com/71660913/95477145-50c19c00-0988-11eb-9c2e-868b36150725.png)

##### ```git diff old_commit..new_commit nom_fitxer```
Podem veure la mateixa info que abans l'unic que ara si volem podem triar de quin fitxem volem visualitzar els canvis que hi han hagut entre un commit i l'altre.

![](https://user-images.githubusercontent.com/71660913/95477695-e78e5880-0988-11eb-891e-6c2f437e055c.png)

##### ```git show num_commit nom_fitxer```
Show mostre tota la informació del fitxer, tant com els canvis, com l'autor, la data...etc.

![](https://user-images.githubusercontent.com/71660913/95478075-5b306580-0989-11eb-839a-55999d1e568b.png)

***
## Working with Older Versions of the Repo

##### ```git checkout num_commit```
Serveix per mirar a dins de un commit.

![](https://user-images.githubusercontent.com/71660913/95478308-ab0f2c80-0989-11eb-9d90-32b8440b4557.png)

##### ```git branch```
Deslliga el HEAD de la branca master.

![](https://user-images.githubusercontent.com/71660913/95478521-e6116000-0989-11eb-89bb-3b8a9a1baee8.png)

##### ```git diff HEAD..master index.md```
Ens mostre els canvis que hi han hagut entre el HEAD i master sobre el fitxer que volem.

![](https://user-images.githubusercontent.com/71660913/95478646-16f19500-098a-11eb-8dcd-4e059311d5b2.png)

##### ```Que pots fer quant el HEAD es deslliga?```
* Executar el codi
* Compilar el codi
* Pots tornar enrere el temps i trobar algun bug que s'ha introduït.
* Pots fer commit.
   1. Aquestos commits no faran canvis al codi de la branca master
   2. Però tampoc és guardaran com a master.

##### ```Tornar un altre cop a la branca master```
![](https://user-images.githubusercontent.com/71660913/95608153-01996b00-0a5d-11eb-9fc6-b7007cdb3b58.png)
**Si no crees una nova branca, el status del HEAD que està deslligada desapareix.**

##### ```git diff --cached index.md```
Ens motra els canvis que s'han fet al fitxer.
![](https://user-images.githubusercontent.com/71660913/95609364-db74ca80-0a5e-11eb-9979-af20015866be.png)

##### ```git rever vs git reset```

* git revert:
   1. Pot revertir nomes un commit.
   2. Crea un nou commit per els canvis.
   3. No modifica el historial anterior.

* git reset:
   1. No crea un nou commit, solament esborra els antics.
   2. Modifica el passat.
   3. Es un problema si has compartit el que està borrat amb els altres.
   **Es perillos el git reset, utilitzeu-lo amb precaució.**

