#  Delude Final Project

Mano'ike Delude's final R project. [Click here for the published Website](https://01a252a3-6afd-4a31-509b-96d5ec1fad28.share.connect.posit.cloud/)

##  Questions and Content

'Olena, more commonly Turmeric, and less commonly [*Curcuma longa*](https://en.wikipedia.org/wiki/Turmeric), was a medicinal canoe crop that humans migrated with during the Austronesian expansion four thousand years ago.
But itʻs a plant native to India! How did Hawaiians end up with it? \
\
This question can be answered with genetics!
To do that, I have to make sure what I'm sequencing can determine differences between Curcuma species, and Turmeric cultivars.
And also identify if there are enough preserved [herbarium](https://en.wikipedia.org/wiki/Herbarium) material from islands in the pacific to map with.
\
Summarizing phylogenetic data in a reproducible way is one of my main challenges. \
Here we combine our .excel lab workbooks (downloaded as .csv), and phylogenetic outputs (downloaded as .nexus) with repeatable code, so when our sample list grows we don't get buried in busywork.
\
Lastly we have to collect our PCR Primers into a table for any future publications.
\
These are coded with the intention that collaborators can simply add to already existing excel files and as long as they follow the format you'd simply need to replace the files in their respective data folders to replicate this output.
\
Most of this data is available through public information, the tree/primer data temporarily belongs to the Hawaii Agriculture Research Center (with permission). The project is done with public funds so it'll be freely available at a later date.

###  Cur_Herb_Map.qmd Dataset Info

In order to answer the origins of Hawai'ian turmeric, we must extract DNA from specific islands at specific points in time. Lucky for us, botanists of the past have been preserving plant tissue for over a century! I selected these three US-based Herbariums to search through for their sampling policies and their centralized locations. The resulting map will display gaps in the Pacific Island chains where the specimen search will have to be done with direct communication to local herbariums. These gaps will also inform where future herbarium digitization efforts are needed.

####  Herbarium General Info

**National Tropical Botanical Garden** (NTBG)
A collection of botanical gardens in Hawai'i (and the Kampong in Florida) that have a 96k+ preserved plant specimen collection. List downloaded from NTBG's own herbarium database

**Missouri Botanical Garden** (MO)
A global botanical preservation site that contains over 7.5 million specimens. List downloaded from the Global Biodeversity Information Facility (GBIF).

**New York Botanical Garden** (NYBG)
The largest Herbarium in the Western Hemisphere, it contains over 7.8 million preserved specimens.  List downloaded from GBIF.

###  Cur_Tree_Plot Dataset Info

While answering the broader question about the history of *Curcuma longa* (commonly: Turmeric) as the crop was migrated across the pacific, we must first determine if the variable regions of the *Curcuma* family's chloroplast genome can differentiate *Curcuma* species, and also contain enough variability among *longa* cultivars. As an ancient crop from the Indian subcontinent, *Curcuma* has a plethora of historic mis-identifactions that contribute to an individual cultivar's taxonomic uncertainty. An uncertainty that's included in UH's very own Turmeric germplasm at CARES Waimanalo.

Though a popular modern crop, *Curcuma longa* was already brought to Hawai'i via Polynesian voyagers. Many places claim to have the original 'Olena, yet no genetic research has been done to verify those claims. To uncover the truth, a dive into the genetic material stored in Herbarium museums must be done. But before destructive sampling, we must be sure that the regions we have are informative. While Herbarium storage preserves phenotypic data, it isn't optimized for long-term DNA reclamation, so the fragments will be shorter and degraded. Fortunately, many copies of the Chloroplast plasmid are present in plant cells, so the target regions will be easier to sequence.

This dataset contain the sequencing results of the CARES Waimanalo's *Curcuma* families, as well as the Reference Sequences for *Curcuma longa* (NC_042886.1), and Ginger (CM031528.1) to serve as an outgroup. Assembly, alignment, and tree construction were done in Geneious. Full is from 14mB of Sanger sequencing, and Trimmed is from a subset of 4mB.

Labeling data is from a Master Sample excel sheet, imported as a .csv.

###  Cur_Primer_Table Dataset Info

A list of chloroplast primers we used in generating sequencing data for this project.

##  Primary New Packages

###  [treeio, tidytree, and ggtree](https://yulab-smu.top/treedata-book/)

I love these three so much, they are my bffs, my ride or dies. Gone are the days (last semester) where I manually highlight a printed tree or make a million boxes in google slides to pretty-up my outputs\
\
treeio handles most phylogenetic output files and allows one to add dataframes (with the help of tidytree) to it via the treedata object, which is then just... ready to use with ggtree! \
![Flowchart of all the things it handles.](https://yulab-smu.top/treedata-book/img/treeio-diagram.png) 

Using ggtree, we can use all the normal ggplot2 verbs in conjunction with treedata specific ones to generate beautiful, coherent visualizations.

###  leaflet

Makes an intractable html widget map of earth. Visualizing this data in a static map is insufficient on a webpage.

##  Run the files in this order

1.  Cur_Tree_Plot.qmd
2.  Cur_Herb_Map.qmd
3.  Cur_Primer_Table.qmd

##  Un-automatable steps

There's ways to tie in the GBIF search system into R, but using a shared database's processing power while troubleshooting code is a waste of resources. 
I did my search and downloaded the lists once. I don't expect them to change since I already cut off the dates after the 2000s in my search. \
\
Since the structure of our phylogentic trees will change visually as the dataset changes, they'll each have to have their own geoms tweaked to look good. \
\
Converting ISO-2-Codes for country names into coordinates for the leaflet map turned out to be so convoluted and bloated to do with sf/rnaturalearth that it was much more efficient to import a simple list.

