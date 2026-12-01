# TP1 — SOAP et WSDL

`Nom:` Zein El Abidine Bou Oubeid
`Matricule:` 24048

## Étape 1

1. L’annotation `@WebService` transforme la classe en service web.
   L’annotation `@WebFault` déclare l’exception comme erreur dans le contrat.

2. Le constructeur vide permet à JAXB de créer les objets lors de
   la conversion entre les données XML et les objets Java.

## Étape 2

1. URL : http://localhost:8080/bib/EmpruntService

   Les opérations sont :
   - `emprunterLivre` : reçoit `idAdherent` et `isbn` ;
     retourne un emprunt avec `numero` et `dateRetour`.
   - `rendreLivre` : reçoit `numeroEmprunt` ;
     retourne une `penalite`.

2. Le binding utilise le style `document`, avec `use="literal"`.
   Il utilise SOAP 1.1.

3. Dans le XSD généré, `isbn` et `dateRetour` sont de type
   `xs:string`. La règle de format de l’ISBN, écrite dans le code
   Java, n’apparaît pas dans le schéma.

4. Dans la requête générée par SoapUI, `idAdherent` et `isbn`
   ne portent pas de préfixe d’espace de noms.

5. HTTP transporte le message, XML représente les données,
   SOAP organise le message, et WSDL décrit le contrat du service.

## Étape 3

1. SOAP utilise ici HTTP POST pour envoyer un message XML dans
   le corps de la requête, même si l’opération consulte une donnée.

2. Le jeton n’a pas empêché le traitement : le serveur ne le traite
   pas et le Header ne demande pas obligatoirement sa compréhension.

3. Avec l’enveloppe SOAP 1.2 et Content-Type text/xml, curl a reçu
   « Empty reply from server ». Le binding du service utilise SOAP 1.1.

4. Les cinq corrections sont :
   - `soap:envelope` → `soap:Envelope` ;
   - l’espace de noms `bibliotheque` → `bib` ;
   - `</rendreLivre>` → `</bib:rendreLivre>` ;
   - `bib:numero` → `numeroEmprunt`, sans préfixe ;
   - déplacer le Header avant le Body.

## Étape 4

1. ISBN invalide : HTTP 500, faultcode `S:Client`,
   faultstring « ISBN mal formé : 978-2-10 ».

   Livre indisponible : HTTP 500, faultcode `S:Server`,
   faultstring « Livre indisponible ».

2. Le `detail` contient l’ISBN et la date de retour prévue.
   Sa structure est décrite par le type associé à
   `LivreIndisponible` dans le schéma XSD lié au WSDL.

3. JAX-WS a choisi `S:Server` pour le livre indisponible.
   On pourrait choisir `Client` pour représenter une demande
   portant sur un livre indisponible.

4. Avec `mustUnderstand="1"`, le serveur renvoie une Fault
   `S:MustUnderstand` car il ne comprend pas le jeton.
   Avec `0`, il peut ignorer le jeton.

5. En SOAP 1.1, la Fault utilise `faultcode`, `faultstring`
   et éventuellement `detail`. En SOAP 1.2, elle utilise
   `Code`, `Reason` et éventuellement `Detail` ; le code
   `Sender` correspond à `Client` en SOAP 1.1.


Merci ! Tes fichiers confirment les réponses de l’étape 5. Tu peux ajouter ceci dans `reponses.md` :


## Étape 5 

1. Retrouvez l’opération, son message de Fault et l’action SOAP.

- Opération : `emprunterLivre`.
- Message d’erreur : `LivreIndisponibleFault`, associé à la Fault `LivreIndisponible`.
- Action SOAP : `http://supnum.mr/bib/emprunterLivre`.

2. Quelle est la signature de `emprunterLivre` dans `EmpruntPortType` ?

```java
EmpruntType emprunterLivre(String idAdherent, String isbn)
    throws LivreIndisponibleFault;
```

La méthode reçoit l’identifiant de l’adhérent et l’ISBN, retourne un `EmpruntType` et peut déclencher l’exception `LivreIndisponibleFault`.

3. Quel type Java a été généré pour `dateRetour` ?

Le type généré est `XMLGregorianCalendar`, correspondant au type `xs:date` dans le WSDL. Dans la partie A, `dateRetour` était une `String` en Java et son type XSD était `xs:string`.

4. Quel est le nom de la classe d’exception générée et d’où vient-il ?

La classe générée est `LivreIndisponibleFault`. Son nom correspond au message `LivreIndisponibleFault` défini dans le WSDL et associé à la Fault `LivreIndisponible`.


## Étape 6 

1. Le WSDL publié est-il celui fourni ? Contient-il le motif de l’ISBN et le type `xs:date` ?

Avec l’attribut `wsdlLocation`, le service publie le contrat WSDL fourni.

Ce contrat contient :

- Le motif de l’ISBN, défini dans le type `IsbnType`.
- Le type `xs:date` pour le champ `dateRetour`.

2. Avez-vous dû modifier `01-emprunter.xml` ? Pourquoi ?

Oui. Nous avons ajouté le préfixe `bib:` aux paramètres :

```xml
<bib:idAdherent>A-117</bib:idAdherent>
<bib:isbn>978-1-234-5678-9</bib:isbn>
```

Le schéma utilise `elementFormDefault="qualified"` : les paramètres doivent donc appartenir à l’espace de noms `http://supnum.mr/bib`.

3. L’ISBN invalide est-il refusé avec et sans `@SchemaValidation` ?

- **Sans `@SchemaValidation`** : l’ISBN invalide `978-2-10` est accepté par le service.
- **Avec `@SchemaValidation`** : l’ISBN est refusé. Le serveur renvoie HTTP 500 et une Fault `S:Client`, avec un message indiquant que la valeur ne respecte pas le motif de `IsbnType`.

4. Que se passe-t-il lorsqu’on retire `wsdlLocation` ?

Metro génère un nouveau WSDL à partir des classes Java. Le schéma XSD est publié séparément.

Dans ce schéma :

- Le motif de validation de l’ISBN a disparu : `isbn` est de type `xs:string`.
- `dateRetour` reste de type `xs:date`.
- Certains noms changent, comme celui du binding, qui devient `EmpruntPortBinding`.

## Conclusion 

1. Deux différences entre les WSDL des parties A et B

- Dans la partie A, `dateRetour` est défini comme `xs:string`.
  Dans la partie B, il est défini comme `xs:date`.
- Dans la partie A, le format de l’ISBN est vérifié dans le code Java
  mais son motif n’apparaît pas dans le XSD généré. Dans la partie B,
  le contrat définit un type `IsbnType` avec un motif ISBN.

2. Que se passe-t-il si on renomme `dateRetour` dans le code ?

En **code-first**, le WSDL et le XSD sont générés à partir du code :
renommer le champ peut donc modifier le contrat publié. Les clients
qui attendent `dateRetour` risquent de ne plus reconnaître la réponse.

En **contract-first**, le WSDL fourni reste la référence. Un changement
dans l’implémentation doit rester compatible avec ce contrat.

3. Quelle approche choisir pour les deux cas ?

- **Service Paiement**, utilisé par .NET, PHP et Node.js :
  je choisis **contract-first**. Un contrat commun défini à l’avance
  aide les différentes équipes et technologies à communiquer.
- **Prototype interne de deux jours** : je choisis **code-first**,
  car il permet de créer rapidement le service et de générer
  automatiquement son contrat.