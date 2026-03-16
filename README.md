# Netflix Content Data Analysis

## Project Overview
This project performs **Exploratory Data Analysis (EDA)** on the Netflix Movies and TV Shows dataset to uncover insights about content distribution, genre trends, and production patterns.

The objective of this project is to analyze how Netflix content is distributed across **countries, genres, release years, and content types (Movies vs TV Shows)** and generate meaningful insights through data visualization.

This project follows a **real-world data analyst workflow**, including data cleaning, transformation, exploratory analysis, and visualization.

---

## Business Problem

Streaming platforms like Netflix manage thousands of titles globally. Understanding **content distribution and production trends** helps companies make better decisions about:

- What type of content to produce
- Which countries produce the most content
- Which genres are most popular
- How content production has evolved over time

This project analyzes Netflix data to answer these questions using Python.

---

## Dataset

**Dataset:** Netflix Movies and TV Shows Dataset  
**Source:** Kaggle  

The dataset includes the following information:

- Title
- Content Type (Movie / TV Show)
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre

---

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Collection
The dataset was downloaded from Kaggle and loaded using Pandas.

### 2. Data Cleaning
The following preprocessing steps were performed:

- Handling missing values
- Formatting date columns
- Cleaning categorical values
- Removing inconsistencies

### 3. Exploratory Data Analysis (EDA)

Key analysis performed:

- Distribution of Movies vs TV Shows
- Top content producing countries
- Most popular genres
- Content growth by year
- Content rating distribution

### 4. Data Visualization

Several visualizations were created using **Matplotlib and Seaborn** to understand trends in the dataset.

Examples include:

- Bar charts
- Count plots
- Trend line graphs

---

## Key Insights

Some major insights discovered during the analysis:

- Movies dominate Netflix compared to TV Shows.
- The **United States produces the highest number of titles**.
- **Drama and International Movies are among the most common genres**.
- Netflix experienced a **significant increase in content production after 2015**.

---

## Project Structure

```
netflix-data-analysis
│
├── data
│   └── netflix_titles.csv
│
├── notebooks
│   └── netflix_analysis.ipynb
│
├── images
│
└── README.md
```

---

## How to Run This Project

### Clone the repository

```
git clone https://github.com/Sanmaya2503/netflix-data-analysis.git
```

### Install dependencies

```
pip install pandas numpy matplotlib seaborn
```

### Run the notebook

Open the notebook:

```
netflix_analysis.ipynb
```

using **Jupyter Notebook or VS Code**.

---

## Sample Visualizations

This project includes visualizations such as:

- Movies vs TV Shows distribution
- Top countries producing Netflix content
- Genre distribution
- Content growth over time

Screenshots of visualizations can be added in the `images` folder.

---

## Future Improvements

Possible extensions for this project include:

- Building an interactive dashboard using **Power BI or Tableau**
- Performing deeper genre-based analysis
- Applying machine learning to predict content trends

---

## Author

**Sanmaya Pandua**

GitHub: https://github.com/Sanmaya2503
LinkedIn: https://www.linkedin.com/in/sanmaya-pandua-453bbb32a


---

## License

This project is created for **educational and portfolio purposes**.