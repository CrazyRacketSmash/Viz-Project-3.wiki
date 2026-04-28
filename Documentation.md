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


### **Data**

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

Given the size of the dataset and the length of Lost, I have to make a few assumptions. I haven’t seen the show myself, though I’m aware that the timeline includes many flashbacks. Because of that, everything here is based strictly on observable data patterns rather than narrative knowledge. If any long‑time fans notice inaccuracies, I hope they’ll forgive the limitations of a data‑only perspective.

From the timeline view, we can reasonably infer that Jack is the primary main character. He consistently has the highest number of spoken lines across most seasons, which is reflected by his position near the top of the timeline. This conclusion is also supported by the other visualizations in the project.

Using the same logic, the core cast appears to include Jack, Sawyer, Locke, Kate, Hurley, Sayid, and Charlie, among a few others. We can also see that many characters only appear a handful of times, which may indicate flashback‑only roles or early exits from the show — characters like Ray or Cindy fit this pattern. The character David, for example, interacts with others only a few times, and those interactions are spread across seasons, reinforcing the idea of flashback‑based appearances.

Looking at the Character Language Explorer, we can start to infer relationships based on how often characters say each other’s names. For example, Jack says “Kate” 162 times, suggesting a close connection. Kate reinforces this pattern by saying “Jack” 235 times. Another clear example is Charlie and Claire, whose names appear frequently in each other’s dialogue, implying a strong relationship. While we could dig into common phrases to speculate further, name‑frequency alone already gives us a compelling surface‑level view of character dynamics.

Overall, these conclusions should be taken with a grain of salt. Without having seen the show, I can’t verify the narrative context behind these patterns. The tool is excellent for identifying surface‑level trends and making data‑driven assumptions, but deeper thematic or emotional insights would require additional context that isn’t easily captured without watching Lost.

### **Process - Yuru**



### **Demo Video - Sam**



### **Who did what?**

#### Dylan:

Throughout this project, I was responsible for a variety of tasks across both development and data preparation. One of my main contributions was the creation of the timeline view, including its overall style, layout, and the full set of dropdown controls that allow users to explore the data interactively.

I also wrote a Python script that scraped the wiki and generated a dataset identifying which characters appear in each episode and which acts they participate in. Alongside that, I built an additional Python script that checked whether the user had all required libraries installed and automatically generated the dataset if it wasn’t already present. This script has since become redundant as we work on a server‑side solution for dataset generation.

In collaboration with GitHub Copilot, I helped build the base website that integrates all of our visualizations into a single, cohesive environment. Finally, I spent time fixing various small bugs in charts and components to ensure everything worked smoothly.
