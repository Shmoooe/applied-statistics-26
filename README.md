# applied-statistics-26
My submission for the Applied Statistics module (Higher Diploma in Science in Data Analytics).

Repositroy contents:
- .gitignore
    - Excludes temporary checkpoints, cache files, and local environment clutter (generated via [gitignore.io](https://www.toptal.com/developers/gitignore)).
- AGENTS.md
    - Instructions and constraints governing AI coding assistant usage for this student assessment.
- README.md
    - Overview of the repository structure, setup instructions, and summary of the analysis.
- problems.ipynb
    - The main Jupyter Notebook containing my solutions, visualisations, and statistical analysis across the assessment problems.


### How to Run the Notebook

1. Clone this repository or download the files locally.
2. Open the project folder in [Visual Studio Code](https://code.visualstudio.com/download) using a recent [Anaconda](https://www.anaconda.com/installation-success?source=installer) Python 3 environment.
3. Ensure the following core Python libraries are installed (included by default in Anaconda):
    - numpy
    - pandas
    - matplotlib / seaborn
    - scipy
    - scikit-learn
4. Open ``problems.ipynb`` and selected **Run All** ro reproduce all ouputs and plots cleanly from top to bottom.

### problems.ipynb

The notebook centres around the classic ``iris dataset`` (loaded via sklearn.datasets.load_iris) and demonstrates key statistical concepts covered in Ian McLoughlin's lectures, with step-by-step markdown explanations and inline comments throughout:

- Problem 1: Exploring Petal Length - Plot histograms for the petal lengths of each iris flower and superimpose a normal distribution on top to discuss whether a normal distribution is an appropriate model for petal length overall and within species.

- Problem 2: Correlation Between Petal Length and Petal Width - Investigate the relationship between petal length and petal width overall and within species. Discuss what the Pearson Correlation Coefficient tells us about the relationship between the two variables.

- Problem 3: Comparing Species Using t-Tests - Investigate whether the three iris species differ in their petal length and petal width. Explain what the results tell you about the differences and discuss whether you can reject or accept the null or alternative hypotheses.

- Problem 4: Comparing the Species Using ANOVA - Investigate the differences in petal length and petal width using one-way analysis of variance (ANOVA). Explain why ANOVA is preferable to t-tests when comparing more than two groups.
