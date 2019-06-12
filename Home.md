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

# Activitat 3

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


**4)** En quines poblacions plourà durant aquests dies?

```xpath
/temps/poblacio/data/pluja/../@dia/../../nom/text()
```

**5)** Quines són totes les temperatures previstes per a les 8 del matí a Camprodon? Ruta
absoluta

```xpath
/temps/poblacio[nom="Camprodon"]/data/previsio[@hora="08:00"]/graus/text()
```


---

# Feu els següents exercicis:

[Pàgina mclibre](http://www.mclibre.org/consultar/xml/ejercicios/xpath.html)

---

**XPath - Ejercicio 1 - Expresiones simples**

---

Dado el siguiente documento XML, escriba las expresiones XPath que devuelvan la respuesta deseada (mostrada en los cuadros).

**XPath - Ejercicio 1-1**
Nombre del Instituto:

 - //ies/nombre

**XPath - Ejercicio 1-2**
Página web del Instituto:

 - //web/text()

**XPath - Ejercicio 1-3**
Nombre de los Ciclos Formativos:

 - //ciclo/nombre/text()

**XPath - Ejercicio 1-4**
Siglas por las que se conocen los Ciclos Formativos:

 - //@id

**XPath - Ejercicio 1-5**
Años en los que se publicaron los decretos de título de los Ciclos Formativos:

 - //@año

**XPath - Ejercicio 1-6**
Ciclos Formativos de Grado Medio (se trata de obtener el elemento <ciclo> completo):

**Nota:** Resuelva este ejercicio de dos formas distintas, en un único paso de búsqueda y en dos pasos de búsqueda.

 - //ciclo[grado="Medio"]

 - //grado[.="Medio"]/..

**XPath - Ejercicio 1-7**
Nombre de los Ciclos Formativos de Grado Superior:

Nota: Resuelva este ejercicio de dos formas distintas, en un único paso de búsqueda y en dos pasos de búsqueda.

 - //nombre[../grado="Superior"]

 - //ciclo[grado="Superior"]/nombre **|** //grado[.="Superior"]/../nombre

**XPath - Ejercicio 1-8**
Nombre de los Ciclos Formativos anteriores a 2010:

Nota: Resuelva este ejercicio de dos formas distintas, en un único paso de búsqueda y en dos pasos de búsqueda.

 - //nombre[../decretoTitulo/@año<2010]/text()

 - //@año[.<2010]/../../nombre/text() **|** //decretoTitulo[@año<2010]/../nombre/text() 

**XPath - Ejercicio 1-9**
Nombre de los Ciclos Formativos de 2008 o 2010:

Nota: Resuelva este ejercicio de dos formas distintas, en un único paso de búsqueda y en dos pasos de búsqueda.

 - //nombre[../decretoTitulo/@año=2008 or ../decretoTitulo/@año=2010]/text()

 - (//@año[.=2008]|//@año[.=2010])/../../nombre/text() **|** //decretoTitulo[@año=2008 or @año=2010]/../nombre/text()

---

**XPath - Ejercicio 2 - Expresiones simples**

---

Dado el siguiente documento XML, escriba las expresiones XPath que devuelvan la respuesta deseada (mostrada en los cuadros).

**XPath - Ejercicio 2-1**
Nombre de los módulos que se imparten en el Instituto:

 - //nombre/text()

**XPath - Ejercicio 2-2**
Nombre de los módulos del ciclo ASIR:

Nota: Resuelva este ejercicio de dos formas distintas, en un único paso de búsqueda y en dos pasos de búsqueda.

 - //nombre[../ciclo="ASIR"]/text()
 - //modulo[ciclo="ASIR"]/nombre/text() **|** //ciclo[.="ASIR"]/../nombre/text()

**XPath - Ejercicio 2-3**
Nombre de los módulos que se imparten en el segundo curso de cualquier ciclo:

Nota: Resuelva este ejercicio de dos formas distintas, en un único paso de búsqueda y en dos pasos de búsqueda.

 - //nombre[../curso=2]/text()
 
 - //modulo[curso=2]/nombre/text() **|** //curso[.=2]/../nombre/text()

**XPath - Ejercicio 2-4**
Nombre de los módulos de menos de 5 horas semanales:

Nota: Resuelva este ejercicio de dos formas distintas, en un único paso de búsqueda y en dos pasos de búsqueda.

 - //nombre[../horasSemanales<5]/text()
 
 - //modulo[horasSemanales<5]/nombre/text() **|** //horasSemanales[.<5]/../nombre/text()

**XPath - Ejercicio 2-5**
Nombre de los módulos que se imparten en el primer curso de ASIR:

Nota: Resuelva este ejercicio de dos formas distintas, en un único paso de búsqueda y en dos pasos de búsqueda.

 - //nombre[../ciclo="ASIR" and ../curso=1]/text()

 - //modulo[ciclo="ASIR" and curso=1]/nombre/text()

**XPath - Ejercicio 2-6**
Horas semanales de los módulos de más de 3 horas semanales:

Nota: Resuelva este ejercicio de dos formas distintas, en un único paso de búsqueda y en dos pasos de búsqueda.

 - //horasSemanales[.>3]/text()ç

 - //modulo[horasSemanales>3]/horasSemanales/text()

---

**XPath - Ejercicio 3 - Expresiones anidadas**

---

Dado el siguiente documento XML, escriba las expresiones XPath que devuelvan la respuesta deseada (mostrada en los cuadros).

XPath - Ejercicio 3-1
Nombre de los módulos del ciclo "Sistemas Microinformáticos y Redes" (en la expresión final no deben aparecer las siglas SMR):

 - //ciclo[nombre="Sistemas Microinformáticos y Redes"]/@id

 - //modulo[ciclo="SMR"]/nombre/text()

 - //modulo[ciclo=//ciclo[nombre="Sistemas Microinformáticos y Redes"]/@id]/nombre/text()

XPath - Ejercicio 3-2
Nombre de los ciclos que incluyen el módulo "Lenguajes de marcas y sistemas de gestión de información":

 - //modulo[nombre="Lenguajes de marcas y sistemas de gestión de información"]/ciclo/text()

 - //ciclo[@id="ASIR"]/nombre/text()

 - //ciclo[@id="DAW"]/nombre/text()

 - //ciclo[@id=//modulo[nombre="Lenguajes de marcas y sistemas de gestión de información"]/ciclo]/nombre/text()

XPath - Ejercicio 3-3
Nombre de los módulos de ciclos de Grado Superior:

 - //ciclo[grado="Superior"]/@id

 - //modulo[ciclo="ASIR"]/nombre/text()

 - //modulo[ciclo="DAW"]/nombre/text()

 - //modulo[ciclo=//ciclo[grado="Superior"]/@id]/nombre/text()

XPath - Ejercicio 3-4
Nombre de los módulos de ciclos cuyo título se aprobó en 2008:

 - //decretoTitulo[@año=2008]/../@id

 - //modulo[ciclo="SMR"]/nombre/text()

 - //modulo[ciclo=//decretoTitulo[@año=2008]/../@id]/nombre/text()

XPath - Ejercicio 3-5
Grado de los ciclos con módulos de primer curso:

 - //modulo[curso=1]/ciclo

 - //ciclo[@id="ASIR"]/grado/text()

 - //ciclo[@id="DAW"]/grado/text()

 - //ciclo[@id=//modulo[curso=1]/ciclo]/grado/text()

---

# XQUERY BAILES

---

• Mostrar cadascun dels noms dels balls amb l'etiqueta "losbailes". 

```xquery
for $baile in doc("/home/gs/bailes.xml")/bailes/baile
return $baile/nombre/text()
```

• Mostrar els noms dels balls seguits amb el número de places entre parèntesis, tots dos dins de la mateixa etiqueta "losbailes". 

```xquery
for $baile in doc("/home/gs/bailes.xml")/bailes/baile
return concat('<losbailes>', $baile/nombre/text(),' (',$baile/plazas, ')','</losbailes>')

```

• Mostrar els noms dels balls el preu dels quals sigui major de 30. 

```xquery
for $baile in doc("/home/gs/bailes.xml")/bailes/baile
where $baile/precio > 30
return $baile/nombre/text()
```

• Mostrar els noms dels balls el preu dels quals sigui major de 30 i la moneda "euro". 

```xquery
for $baile in doc("/home/gs/bailes.xml")/bailes/baile
where $baile/precio > 30 and $baile/precio/@moneda="euro"
return $baile/nombre/text()
```

• Mostrar els noms i la data de començament dels balls que comencin el mes de gener (utilitza per a buscar-ho la cadena de text "/1/"). 

```xquery
for $baile in doc("/home/gs/bailes.xml")/bailes/baile
where $baile/precio > 30 and $baile/precio/@moneda="euro"
return $baile/nombre/text()
```

• Mostrar els noms dels professors i la sala en la qual fan classe, ordena'ls per sala. 

```xquery
for $baile in doc("/home/gs/bailes.xml")/bailes/baile
where $baile/precio > 30 and $baile/precio/@moneda="euro"
return $baile/nombre/text()
```

• Mostrar els noms dels professors eliminant els repetits i completar cada nom amb totes les sales en la qual dóna classe, ordena'ls per nom. 

```xquery
for $baile in doc("/home/gs/bailes.xml")/bailes/baile
where $baile/precio > 30 and $baile/precio/@moneda="euro"
return $baile/nombre/text()
```

• Mostrar la mitjana dels preus de tots els balls. 

```xquery
for $baile in doc("/home/gs/bailes.xml")/bailes/baile
where $baile/precio > 30 and $baile/precio/@moneda="euro"
return $baile/nombre/text()
```

• Mostrar la suma dels preus dels balls de la sala 1. 

```xquery
for $baile in doc("/home/gs/bailes.xml")/bailes/baile
where $baile/precio > 30 and $baile/precio/@moneda="euro"
return $baile/nombre/text()
```

---

