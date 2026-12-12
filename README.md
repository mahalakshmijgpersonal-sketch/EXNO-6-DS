# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
 Include the necessary coding and corresponding screenshots
```
# Step 1: Import necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
# Set visualization style
sns.set(style="whitegrid")
plt.rcParams['figure.figsize'] = (10, 6)
# Step 2: Load the Titanic dataset
df = pd.read_csv("https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv")
print("Dataset Loaded Successfully!\n")
print(df.head())
```
<img width="506" height="240" alt="image" src="https://github.com/user-attachments/assets/b9fcf637-af25-4c34-b050-3eab4f7ad2e5" />

```

# Step 3: Visualize missing values using a heatmap
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()
```

<img width="658" height="489" alt="image" src="https://github.com/user-attachments/assets/13e0e559-48a8-4302-a488-ddc0cca1157a" />

```

# Step 4: Countplot - Number of passengers by gender
sns.countplot(x='sex', data=df, palette='Set2')
plt.title("Count of Passengers by Gender")
plt.xlabel("Sex")
plt.ylabel("Count")
plt.show()
```

<img width="650" height="415" alt="image" src="https://github.com/user-attachments/assets/bc915de6-bf54-4279-b94b-c9e5ad22d088" />

```
# Step 5: Countplot - Survival status by passenger class
sns.countplot(x='survived', hue='pclass', data=df, palette='Set1')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title='Pclass')
plt.show()
```

<img width="674" height="417" alt="image" src="https://github.com/user-attachments/assets/ecc2c504-6de8-4dd2-b9e1-e874cebac367" />

```

# Step 6: Histogram - Distribution of passenger ages
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()
```

<img width="679" height="424" alt="image" src="https://github.com/user-attachments/assets/7757cf4c-78f2-44b0-8e76-e2452f7b67ff" />

```
# Step 7: Boxplot - Age vs Passenger Class
sns.boxplot(x='pclass', y='age', data=df, palette='pastel')
plt.title("Age Distribution Across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()
```
<img width="997" height="643" alt="image" src="https://github.com/user-attachments/assets/24669620-f7a4-4208-9a55-611c33782773" />

```
#Step 8: Pairplot - Relationships among numerical features
sns.pairplot(df[['age', 'fare', 'pclass', 'survived']], hue='survived', palette='coolwarm') plt.suptitle("Pairwise Relationships", y=1.02) plt.show()
```

<img width="690" height="608" alt="image" src="https://github.com/user-attachments/assets/ae09f6cd-f7ff-43f6-a8c5-85dd157f6475" />

```
# Step 9: Correlation heatmap
corr = df.corr()
sns.heatmap(corr, annot=True, cmap='Blues', linewidths=0.5)
plt.title("Correlation Matrix Heatmap")
plt.show()
```
<img width="683" height="517" alt="image" src="https://github.com/user-attachments/assets/c61cdeba-360a-4501-9907-380e75d403ba" />












 **RESULT:**

Thus, the data visualization using the Seaborn library was successfully implemented and the graphical representations were displayed.
