# French ISIL to IdRef Resolver

A lightweight, client-side resolver that maps French ISIL identifiers to their corresponding authority records in [IdRef](https://www.idref.fr/).

**Live service:**  
https://zeitschriftendatenbank.github.io/idref-isil-resolver/

## Purpose

The International Standard Identifier for Libraries and Related Organisations (ISIL, ISO 15511) provides unique identifiers for libraries and related organisations.

This resolver makes it possible to use a French ISIL to access the corresponding authority record in IdRef, the French national authority database.

It is designed to be used as a simple redirect service, for example as a target for persistent identifier services such as [w3id.org](https://w3id.org/).

## How to use it

Pass the French ISIL as the value of the `isil` URL parameter.

**Example:**

https://zeitschriftendatenbank.github.io/idref-isil-resolver/?isil=FR-740106201

The resolver automatically starts the lookup and redirects the browser to the corresponding IdRef authority record if exactly one match is found.

The ISIL must follow the French format:

`FR-` followed by a nine-digit RCR identifier.

### Manual lookup

The resolver can also be opened without a URL parameter:

https://zeitschriftendatenbank.github.io/idref-isil-resolver/

Enter a French ISIL in the input field and click **Search IdRef**.

## How it works

The resolver is a static HTML page containing JavaScript. No server-side application, database or local mapping table is required.

The lookup is performed directly by the user's browser.

The process consists of the following steps:

1. **Read the ISIL**  
   The resolver reads the `isil` URL parameter or accepts an ISIL entered manually.

2. **Extract the RCR identifier**  
   The `FR-` prefix is removed. The remaining nine-digit number is the RCR identifier used for the search.

3. **Query IdRef**  
   The resolver sends a request to the IdRef Solr service:

   `https://www.idref.fr/Sru/Solr`

   The query uses the IdRef index `rcr_t`, for example:

   `rcr_t:740106201`

4. **Process the response**  
   IdRef returns an XML response. The resolver extracts the PPN (`ppn_z`) from the matching records.

5. **Redirect or display results**  
   - **Exactly one result:** the browser is redirected to `https://www.idref.fr/{PPN}`.
   - **No results:** an appropriate message is displayed.
   - **Multiple results:** the matching records are displayed as links. No automatic redirect takes place.

## Technical details

- **Technology:** HTML, CSS and JavaScript
- **Hosting:** GitHub Pages
- **Backend:** None
- **Data storage:** No local mapping database
- **Lookup service:** IdRef Solr interface
- **Response format:** XML
- **Search index:** `rcr_t`
- **Target identifier:** IdRef PPN (`ppn_z`)
- **Redirect target:** `https://www.idref.fr/{PPN}`

The browser communicates directly with IdRef. This requires the IdRef service to permit cross-origin requests (CORS).

The resolver does not maintain or cache mappings between ISILs and IdRef records. The result therefore depends on the current data and availability of the IdRef service.

## Integration with w3id.org

The resolver can be used as a target for persistent ISIL identifiers.

For example, a rewrite rule for French ISILs could redirect requests to the GitHub Pages resolver:

```apache
RewriteRule ^FR-(.+)$ https://zeitschriftendatenbank.github.io/idref-isil-resolver/?isil=FR-$1 [R=303,L]
```

This allows a persistent identifier such as:

https://w3id.org/isil/FR-740106201

to resolve via the IdRef service without requiring a separate server-side application.

## Limitations

- Currently designed for French ISILs with a nine-digit RCR identifier.
- The resolver depends on the availability of the IdRef Solr service.
- Automatic redirection is only performed when exactly one matching record is returned.
- Multiple matches require the user to select the appropriate record.
- The resolver does not create, modify or maintain authority records in IdRef.

## License

Please refer to the repository's license information.

## Contact

[Zeitschriftendatenbank (ZDB)](https://www.zeitschriftendatenbank.de/)


---

# Résolveur ISIL français vers IdRef

Un résolveur léger fonctionnant côté client qui permet de retrouver les notices d'autorité correspondantes dans [IdRef](https://www.idref.fr/) à partir d'un identifiant ISIL français.

**Service en ligne :**  
https://zeitschriftendatenbank.github.io/idref-isil-resolver/

## Objectif

L'Identifiant international normalisé pour les bibliothèques et organismes apparentés (ISIL, ISO 15511) permet d'identifier de manière univoque les bibliothèques et les organismes apparentés.

Ce résolveur permet d'utiliser un ISIL français pour accéder à la notice d'autorité correspondante dans IdRef, le référentiel national français des autorités.

Il est conçu comme un service de redirection simple, qui peut notamment être utilisé avec des services d'identifiants pérennes tels que [w3id.org](https://w3id.org/).

## Comment l'utiliser ?

Transmettez l'ISIL français comme valeur du paramètre URL `isil`.

**Exemple :**

https://zeitschriftendatenbank.github.io/idref-isil-resolver/?isil=FR-740106201

Le résolveur lance automatiquement la recherche et redirige le navigateur vers la notice d'autorité IdRef correspondante lorsqu'une seule correspondance est trouvée.

L'ISIL doit respecter le format français :

`FR-` suivi d'un identifiant RCR de neuf chiffres.

### Recherche manuelle

Le résolveur peut également être ouvert sans paramètre URL :

https://zeitschriftendatenbank.github.io/idref-isil-resolver/

Saisissez un ISIL français dans le champ prévu à cet effet et cliquez sur **Search IdRef**.

## Fonctionnement

Le résolveur est une page HTML statique contenant du JavaScript. Il ne nécessite ni application côté serveur, ni base de données, ni table locale de correspondance.

La recherche est effectuée directement dans le navigateur de l'utilisateur.

Le processus comprend les étapes suivantes :

1. **Lecture de l'ISIL**  
   Le résolveur lit le paramètre URL `isil` ou accepte un ISIL saisi manuellement.

2. **Extraction de l'identifiant RCR**  
   Le préfixe `FR-` est supprimé. Le numéro de neuf chiffres restant constitue l'identifiant RCR utilisé pour la recherche.

3. **Interrogation d'IdRef**  
   Le résolveur envoie une requête au service Solr d'IdRef :

   `https://www.idref.fr/Sru/Solr`

   La recherche utilise l'index IdRef `rcr_t`, par exemple :

   `rcr_t:740106201`

4. **Traitement de la réponse**  
   IdRef renvoie une réponse XML. Le résolveur extrait le PPN (`ppn_z`) des notices correspondantes.

5. **Redirection ou affichage des résultats**
   - **Une seule correspondance :** le navigateur est redirigé vers `https://www.idref.fr/{PPN}`.
   - **Aucun résultat :** un message approprié est affiché.
   - **Plusieurs correspondances :** les notices trouvées sont présentées sous forme de liens. Aucune redirection automatique n'est effectuée.

## Détails techniques

- **Technologies :** HTML, CSS et JavaScript
- **Hébergement :** GitHub Pages
- **Backend :** aucun
- **Stockage des données :** aucune base locale de correspondance
- **Service de recherche :** interface Solr d'IdRef
- **Format de réponse :** XML
- **Index de recherche :** `rcr_t`
- **Identifiant cible :** PPN IdRef (`ppn_z`)
- **Destination de la redirection :** `https://www.idref.fr/{PPN}`

Le navigateur communique directement avec IdRef. Le service IdRef doit donc autoriser les requêtes inter-origines (CORS).

Le résolveur ne conserve ni ne met en cache les correspondances entre les ISIL et les notices IdRef. Le résultat dépend donc des données et de la disponibilité actuelles du service IdRef.

## Intégration avec w3id.org

Le résolveur peut être utilisé comme cible pour les identifiants ISIL pérennes.

Par exemple, une règle de réécriture pour les ISIL français peut rediriger les requêtes vers le résolveur hébergé sur GitHub Pages :

```apache
RewriteRule ^FR-(.+)$ https://zeitschriftendatenbank.github.io/idref-isil-resolver/?isil=FR-$1 [R=303,L]
```

Un identifiant pérenne tel que :

https://w3id.org/isil/FR-740106201

peut ainsi être résolu via le service IdRef sans nécessiter d'application spécifique côté serveur.

## Limitations

- Le résolveur est actuellement conçu pour les ISIL français comportant un identifiant RCR de neuf chiffres.
- Le fonctionnement dépend de la disponibilité du service Solr d'IdRef.
- La redirection automatique n'est effectuée que lorsqu'une seule notice correspondante est trouvée.
- En cas de résultats multiples, l'utilisateur doit sélectionner la notice appropriée.
- Le résolveur ne crée, ne modifie et ne gère aucune notice d'autorité dans IdRef.

## Licence

Veuillez consulter les informations relatives à la licence dans le dépôt GitHub.

## Contact

[Zeitschriftendatenbank (ZDB)](https://www.zeitschriftendatenbank.de/)
