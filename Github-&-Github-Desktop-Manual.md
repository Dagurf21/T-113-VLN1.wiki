
# Github og Github Desktop Leiðbeiningar
1. [Inngangur](#inngangur)
2. [Uppsetning Reikning](#uppsetning-reiknings)
3. [Grunnaðgerðir "Cloning", "Commits", "Push" og "Pull"](#grunnaðgerðir-cloning-commits-push-og-pull)
4. ["Branching" og "Merging"](#branching-og-merging)
5. [Branching Strategies](#branching-strategies)
6. [Að leysa árekstra. i.e. "Conflict"](#að-leysa-árekstra-ie-conflict)
7. [Algeng vandamál og lausnir](#algeng-vandamál-og-lausnir)



## **Inngangur**

Þetta er Stutt handbók fyrir byrjendur á github.
Farið verður yfir helstu atriði sem þarf að kunna til að geta leyst verkefnið í Verklegt Námskeið 1

## **Uppsetning Reiknings**

[Hér er linkur á heimasvæði Github](www.github.com)
* Ýttu á "Sign Up" uppi í hægra horni
* Sláðu inn netfang og lykilorð.
* Eftir að hafa stofnað aðganginn færðu tölvupóst á netfanginu sem þú slóst inn.
* Verifyaðu netfangið þitt samkvæmt upplýsingunum í tölvupóstinum.
* Nú ert þú kominn með aðgang á Github.com !

## **Grunnaðgerðir "Cloning", "Commits", "Push" og "Pull"**
1. **Cloning** -> Cloning eða "klóna" er aðgerð í github sem afritar "project" eða "repo" í tölvuna þína. t.d. ef þú klónar þetta "repository" í tölvuna þína þá ertu kominn með öll skjöl sem eru geymd í "repositoryinu" í tölvuna þína
<br>

2. **Commits** -> Segjum að þú breytir skjölunum sem þú ert búinn að klóna í tölvuna þína. Að committa er eins og að segja öllum sem eru að vinna í sama "repositoryinu" "Hey! Þessi skjöl eru rétt núna".
<br>

3. **Push** -> Að Pusha er eins og að vista allar breytingar sem hafa verið gerðar á skjölunum á tölvunni þinni. Þú ert að "Ýta" öllum breytingum yfir á github.
<br>

4. **Pull** -> Að Pulla er öfugt við að pusha. Þú ert að tosa allar breytingar á skjölunum yfir á þína vél.

<br>

## **"Branching" og "Merging"**

1. **Branching** -> Á github eru hlutir sem heita "Branches" eða á íslensku greinar. Greinar eru einfaldlega "workspaces" þannig hægt er að hafa mörg "workspaces" á einum stað í einu projecti/Repository.
<br>

2. **Merging** -> Merging er að taka t.d. 2 greinar og sameina þær.
<br>

## **Branching Strategies**
1. Þetta er líkt því að vera með plan hvernig þú og teimið þitt munu vinna á öðruvísi hlutum í verkefni eða "Projecti" án þess að "stíga á tærnar" hjá hvort öðrum. snýst um það að plana hver gerir hvað.


## **Að leysa árekstra. i.e. "Conflict"**
Að leysa árekstra eða conflicts getur verið það versta og leiðinlegasta sem hægt er að gera á Github, allavegana ég sjálfu hef lent í miklu basli við þetta. 
En ekkert mál að leysa þessi vandamál ef maður hefur þekkingu á þessu.
Fáum dæmi.
### Þetta er þinn kóði fyrir `greeting.py`
```
def greet():
    print ("Hello, World!")

greet()
```
### Þetta er kóði frá vinnufélaga fyrir sama skjal `greeting.py`.
```
def greet():
    print ("Hello there!")

greet()
```

Github mun segja þér að það er "conflict" á skjölunum því þið báðir hafið verið að vinna í því á sama tíma.
Til að leysa það þá er best að ræða við vinnufélaga og kannski komist þið að niðustöðunni að skjalið `greeting.py` muni líta svona út.
```
def greet():
    print ("Hello amazing world!")

greet()
```


## **Algeng vandamál og lausnir**
* **Merge conflict** <br>
    **Vandamál** -> Þegar þú og vinnufélagi eru að vinna í sama skjali og reynið að "pusha" á github mun github byrja væla yfir því.
    **Lausn** -> Opnaðu skjalið sem conflictið er á. Farðu manually yfir allt og veldu hvaða kóði verður ennþá og hvaða vandamál verða eytt út.

