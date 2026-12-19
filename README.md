# customer-segmentation-rfm-analysis

## Goal of the Project
 The purpose of this project is to conduct a Customer Segmentation Analysis for an Automobile bike Company. using an RFM (Recency, Frequency, Monetary) Model. RFM analysis groups customers based on their historical purchase behavior into 11 distinct segments to identify high-value targets and strategies to grow revenue.


## Notebooks

If GitHub fails to render the Jupyter Notebooks, you can view them via nbviewer:

- [`DQA and Data Cleaning Customer Address.ipynb`](notebooks/DQA%20and%20Data%20Cleaning%20Customer%20Address.ipynb)
- [`DQA and Data Cleaning NewCustomerList.ipynb`](notebooks/DQA%20and%20Data%20Cleaning%20NewCustomerList.ipynb)
- [`DQA_and_Data_Cleaning_CustomerDemographic.ipynb`](notebooks/DQA_and_Data_Cleaning_CustomerDemographic.ipynb)
- [`DQA_and_Data_Cleaning_Transactions.ipynb`](notebooks/DQA_and_Data_Cleaning_Transactions.ipynb)
- [`Exploratory_Data_Analysis_.ipynb`](notebooks/Exploratory_Data_Analysis_.ipynb)
- [`RFM_analysis.ipynb`](notebooks/RFM_analysis.ipynb)

## Analysis Approach

### 1. Data Quality Assessment and Data Cleaning

Before exploratory analysis and modeling, each dataset was assessed for missing values, data type mismatches, formatting inconsistencies, outliers, and duplicates.
In the data cleaning step the data quality of the following datasets were first assesed. After a data quality assessment the following data quality issues was observed and the necessary process to mitigate the issue was followed :
- <b>CustomerDemographics.xlsx</b> :
  
  - 1 Irrelevent column was present and such columns were dropped from the dataset.
  - There were 5 columns were Missing values were present. For such columns based on the volumne of the missing values either the records were dropped or appropiate values were imputed at places of missing values
  - For gender column there was no standardisation of data. Based on the values available the column data was standardised to remove data inconsistency.
  - The Date of Birth column was transformed to create a new feature column 'Age' and 'Age Group' to check for discripency of age distribution. An <b>outlier</b> was observed and the record was removed.
  - Checked whether there are duplicate records present in the dataset. In this dataset there were no duplicate records.
- <b>NewCustomerList.xlsx</b> :
  - 5 Irrelevent column was present and such columns were dropped from the dataset.
  - There were 4 columns were Missing values were present. For such columns based on the volumne of the missing values either the records were dropped or appropiate values were imputed at places of missing values
  - The Date of Birth column was transformed to create a new feature column 'Age' and 'Age Group' to check for discripency of age distribution.
  - There was no data inconsistency.
  - Checked whether there are duplicate records present in the dataset. In this dataset there were no duplicate records.
- **Transaction_data.xlsx**:
  - The `product_first_sold_date` column was not in datetime format; its data type was converted from `int64` to `datetime`.
  - Missing values were identified in 7 columns; based on the volume of missing data, records were either dropped or imputed with appropriate values.
  - A new `Profit` column (the difference between `list_price` and `standard_cost`) was created, filtering the dataset to include **only approved orders** (`order_status == 'Approved'`).
  - Verified that there were no data inconsistencies and checked for duplicate records (none found).
  - A new feature column 'Profit' was created which is basically the difference between list price and standard price.
  - There was no data inconsistency.
  - Checked whether there are duplicate records present in the dataset. In this dataset there were no duplicate records.
- <b>CustomerAddress.xlsx</b> :
  - For states column there was no standardisation of data. Based on the values available the column data was standardised to remove data inconsistency.
  - There were certain customer IDs from Customer Dempgraphics table which were getting dropped in the Address table.
### 2. Exploratory Data Analysis (EDA)

- **New Customers Age Distribution**
  - The largest share of new customers is in the **40–49** age group (~230 customers).
  - The **18–29**, **50–59**, and **60–69** brackets are evenly distributed (~168–172 customers each).
  - There is a noticeable dip in the **30–39** age group (~100 customers), making it the smallest bracket, while **70+** accounts for ~135 customers.
    
    <img src="data%20visualization/New%20Customers%20Age%20Distribution.PNG" height="400" align="middle"><br> 

- **Bike Purchases over the Last 3 Years by Gender**
  - Purchases are nearly evenly split between genders, with **Female** customers accounting for slightly more purchases (~50.4%) than **Male** customers (~49.6%).
  - <img src="data%20visualization/Female%20vs%20Male%20Bike%20Purchases.PNG" height="400" align="middle"><br> 

- **New Customers Job Industry Distribution**
  - **Financial Services** (~201) and **Manufacturing** (~199) are the top industries for new customers, followed by **Health** (~152).
  - **Telecommunications** (~25) and **Agriculture** (~26) represent the smallest shares, alongside **Entertainment** and **IT** (~36 each).
  - <img src="data%20visualization/New%20Customers%20-%20Job%20Industry%20Customer%20Distribution.PNG" height="400" align="middle"><br> 

- **Wealth Segmentation by Age Group (Old vs. New Customers)**
  - Across all age groups in both datasets, **Mass Customer** is consistently the largest wealth segment, peaking sharply in the **40–49** bracket (~3,430 old customers and ~121 new customers).
  - Among **Old Customers**, **High Net Worth** slightly outnumbers **Affluent Customer** in ages 30–69, whereas **Affluent Customer** leads slightly in **18–29**; very few existing customers fall in the **70+** group.
  - Among **New Customers**, **Affluent Customer** outnumbers **High Net Worth** in the **18–29**, **40–49**, and **50–59** brackets, while **High Net Worth** leads in **30–39**, **60–69**, and **70+**.
    <img src="data%20visualization/Old%20Customers%20-%20Wealth%20Segmentation%20by%20Age%20Group.PNG" height="400" align="middle"><br>
     <img src="data%20visualization/New%20Customers%20-%20Wealth%20Segmentation%20by%20Age%20Group.PNG" height="400" align="middle"><br> 

- **Car Ownership by State**
  - **New South Wales (NSW)** has the largest customer base overall, with slightly more customers owning a car (~930) than not (~890).
  - **Queensland (QLD)** is nearly even between car owners and non-owners (~360 each).
  - **Victoria (VIC)** has slightly more customers who do not own a car (~430) than those who do (~420).
  -  <img src="data%20visualization/Car%20Owners%20by%20State.PNG" height="400" align="middle"><br> 

### 3. RFM Analysis and Customer Segmentation

Customers were segmented into **11 groups** based on Recency, Frequency, and Monetary scores:

- **Platinum Customer** (~164)
- **Very Loyal** (~181)
- **Becoming Loyal** (~344)
- **Recent Customer** (~357)
- **Potential Customer** (~340)
- **Late Bloomer** (~332)
- **Loosing Customer** (~333)
- **High Risk Customer** (~371)
- **Almost Lost Customer** (~315)
- **Evasive Customer** (~388)
- **Lost Customer** (~292)

**Evasive Customer** and **High Risk Customer** make up the largest segments, whereas **Platinum Customer** and **Very Loyal** represent the smallest, highest-value tiers.

 <img src="data%20visualization/Number%20of%20Customers%20by%20Customer%20Segment.PNG" height="400" align="middle"><br> 

### 4. RFM Visual Analysis

- **Recency vs. Monetary:** Customers who purchased more recently (lower recency days) generate substantially higher monetary value—reaching up to ~\$11,700—while spend drops steadily as days since last purchase increase.
 <img src="data%20visualization/Recency%20vs%20Monetary.PNG" height="400" align="middle"><br> 

- **Frequency vs. Monetary:** There is a strong positive correlation between purchase frequency and total spend, with median monetary value rising from under \$500 (1 purchase) to roughly \$6,500–\$6,800 (12–14 purchases).
 <img src="data%20visualization/Frequency%20vs%20Monetary.PNG" height="400" align="middle"><br> 


## Datasets Used
The datasets used include:
- __Raw_data.xlsx__: This excel file dataset included the following sheets of data:
  -  __Transactions_data.xlsx__: This dataset included the transactions data of the customers across all the different states in Australia.
  -  __NewCustomerList.xlsx__: This dataset included the new customers who visted the automobile bike company recently.
  -  __CustomerDemographic.xlsx__: This dataset included entire details of the Customer Demographics.
  -  __CustomerAddress.xlsx__: This dataset included the address of the Customers.

## Tools and Technologies Used

- **Python (`[3.15.3]`):** Data Quality Assessment, Data Cleaning, RFM Modeling, and Exploratory Data Analysis using `pandas`, `numpy`, `matplotlib`, and `seaborn`.

## Author
**Nermeen Mansour**
[GitHub](https://github.com/nermeenmansourr) ·[LinkedIn](www.linkedin.com/in/nermeen-mansour-643180223
) · [Email](nermeenmansour61@gmail.com)
