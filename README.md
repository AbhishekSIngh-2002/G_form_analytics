# Topic:

## Employee Feedback Analysis:

# Description:
This project is aimed at analysing employee feedback via Google form to deliver insights through automation and data visualization. The core purpose of this project is to convert raw feedback data into meaningful visualization and AI-generated summaries. By organizing and evaluating responses, this will help management access employee satisfaction, identify key area for improvement and make data-driven decisions.

# Process Overview: 
In this process feedbacks were collected via Google Forms which include basic employee details, followed by a series of rating question (on a scale of 1-5) and an open-ended feedback section.
The rating response are evaluated to determine the distribution of responses for each question and a bar graph is generated to evaluate number of respondents selecting each rating on the scale along with a manual summary and AI generated summary (Generative AI) to provide summary of key pattern and insights from rating.
For textual feedback we apply afinn (Python library) for sentimental analysis, which classifies each comment as positive, negative and neutral. These sentiments are visualized using donut chart to display their proportion. Additionally, an AI generated summary is used to highlight the sentiment present in feedback. 
Moreover, a date filter is provided to select a specific date range, for analysing feedback collected within a chosen period.
All the charts and summaries are combined into a comprehensive report which can be exported as PDF for easy review and sharing.

# Technology:
This project uses Python libraries to perform data analysis and visualization. Google form serves as a method for data collection. Python is the core language for data processing, with Pandas handling data manipulation. Matplotlib (graphical library) is used to generate bar chart for rating analysis and donut chart for sentimental analysis. The Afinn library is used to classify sentiment of textual feedback, and Gemini, Google’s Generative AI, is used to provide us with summaries for both rating and sentimental distribution. 
These technologies provide a complete end-to-end solution for feedback analysis.

# Project Flow

## Collect Google Form Responses
### The dataset includes:<br>
Basic user information<br>
Multiple rating columns (1–5 scale)<br>
A feedback text column<br>

## For each rating question :
Average score<br>
Distribution of responses<br>
Generate a combined bar chart for easier comparison<br>

## Sentiment Analysis (AFINN)
Use the AFINN lexicon to generate a sentiment score<br>

## Categorize feedback into:<br>
Positive<br>
Neutral<br>
Negative<br>

## Summary Generation
Executive Summary → Data-driven insights<br>
Gemini Summary → Natural-language AI summary<br>

## Consolidation
Consolidate both the result , i.e, bar graph along with executive and gemini summary and sentimental analysis with donut chart showing percentage of positive , negative and neutral responses along with gemini generated summary. 

# Tech Stack & Libraries
Python<br>
Pandas – data processing<br>
Matplotlib / Seaborn – visualizations<br>
AFINN – sentiment scoring<br>
Gemini API – AI-based summarization<br>
Jupyter Notebook or .py scripts<br>
