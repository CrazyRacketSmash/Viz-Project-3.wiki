### **Motivation**

We picked _Lost _because it contains many recurring characters, multiple story arcs, and relationships across 6 seasons.

This applciation was created to help users explore _Lost_ through interactive visualizations built from episode transcripts. Instead of manually reading scripts, users can quickly discover:

* Which characters speak the most
* Which characters appear most frequently
* What words become important over time
* How dialogue trends evolve throughout the series

### **About the Show**

Lost was streamed on ABC from 2004 to 2010 and ran for 6 seasons with 121 episodes. The story follows survivors of Oceanic Flight 815 after their plane crashes on a mysterious island filled with secrets, danger, and supernatural events.

Major characters include:
* Jack Shephard
* Kate Austen
* James “Sawyer” Ford
* John Locke
* Hugo “Hurley” Reyes
* Sayid Jarrah
* Sun and Jin Kwon
* Benjamin Linus
* Desmond Hume

The show combines mystery, drama, science fiction, survival, and adventure.


### **Data - Leo**

The dataset was created using publicly available transcript pages from fan transcript archives and wiki sources for Lost.

[Lost transcript pages](https://lostpedia.fandom.com/wiki/Portal:Transcripts)

Each transcript was processed into CSV files, one per episode.

Example:

season,episode,character,sentence

1,1,JACK,We have to go back.

1,1,KATE,What happened?

1,1,LOCKE,Don't tell me what I can't do.

All episode files were merged into one master dataset.

We used Python scripts to preprocess the raw transcript data through the following steps:

* Extracted speaker names and dialogue lines from HTML transcript pages
* Standardized character names
* Removed malformed rows and duplicates
* Added season and episode metadata
* Combined all episode CSV files into one master file
* Generated additional datasets for network interactions and word analysis

Processing scripts used examples:
- collectScript.py
- Combine_csv.py
- buildActCharacterDataset.py

### **Visualization Components - Sam**



### **Design Sketches - Leo**



### **Discoveries - Dylan**



### **Process - Yuru**



### **Demo Video - Sam**



### **Who did what?**