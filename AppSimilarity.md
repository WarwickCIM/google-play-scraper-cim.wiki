## Similarity Graph for an App

You may want to get the similarity graph for a network to look at links. 

1. Find an app id, such as com.whatsapp

2. Search for the similar apps using the similar apps function. 

3. Extract the app ids and re-run step 2 for each new app id. 

This should provide a series of CSVs for each app. 

Creating a directed graph requires processing each CSV to get the form of initial app -> similar app as a list or into a new CSV. 

You should then be able to use either a graphing library in Python, R, or your own language, or Gephi to explore the links. 