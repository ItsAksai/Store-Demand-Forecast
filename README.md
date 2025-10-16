# Store Demand Forecasting 
### Problem description 
the goal of this project is to understand the basics of demand forecasting by predicting the sales demand for various items in different stores based on historical sales data. we do this by developing machine learning models that can accurately forecast future sales for differernt store-item combinations

### Project Structure 
```
├── README.md           <- README
├── store_demand        <- Final Notebook for project
├── src                 <- Source File
│   │
│   └── data            <- Datasets used and collected for this.
│   └── model           <- models trained
```
### Dataset Information
The provided dataset contains historical sales records for different items across multiple stores. It is divided into two parts: the training dataset and the test dataset. The training dataset is utilized to train our predictive model and includes the following columns:
 - date: The date of the sales record (in datetime format).
 - store: The store ID where the item was sold.
 - item: The item ID that was sold.
 - sales: The quantity of items sold on the specific date, in the   specific store, for the given item.

