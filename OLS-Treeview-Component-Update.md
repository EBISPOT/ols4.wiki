The tree view component on the Ontology page, as well as on the Entity page, had an inherent bug that resulted in the truncation of the node's direct children there were more than 1000. This was as a result of our backend infrastructure, where we do not allow Solr to return more than 1000 results in one request for performance reasons.

To resolve this data discrepancy in the tree view structure, we have updated the component in a way that if an entity has more than 1000 direct children, then a table structure will be displayed, similar to below:

<img width="692" height="1025" alt="Screenshot 2025-08-07 at 10 40 29" src="https://github.com/user-attachments/assets/f15bfa74-463d-45aa-8ea6-441d99cb92b0" />

As a result of this change, the user will be able to filter direct children and will have access to all direct children rather than first 1000, which was the case before. Filtering the result is very simple with just typing the desired text into the search box as shown below.

<img width="630" height="679" alt="Screenshot 2025-08-07 at 10 41 48" src="https://github.com/user-attachments/assets/018fdc89-1e32-4ff9-b598-276539f6e07a" />

We believe this change enhances the usability of the tree view component for ontologies, ensures data integrity, while ensuring that OLS keeps on being performant.