# **Pandas Interview Questions and Answers for Python**

Below are important **Pandas interview questions and answers**, starting from basic concepts and moving towards intermediate and advanced topics. I've included simple explanations and Python code examples to help you prepare for Python/Data Science/AI Engineer interviews.

## **1. Basic Pandas Interview Questions**

### **1. What is Pandas?**

Pandas is a Python library used for data manipulation, data cleaning, and data analysis. It provides two main data structures: Series and DataFrame.

### **2. What are the main data structures in Pandas?**

There are two main data structures:

1. **Series:** A one-dimensional labeled array.
2. **DataFrame:** A two-dimensional tabular data structure containing rows and columns.


```python
import pandas as pd

# Series
s = pd.Series([10, 20, 30])
# DataFrame
df = pd.DataFrame({"Name": ["John", "Ram", "Sam"], "Age": [25, 30, 35]})
print(s)
print(df)
```

### **3. How do you create a DataFrame?**

We can create a DataFrame using a dictionary, list, or other data structures.


```python
import pandas as pd

data = {
    "Name": ["Ram", "Sam", "John"],
    "Age": [25, 30, 28],
    "Salary": [30000, 40000, 35000],
}
df = pd.DataFrame(data)
print(df)
```

### **4. How do you read a CSV file?**

We use `pd.read_csv()` to read CSV files.


```python
df = pd.read_csv("employees.csv")
print(df)
```

### **5. How do you display the first and last five rows?**

- `head()` displays the first five rows.
- `tail()` displays the last five rows.


```python
df.head()
df.tail()
```

We can also specify the number of rows:


```python
df.head(10)
df.tail(3)
```

### **6. How do you check the number of rows and columns?**


```python
print(df.shape)
```

It returns a tuple containing `(rows, columns)`.

### **7. How do you get column names?**


```python
print(df.columns)
```

### **8. How do you get information about a DataFrame?**

We use `info()` to get column names, data types, non-null counts, and memory usage.


```python
df.info()
```

### **9. How do you get statistical information?**

We use `describe()` to get statistical information such as count, mean, standard deviation, minimum, and maximum.


```python
df.describe()
```

### **10. How do you check the data types of columns?**


```python
print(df.dtypes)
```

## **2. Data Selection and Filtering Questions**

### **11. How do you select a single column?**


```python
df["Name"]
```

### **12. How do you select multiple columns?**


```python
df[["Name", "Salary"]]
```

### **13. What is the difference between**`loc`**and**`iloc`**?**

- `loc` selects rows and columns using labels.
- `iloc` selects rows and columns using integer positions.


```python
# Using loc
df.loc[0, "Name"]
# Using iloc
df.iloc[0, 0]
```

### **14. How do you filter rows based on a condition?**


```python
result = df[df["Age"] > 25]
print(result)
```

### **15. How do you filter multiple conditions?**

We can use `&` for AND and `|` for OR.


```python
result = df[(df["Age"] > 25) & (df["Salary"] > 30000)]
print(result)
```

### **16. How do you filter records using**`isin()`**?**

`isin()` checks whether values exist in a given list.


```python
result = df[df["Name"].isin(["Ram", "John"])]
print(result)
```

### **17. How do you sort a DataFrame?**

We use `sort_values()`.


```python
# Ascending order
df.sort_values(by="Salary")
# Descending order
df.sort_values(by="Salary", ascending=False)
```

### **18. How do you sort by multiple columns?**


```python
df.sort_values(by=["Age", "Salary"], ascending=[True, False])
```

## **3. Data Cleaning Interview Questions**

### **19. How do you identify missing values?**

We use `isnull()` or `isna()`.


```python
df.isnull()
```

To count missing values in each column:


```python
df.isnull().sum()
```

### **20. How do you remove missing values?**

We use `dropna()`.


```python
# Remove rows containing missing values
df.dropna()
# Remove columns containing missing values
df.dropna(axis=1)
```

### **21. How do you replace missing values?**

We use `fillna()`.


```python
# Replace missing values with zero
df["Salary"] = df["Salary"].fillna(0)
# Replace missing values with mean
df["Age"] = df["Age"].fillna(df["Age"].mean())
```

### **22. How do you remove duplicate records?**

We use `drop_duplicates()`.


```python
df.drop_duplicates()
```

To remove duplicates based on a specific column:


```python
df.drop_duplicates(subset=["Name"])
```

### **23. How do you rename columns?**

We use `rename()`.


```python
df.rename(columns={"Name": "Employee_Name", "Salary": "Employee_Salary"}, inplace=True)
```

### **24. How do you change a column's data type?**

We use `astype()`.


```python
df["Age"] = df["Age"].astype(int)
```

### **25. How do you replace specific values?**

We use `replace()`.


```python
df["Name"] = df["Name"].replace("Ram", "Ramesh")
```

## **4. Grouping and Aggregation Questions**

### **26. What is**`groupby()`**in Pandas?**

`groupby()` is used to group records based on one or more columns and perform aggregate operations such as sum, mean, count, minimum, and maximum.


```python
result = df.groupby("Department")["Salary"].mean()
print(result)
```

### **27. How do you calculate the sum of salary department-wise?**


```python
result = df.groupby("Department")["Salary"].sum()
print(result)
```

### **28. How do you perform multiple aggregation operations?**

We use `agg()`.


```python
result = df.groupby("Department")["Salary"].agg(["sum", "mean", "max", "min", "count"])
print(result)
```

### **29. What is the difference between**`count()`**and**`size()`**?**

- `count()` counts non-null values in each column.
- `size()` counts the total number of rows in each group, including rows with missing values.


```python
df.groupby("Department").count()
df.groupby("Department").size()
```

### **30. How do you find the maximum salary department-wise?**


```python
result = df.groupby("Department")["Salary"].max()
print(result)
```

## **5. Merge, Join and Concatenation Questions**

### **31. What is the difference between merge and concat?**

- `merge()` combines DataFrames based on common columns or indexes.
- `concat()` combines DataFrames along rows or columns.

### **32. How do you merge two DataFrames?**

We use `merge()`.


```python
df1 = pd.DataFrame({    "ID": [1, 2, 3],    "Name": ["Ram", "Sam", "John"]})df2 = pd.DataFrame({    "ID": [1, 2, 3],    "Salary": [30000, 40000, 50000]})
result = pd.merge(df1, df2, on="ID")
print(result)
```

### **33. What are the different types of joins in Pandas?**

There are four commonly used merge types:

1. Inner Join – Returns matching records from both DataFrames.
2. Left Join – Returns all records from the left DataFrame and matching records from the right.
3. Right Join – Returns all records from the right DataFrame and matching records from the left.
4. Outer Join – Returns all records from both DataFrames.


```python
pd.merge(df1, df2, on="ID", how="inner")
pd.merge(df1, df2, on="ID", how="left")
pd.merge(df1, df2, on="ID", how="right")
pd.merge(df1, df2, on="ID", how="outer")
```

### **34. How do you concatenate two DataFrames?**


```python
result = pd.concat([df1, df2], axis=0)
print(result)
```

- `axis=0`: Combine rows.
- `axis=1`: Combine columns.

## **6. Important Advanced Pandas Questions**

### **35. What is the difference between**`apply()`**and**`map()`**?**

- `apply()` applies a function along a DataFrame axis or to Series elements.
- `map()` applies a function or mapping to individual Series elements.


```python
# Using map
df["Name"] = df["Name"].map(str.upper)
# Using apply
df["Salary"] = df["Salary"].apply(lambda x: x * 2)
```

### **36. What is**`applymap()`**?**

`applymap()` was used to apply a function element-wise to an entire DataFrame. It was deprecated in Pandas 2.1. Use `DataFrame.map()` instead.


```python
df = df.map(lambda x: x * 2 if isinstance(x, (int, float)) else x)
```

### **37. What is**`value_counts()`**?**

It returns the frequency of each unique value in a Series.


```python
df["Department"].value_counts()
```

### **38. What is**`unique()`**and**`nunique()`**?**

- `unique()` returns unique values.
- `nunique()` returns the number of unique values.


```python
df["Department"].unique()df["Department"].nunique()
```

### **39. How do you create a new column?**


```python
df["Bonus"] = df["Salary"] * 0.10
```

### **40. How do you delete a column?**


```python
df.drop(columns=["Bonus"], inplace=True)
```

### **41. How do you reset the DataFrame index?**


```python
df.reset_index(drop=True, inplace=True)
```

### **42. How do you convert a column into datetime?**


```python
df["Date"] = pd.to_datetime(df["Date"])
```

### **43. How do you export a DataFrame into a CSV file?**


```python
df.to_csv("output.csv", index=False)
```

### **44. What is**`pivot_table()`**?**

`pivot_table()` summarizes data by grouping rows and columns and applying aggregation functions.


```python
result = pd.pivot_table(    df,    value
s="Salary",    index="Department",    aggfunc="mean")
print(result)
```

### **45. What is the difference between**`pivot()`**and**`pivot_table()`**?**

- `pivot()` reshapes data but does not aggregate duplicate index-column combinations.
- `pivot_table()` can aggregate duplicate combinations using functions like sum, mean, and count.

# **7. Pandas Practical Coding Interview Programs**

These are especially important for Python developer and AI engineer interviews.

Assume the following DataFrame:


```python
import pandas as pd

df = pd.DataFrame(
    {
        "Name": ["Ram", "Sam", "John", "Ram", "David"],
        "Age": [25, 30, 35, 25, 28],
        "Department": ["IT", "HR", "IT", "HR", "IT"],
        "Salary": [30000, 40000, 50000, 35000, 45000],
    }
)
```

### **46. Find employees whose salary is greater than 35000.**


```python
result = df[df["Salary"] > 35000]
print(result)
```

### **47. Find the highest salary.**


```python
print(df["Salary"].max())
```

### **48. Find the second-highest salary.**


```python
result = df["Salary"].nlargest(2).iloc[-1]
print(result)
```

For distinct salary values:


```python
result = df["Salary"].drop_duplicates().nlargest(2).iloc[-1]
print(result)
```

### **49. Find the employee with the highest salary.**


```python
result = df.loc[df["Salary"].idxmax()]
print(result)
```

### **50. Find the average salary department-wise.**


```python
result = df.groupby("Department")["Salary"].mean()
print(result)
```

### **51. Find duplicate employee names.**


```python
result = df[df.duplicated(subset=["Name"], keep=False)]
print(result)
```

### **52. Count employees in each department.**


```python
result = df["Department"].value_counts()
print(result)
```

### **53. Find employees whose age is between 25 and 30.**


```python
result = df[df["Age"].between(25, 30)]
print(result)
```

### **54. Increase every employee's salary by 10%.**


```python
df["Salary"] = df["Salary"] * 1.10
print(df)
```

### **55. Find the top two highest-paid employees in each department.**


```python
result = df.sort_values("Salary", ascending=False).groupby("Department").head(2)
print(result)
```

# **8. Important Pandas Methods – Quick Revision**

| Method              | Purpose                  |
| ------------------- | ------------------------ |
| `head()`            | First rows               |
| `tail()`            | Last rows                |
| `info()`            | DataFrame information    |
| `describe()`        | Statistical summary      |
| `shape`             | Rows and columns         |
| `loc[]`             | Label-based selection    |
| `iloc[]`            | Position-based selection |
| `drop()`            | Remove rows or columns   |
| `dropna()`          | Remove missing values    |
| `fillna()`          | Replace missing values   |
| `duplicated()`      | Identify duplicates      |
| `drop_duplicates()` | Remove duplicates        |
| `groupby()`         | Group records            |
| `agg()`             | Multiple aggregations    |
| `merge()`           | Merge DataFrames         |
| `concat()`          | Combine DataFrames       |
| `sort_values()`     | Sort records             |
| `value_counts()`    | Count frequencies        |
| `apply()`           | Apply functions          |
| `pivot_table()`     | Summarize data           |

## **9. Practice Questions – Try Yourself**

These 10 questions will help you prepare for practical coding rounds.

**Your Pandas practice**

0/10 answers revealed

**1. Find the employee with the second-highest salary.**

Show answer

**2. Find employees whose salary is greater than the department average.**

Show answer

**3. Find duplicate records based on Name and Department.**

Show answer

**4. Replace all missing salary values with the average salary.**

Show answer

**5. Find the department having the highest average salary.**

Show answer

**6. Find the top three salaries in each department.**

Show answer

**7. Combine two DataFrames using an outer join.**

Show answer

**8. Count unique employees in each department.**

Show answer

**9. Find rows where salary is between 30,000 and 50,000.**

Show answer

**10. Calculate cumulative salary department-wise.**

Show answer

## **My recommendation for interview preparation**

Study Pandas in this order:

1. Series and DataFrame basics.
2. Data selection using `loc` and `iloc`.
3. Filtering and sorting.
4. Missing values and duplicate handling.
5. `groupby()` and aggregation.
6. `merge()`, `join()`, and `concat()`.
7. `apply()`, `map()`, and `transform()`.
8. Practical coding problems.

For AI Engineer interviews, pay special attention to data cleaning, filtering, grouping, handling missing values, and processing large datasets because these are useful when preparing data for machine learning and RAG pipelines.

**Next step:** I can help you practice Pandas coding programs one by one, just like we practiced Python list interview programs.