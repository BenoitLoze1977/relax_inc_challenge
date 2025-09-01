## Data Science Challenge

For this challenge, the **data science method** has been followed, which involved:

### 1. Data Wrangling
- Data inspection  
- Data types  
- Missing values  
- Duplicates  
- Target labels  

### 2. Exploratory Data Analysis (EDA)
- Target imbalance  
- Categorical features  
![EDA plot 1](../docs/EDA/Adopted_vs_non-adopted_count.png)
![EDA plot 2](../docs/EDA/Creation_source_distribution.png)
![EDA plot 3](../docs/EDA/Email_option.png)
![EDA plot 4](../docs/EDA/Marketing_drip_option.png)
![EDA plot 5](../docs/EDA/Organisation_origin.png)

### 3. Data Preprocessing
- Features conversion (one-hot encoding)  
- Correlation & collinearity  
- ANOVA  

### 4. Adoption Factors Selection
Identification of the factors supporting the adoption classification:

- `creation_source_PERSONAL_PROJECTS`  
- `org_id_387`  
- `creation_source_SIGNUP_GOOGLE_AUTH`  
- `org_id_235`  
- `org_id_1`  
- `org_id_270`  
- `org_id_62`  
- `org_id_117`  
- `org_id_82`  
- `org_id_218`  
- `org_id_392`  
- `org_id_415`  
- `org_id_161`  
- `org_id_399`  
- `org_id_289`  
- `org_id_318`  
- `org_id_291`  
- `org_id_44`  
- `org_id_306`  
- `org_id_281`  
- `org_id_2`  
- `org_id_345`  
- `org_id_177`  
- `org_id_343`  
- `org_id_14`  
- `org_id_26`  
- `org_id_248`  
- `org_id_152`  
- `org_id_381`  
- `org_id_400` 


### 5. Future work:  
Collect more user activity data over time (not just logins) to see if other behaviors predict adoption.  
Re-check features like email option and marketing drip on a bigger dataset to confirm if they really have little effect.  
Simplify org_id by grouping small organizations together (instead of 400+ dummies).  
Try a basic predictive model (like logistic regression) to confirm if the selected features actually improve classification.  