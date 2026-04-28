**Ontologies can be added to OLS in 1 of 2 ways.**

1. All ontologies registered with the [OBO Foundry](http://www.obofoundry.org/) are automatically added to OLS. Hence, one way to get your ontology onto OLS is to register your ontology with the [OBO Foundry](http://obofoundry.org/docs/NewOntologyRegistrationInstructions.html). **This is the preferred way to add your ontology to OLS** as will ensure it long term maintainability and relevance.
1. In exceptional circumstances your ontology can be directly added to OLS if it cannot be added via OBO. To do this you have to do the following:
   1. Download and fill out this [spreadsheet](https://github.com/EBISPOT/ols4/blob/dev/New%20OLS%20ontology%20request.xlsx).
   1. In filling out the spreadsheet the 2 most important fields are:
      - preferredPrefix: This should be a string of lowercase character at least 5 characters long. This string must be unique on OLS.
      - ontology_purl: This is the permanent publicly accessible URL from where OLS will load your. This is also the URL that OLS checks on a frequent basis to check for new releases of your ontology.
   1. Create a [new issue](https://github.com/EBISPOT/ols4/issues/new/choose) asking for your ontology to be added and upload the filled-out spreadsheet.


**Please note the following:**
1. Only biologic and/or bioinformatics related ontologies may be added to the EBI OLS instance. If your ontology is not biologic and/or bioinformatics related you can still [host](https://github.com/EBISPOT/ols4#deploying-ols4) your own instance of OLS with any ontologies you require. 
2. Ideally your ontology should be sustainable in the long term and kept up to date. Any motivation you can provide wrt the community that will support your ontology will be helpful.
3. Currently OLS only supports ontologies in XML/RDF format.