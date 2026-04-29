### **Motivation**

We picked _Lost_ because it contains many recurring characters, multiple story arcs, and relationships across 6 seasons.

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

### **Visualization Components**
#### Overall Character Importance/Lines Spoken
This visualization shows a bar chart of the number of lines spoken by the main characters.  It can be sorted by individual season or the whole show, and allows the user to see which characters speak the most and have higher impact on the plot.  By hovering over the bars, the user can also see the specific number of lines spoken by that character, as well as the number of episodes they appear in.
<img width="1484" height="1098" alt="image" src="https://github.com/user-attachments/assets/05b907cc-912f-47e1-b83c-d11b18114386" />



#### Timeline of Character Lines
This component shows which characters appear in scenes together over the course of the entire show.  The data can be sorted by season, then further divided into first half/second half or by individual episode.  The chart will read a flat line for a character that is not in a scene at a given time, then it will spike/move to another character's line when they appear together, which approximates showing who is with who for the duration of the show.
<img width="1499" height="1141" alt="image" src="https://github.com/user-attachments/assets/726bd333-7a23-4452-8347-9c8c1156b732" />

#### Individual Character Language
This section provides more insight into what each characters says commonly.  The data can be sorted by a selected character, then by either the whole show or an individual season.  There is a little info on who the character is as well as some qualities about them, and then there are some visualizations.  There are bar charts showing commonly used words or phrases (roughly), and a word cloud that shows the most used words visually, with the biggest words being the most frequent.
<img width="1241" height="1215" alt="image" src="https://github.com/user-attachments/assets/7bc440b4-8ee6-4407-b365-30c20317384f" />

#### Word Frequency Search
The last section allows the user to search for specific words and see how often that word is said in the dialogue of the show, who says it, and when it gets said.  This allows the user to go into more depth for specific words to see them side by side, which can't quite be accomplished with the other components.
<img width="1664" height="1028" alt="image" src="https://github.com/user-attachments/assets/92f44a0e-7c69-4753-82a6-ea6bb2a305aa" />




### **Design Sketches**

<img width="619" height="463" alt="image" src="https://github.com/user-attachments/assets/fd9a60e7-a42e-4c3b-9920-40377ba3f17c" />
<img width="673" height="382" alt="image" src="https://github.com/user-attachments/assets/3ed1270f-7757-4b3b-9fe6-db5a1cdb7362" />
<img width="968" height="526" alt="image" src="https://github.com/user-attachments/assets/5d4b70cb-c2bb-4132-9b3d-147c2de1a81f" />

### **Discoveries**

Given the size of the dataset and the length of Lost, I have to make a few assumptions. I haven’t seen the show myself, though I’m aware that the timeline includes many flashbacks. Because of that, everything here is based strictly on observable data patterns rather than narrative knowledge. If any long‑time fans notice inaccuracies, I hope they’ll forgive the limitations of a data‑only perspective.

From the timeline view, we can reasonably infer that Jack is the primary main character. He consistently has the highest number of spoken lines across most seasons, which is reflected by his position near the top of the timeline. This conclusion is also supported by the other visualizations in the project.

Using the same logic, the core cast appears to include Jack, Sawyer, Locke, Kate, Hurley, Sayid, and Charlie, among a few others. We can also see that many characters only appear a handful of times, which may indicate flashback‑only roles or early exits from the show — characters like Ray or Cindy fit this pattern. The character David, for example, interacts with others only a few times, and those interactions are spread across seasons, reinforcing the idea of flashback‑based appearances.

Looking at the Character Language Explorer, we can start to infer relationships based on how often characters say each other’s names. For example, Jack says “Kate” 162 times, suggesting a close connection. Kate reinforces this pattern by saying “Jack” 235 times. Another clear example is Charlie and Claire, whose names appear frequently in each other’s dialogue, implying a strong relationship. While we could dig into common phrases to speculate further, name‑frequency alone already gives us a compelling surface‑level view of character dynamics.

Overall, these conclusions should be taken with a grain of salt. Without having seen the show, I can’t verify the narrative context behind these patterns. The tool is excellent for identifying surface‑level trends and making data‑driven assumptions, but deeper thematic or emotional insights would require additional context that isn’t easily captured without watching Lost.

### **Process**

#### Libraries

- D3.js (v7): Core visualization library for all interactive charts (character importance bar chart, act timeline, text explorer bars/word cloud, and word-frequency search views).
- Python preprocessing stack:
  - `requests `for transcript scraping
  - `pandas `for dataset merging

#### Structure

```
Viz-Project-3/
├─ index.html                       # Main interactive visualization app
├─ about.html                       # Project/show context page
├─ style.css                        # Global styling + responsive layout
├─ script.js                        # Main app logic (all D3 views/interactions)
├─ data/
│  ├─ master_all_seasons.csv        # Line-level dialogue dataset
│  ├─ act_character_dataset.csv     # Act-level co-appearance dataset
│  └─ transcript-s*e*.csv           # Per-episode transcript extracts
├─ character info/
│  └─ *.json                        # Character metadata files
├─ img/
│  ├─ character/*.webp
│  └─ other/*                       # Header/icon assets
└─ scripts/
   ├─ collectScript.py              # Fetches transcript content for a single page (sections/acts) from the Lostpedia API and extracts paragraph text
   ├─ collectAllPages.py            # Collects the full season/episode transcript page list and URLs from Portal:Transcripts
   ├─ filterTranscripts.py          # Parses dialogue lines (Character: sentence), cleans noise, and writes per-episode transcript-sXeYY.csv files
   ├─ combineToMasterData.py        # Merges all transcript-s*e*.csv files into master_all_seasons.csv
   ├─ buildActCharacterDataset.py   # Builds act-level character co-appearance data and outputs act_character_dataset.csv
   └─ pythonBuildChecker.py         # Validates Python dependencies and required data files; can trigger preprocessing scripts to rebuild missing outputs

```

#### How to Access & Run

- Direct Access: Open [this page](https://crazyracketsmash.github.io/Viz-Project-3/index.html)
- Local Execution:
  1. Clone the repo from [Github](https://github.com/CrazyRacketSmash/Viz-Project-3)
  2. Execute `python scripts/pythonBuildChecker.py` for preparing data. Expected prepared files:
     - data/master_all_seasons.csv
     - data/act_character_dataset.csv
     - per-episode files like data/transcript-s1e01.csv
  3. Run it with any local server

### **Demo Video**
[Demo Video](https://drive.google.com/file/d/1zS_e3rl_K7DpydnSrt7X8A3RHEnfptR_/view?usp=sharing)


### **Who did what?**

#### Dylan

Throughout this project, I was responsible for a variety of tasks across both development and data preparation. One of my main contributions was the creation of the timeline view, including its overall style, layout, and the full set of dropdown controls that allow users to explore the data interactively.

I also wrote a Python script that scraped the wiki and generated a dataset identifying which characters appear in each episode and which acts they participate in. Alongside that, I built an additional Python script that checked whether the user had all required libraries installed and automatically generated the dataset if it wasn’t already present. This script has since become redundant as we work on a server‑side solution for dataset generation.

In collaboration with GitHub Copilot, I helped build the base website that integrates all of our visualizations into a single, cohesive environment. Finally, I spent time fixing various small bugs in charts and components to ensure everything worked smoothly.

#### Sam

My primary contribution to the project was the Character Language Explorer feature, which allows the user to view individual character language in the for of bar charts and a word cloud.  I had the script clear out stop words so that the words collected in the visualization were more substantial and important.  

I also contributed to the documentation (which is fairly evenly split between the four of us) and recorded the demo video.

#### Yu Jou

I contributed to both the data pipeline and interactive feature development of this project.

On the preprocessing side, I set up the initial transcript data pipeline, including script collection and filtering utilities, plus repository setup updates. This established the base workflow for generating clean episode-level data files used by the visualizations.

On the visualization side, I implemented the word-search module with interactive visual outputs, including a line chart (mentions over episodes) and a bar chart (top speakers for the searched term).

#### Huy

I was contributing to the development of level 1 which is Character Importance Analysis where I: 
* Built the interactive bar chart visualization showing character line counts
* implemented season filtering to compare all seasons versus selected seasons
* Added tooltip interactions displaying character names, number of spoken lines, and episode appearances.

I also helped improved level 4 hover usability, making tooltip interactions easier and more responsive during word-search exploration.

