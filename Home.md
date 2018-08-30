> ## repo_p113  
### Project p113 (Lupus in St Lucia). Algorithm repository  

In this report we document the epidemiology of systemic lupus erythematosus (SLE) in St. Lucia. Data have been collected on 143 people living with SLE and attending Dr. King’s rheumatology clinic in the south of the island from 1995, then in the north (at Tapion Hospital) from 1996, then at Bay Medical Centre from 2004. Patients have been self-referred or referred by health care practitioners across St. Lucia. As the only practice specializing in the treatment of SLE in St. Lucia, this dataset is anecdotally expected to represent near-enumeration of all people living with SLE in St. Lucia.

For details of each Stata algorithm in this project, see the Table below: 
  
|DO file|Description|
|---|---|
|`lupus_lca_preparation.do`|Data received from Amanda Greenidge. April 30, 2018. Preparing the Excel flatfile for analysis. This `.do` file also contains all tabulations for statistical report|
|`lupus_lca_regressions.do`|Regressions. Effect of SEP on:<br> 1. Disease Severity, and<br> 2. Drug Adherence|
|`lupus_lca_graphics.do`|All graphics for statistical report:<br> - **Figure 1.** Numbers of SLE cases by Year of Diagnosis<br> - **Figure 2.** Numbers of SLE cases by St. Lucia districts<br> - **Figure 3.** Adherence by SEP (for which we use education)<br> - **Figure 4.** In self-help programme by SEP (education)<br> - **Figure 5.** Immonosuppressants (x4 of these) by SEP (education)<br> - **Figure 6a.** Severity count by SEP (education)<br> - **Figure 6b.** Severity count by SEP (education)<br> - **Figure 7a.** Severity score by discount status<br> - **Figure 7b.** Severity score by discount status|
|`lupus_lca_graphics_regressions.do`|Plot of regression coefficients|
|`lupus_lcs_map.do`|Chloropleth of lupus incidence by district|
