Welcome to the M4_UF2 wiki!

# Activitat 1

---

L'objectiu d'aquesta activitat és fer servir expressions XPath per extreure resultats d'un
document XML.
Tenim un fitxer XML que conté informació de les notes finals de diferents alumnes i de
diferents cicles i se us demana que genereu les expressions XPath que responen les preguntes
següents.

**1)** Quins cicles formatius s'imparteixen en l'institut?

```xpath
/institut/cicles/especialitat/cicle/text()
```

**2)** Quins cicles formatius de grau mitjà s'imparteixen en l'institut?

```xpath
/institut/cicles/especialitat/cicle[@grau="Mig"]/text()
```

**3)** Quins són els noms dels alumnes suspesos?

```xpath
/institut/notes/classe/alumne[@aprovat="NO"]/nom/text()
```

**4)** Quantes dones cursen el cicle d'ASIX?

```xpath
/institut/notes/classe[@nom="ASIX"]/count(alumne[genere="Dona"])
```


**6)** Quina és la llista de classe d'SMX?

```xpath
/institut/notes/classe[@nom="SMX"]/alumne/nom/text()
```

**7)** En quins cicles hi ha alumnes que han tret un 10?

```xpath
/institut/notes/classe/alumne[nota=10]/nom/text()
```

**8)** Quants alumnes han aprovat ASIX?

```xpath
/institut/notes/classe[@nom="ASIX"]/count(alumne[@aprovat="SI"])
```

**9)** Quin percentatge d'aprovats té el centre?

```xpath
/institut/count(notes/classe/alumne[@aprovat="SI"])*0.100
```
---

# Activitat 2

---
L'objectiu d'aquesta activitat és fer servir expressions XPath per extreure resultats d'un
document XML.
En la lliga dels Rovellons s'emmagatzemen els resultats del campionat en un document XML. A
partir d'aquest fitxer es volen obtenir tota una sèrie de respostes a partir d'expressions Xpath.

**1)** Quants partits han jugat els Vermells?

```xpath
count(//equip[nom="Vermells"])
```

**2)** Quins partits han jugat a casa els Blancs?

```xpath
count(//equip[nom="Blancs" and @juga="local"])
```

**3)** Quants jugadors han marcat gols abans de la mitja part (minut 45) tot jugant com a locals?

```xpath
//equip[@juga="local" and nom="Blancs"]/gol/jugador[@minut>=45]
```

**5)** En quines jornades els Verds han jugat a casa?

```xpath
count(lliga/jornada/partit/equip[@juga="local" and nom="Verds"])
```

---

Activitat 3

---

L'objectiu d'aquesta activitat és fer servir expressions XPath per extreure resultats d'un
document XML.
A partir d'un XML que conté informació sobre les previsions del temps de diferents poblacions
de Catalunya durant el maig de 2018.

Elaboreu les expressions XPath que responguin les preguntes següents:

**1)** Quin temps o estat farà a Girona el 23 de maig a les 14.00?

```xpath
/temps/poblacio[nom="Girona"]/data[@dia="23-05-2018"]/previsio[@hora="14:00"]/estat/text()
```

**2)** Quina quantitat de pluja caurà a Salt el dia 22 de maig?

```xpath
/temps/poblacio[nom="Salt"]/data[@dia="22-05-2018"]/pluja/text()
```

**3)** Quins dies ha plogut a Olot?

```xpath

```

**4)** En quines poblacions plourà durant aquests dies?

```xpath
/temps/poblacio/data/pluja/../@dia/../../nom/text()
```

**5)** Quines són totes les temperatures previstes per a les 8 del matí a Camprodon? Ruta
absoluta

```xpath
/temps/poblacio[nom="Camprodon"]/data/previsio[@hora="08:00"]/graus/text()
```

**8)** En quin lloc hi haurà la temperatura més alta?

```xpath


```

---

# Feu els següents exercicis:

![Pàgina mclibre](http://www.mclibre.org/consultar/xml/ejercicios/xpath.html)

---