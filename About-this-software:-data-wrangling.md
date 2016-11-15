# wrangling the field data ready for "learning" the process model

The following data wrangling pipeline is used to re-shape the data and write a Netica casefile for learning the GrasslandBBN:

1. Raw field data in
2. Summarise field data by quadrat
3. Summarise data by transect
4. Summarise data by management unit
5. Shape into casefile format and write the Netica Casefile

 The analyses contained in the `remake.yml` file follow this procedure, excluding the 2010 - 2011 data. Note that the 2010 - 2011 data enters the pipeline at step 4, as his data has already been pre-summarised before being committed to this repository, due to availability reasons.