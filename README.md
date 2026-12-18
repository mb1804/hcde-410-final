# Manosphere Communities Toxicity and Real-World Events Analysis

# Project Overview

This project examines the toxicity scores of manosphere forums and subreddits before and after real-world events, including presidential elections, violent attacks, and social movements. 

The research questions for this project:

- How do major real-world events change mean toxicity scores in manosphere communities? 
- How do mean toxicity scores differ between forums and their subreddit counterparts surrounding the events?

# Data

The following datasets will be used for the analysis:

https://doi.org/10.5281/zenodo.4007913
This dataset comes from the paper The Evolution of the Manosphere Across the Web. It contains data from forums and subreddits across different manosphere communities, including all posts and the results for each post after they were run through the Perspective API. With the severe toxicity scores for each post, I want to calculate mean severe toxicity scores and see how they were during real-world events.

License: Creative Commons Attribution 4.0 International

@article{ribeiroevolution2021,
    title={The Evolution of the Manosphere Across the Web},
    author={Ribeiro, Manoel Horta and Blackburn, Jeremy and Bradlyn, Barry and De Cristofaro, Emiliano and Stringhini, Gianluca and Long, Summer and Greenberg, Stephanie and Zannettou, Savvas},
    booktitle = {{Proceedings of the 15th International AAAI Conference on Weblogs and Social Media (ICWSM'21)}},
    year={2021}
}

# Tools

- 7-Zip File Manager to extract files from downloaded zip folders
- Windows PowerShell to convert Reddit dataset files into one CSV file 
- Notepad application used to input code and save as a .py file for Windows PowerShell to read and execute.

# Analysis

The analysis for this project was done in [A7 notebook](A7.ipynb). The [csv_creations notebook](csv_creations.ipynb) contains the code to create the CSV files used for analysis, though the forums CSV files are located in the [data folder](data). The folder does not include the Reddit file because it is too large to upload to GitHub. The code to create the Reddit CSV is also found in the csv_creations notebook. 
