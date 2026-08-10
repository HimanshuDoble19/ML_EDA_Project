# ML_EDA_Project

EDA Process

The project follows these major EDA steps:

1. Data Collection

Load the Titanic dataset using Pandas.

import pandas as pd

df = pd.read_csv("titanic.csv")
2. Understanding the Dataset

Basic dataset inspection is performed using:

df.head()
df.tail()
df.shape
df.info()
df.describe()
df.columns
3. Data Cleaning

The dataset is checked for:

Missing values
Duplicate records
Incorrect data types
Unnecessary columns
Outliers

Example:

df.isnull().sum()
df.duplicated().sum()
4. Univariate Analysis

Univariate analysis examines individual variables.

Common plots used:

Histogram
Count Plot
Box Plot
Pie Chart

Examples:

import seaborn as sns
import matplotlib.pyplot as plt

sns.countplot(x="Survived", data=df)
plt.show()
sns.histplot(df["Age"], kde=True)
plt.show()
5. Bivariate Analysis

Bivariate analysis studies the relationship between two variables.

Examples:

Sex vs Survived
Pclass vs Survived
Age vs Survived
Fare vs Survived

Example:

sns.countplot(x="Sex", hue="Survived", data=df)
plt.show()
