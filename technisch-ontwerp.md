
Technisch ontwerp
 

Inhoudsopgave
Inhoudsopgave	2
Technische specificaties	3
Relationeel datamodel	3

 
Technische specificaties
Hier onder zie je een use case voor het systeem om iets te huren. 
Relationeel datamodel
Hier onder zie je een relationeel datamodel van de database.
(erd)








***
Object
Definitie       Hier komen de informatie van de objecten in voor
***
Attribuutnaam	Datatype	Toelichting
id	int	Dit is de primary key.
koopdatum	datetime	n.v.t.
beschikbaar	boelean	n.v.t.
informatie	var	n.v.t.
Naam	var	n.v.t.
Img_id	int	Dit is een foreign key.
Relatie	Toelichting
img	Dit is een 1 op meer relatie
rent	Dit is een meer op 1 relatie


	img
Definitie	Hier komen de afbeelding voor de objcten terecht 
Attribuutnaam	Datatype	Toelichting
id	int	Dit is de primary key.
img	var	n.v.t.
naam	var	n.v.t.
Relatie	Toelichting
object	Dit is een meer op 1 relatie


	Fouserbundle
Definitie	Hier komt de informatie van de user.
Attribuutnaam	Datatype	Toelichting
id	int	Dit is de primary key.
Fouserbundle	int, var, datetime 	Hier komt de data van de user(naam, achternaam, email enz.). 
Relatie	Toelichting
rent	Dit is een meer op 1 relatie



	rent
Definitie	Hier komt de informatie van de huur in voor
Attribuutnaam	Datatype	Toelichting
id	int	Dit is de primary key.
rent_datum	datetime	n.v.t.
fos_user_id	int	Dit is een foreign key.
object_id	int	Dit is een foreign key.
Relatie	Toelichting
img	Dit is een 1 op meer relatie
rent	Dit is een meer op 1 relatie



