## Similarity Graph for an App

You may want to get the similarity graph for a network to look at links. 

1. Find an app id, such as com.whatsapp

2. Search for the similar apps using the similar apps function. 

3. Extract the app ids and re-run step 2 for each new app id. 

This should provide a series of CSVs for each app. 

Creating a directed graph requires processing each CSV to get the form of initial app -> similar app as a list or into a new CSV. 

You should then be able to use either a graphing library in Python, R, or your own language, or Gephi to explore the links.

### An example

This assumes that you have already installed this package. The code will take a seed application and build a small network of associated applications. 

```python
import networkx as nx
import os
import pandas as pd
```
 
Now to load the seed node. Here we find the associated similar apps to the seed app and then get their details. We need to remember that that this similarity is likely to change. 

```python
app_id = 'com.deliveroo.orderapp'
country = "gb"
language = "en"

fh = open(os.path.join(os.getcwd(),"appecology.csv"),"a")
similar = scraper.get_similar_app_ids_for_app(app_id, country = country, lang = language)
similar_app_details = scraper.get_multiple_app_details(similar, country=country, lang=language)
````

Now that we have the initial details, we search for each app and their similar apps. 

```python
for app in similar_app_details:
    sim_app_id = app["appId"]
    print(sim_app_id)
    fh.write("{}, {}\n".format(app_id, sim_app_id))
    similar1 = scraper.get_similar_app_ids_for_app(sim_app_id, country = country, lang = language)
    similar_app_details1 = scraper.get_multiple_app_details(similar1, country=country, lang=language)
    for app1 in similar_app_details1:
        fh.write("{}, {}\n".format(sim_app_id, app1['appId']))
```
Now to create a GEXF graph using Networkx to load into tools like Gephi.
```python
df = pd.read_csv(os.path.join(os.getcwd(),"appecology.csv"))
df.columns = ['source', 'target']
Graphtype = nx.Graph()
G = nx.from_pandas_edgelist(df, create_using=Graphtype)
nx.write_gexf(G, os.path.join(os.getcwd(),"appecology.gexf"))
```

The spreadsheet data enables further analysis of other aspects, such as associated developers. This method, with some tweaking to the method names, should be possible using the [DMI iTunes](https://pypi.org/project/itunes-app-scraper-dmi/) package. 