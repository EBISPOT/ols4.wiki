The testcase that illustrates this succinctly is /testcases/related/someValuesOf.owl.

This ontology contains 2 classes `A` and `B` with object property `r`.

The ontology contains 1 axiom `A SubClassOf r some B`.

This is displayed in OLS as follows:

1. For the class `A` on the right-hand side under **Term relations** under _Subclass of_ it displays: `r some B`.
2. For the class `B` on the right-hand side under **Term relations** under _Related from_ it displays: `A`.

An example from EFO is the following

[liver disease biomarker](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fwww.ebi.ac.uk%2Fefo%2FEFO_0006845) `SubClassOf` [is about](https://www.ebi.ac.uk/ols/ontologies/efo/properties?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FIAO_0000136) `some` [liver disease](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fwww.ebi.ac.uk%2Fefo%2FEFO_0001421)

The right-hand side under **Term relations** under _Subclass of_ `liver disease biomarker` looks as follows:

![image](https://user-images.githubusercontent.com/32327979/211563897-723e47cf-a8d9-4ebb-b3ef-8655a70ed35e.png)

The right-hand side under **Term relations** under _Related from_ `liver disease` looks as follows:

![image](https://user-images.githubusercontent.com/32327979/211564152-8078c20d-f5ff-4350-a81a-2acc3a6f57c2.png)


In this example only `SubClassOf` axioms are used, however, this also applies for `EquivalentTo` axioms.






 