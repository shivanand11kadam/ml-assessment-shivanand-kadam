# B1. Problem Formulation

    ## (a) Machine Learning Problem Formulation

        The goal of this problem is to predict how many items will be sold in a store when a particular promotion is applied. So, the target variable is items_sold.

        The input features can include store related details such as store size, location type like urban or rural, and competition density. It can also include promotion type and time based features such as whether it is a weekend or festival.

        This can be treated as a supervised regression problem because the output is a continuous value. The model will learn from past data where both inputs and outputs are known and try to predict future sales based on similar conditions.

    ## (b) Why items_sold is better than revenue

        Using revenue as a target can be misleading because different promotions affect pricing in different ways. For example, a big discount may increase the number of items sold but reduce the price per item, while another promotion may result in fewer sales but higher revenue.

        Items sold is a better measure because it directly shows customer response to the promotion. It helps in understanding which promotion attracts more customers regardless of pricing changes.

        This shows an important idea in machine learning that the target variable should match the actual business goal and should not be affected too much by external factors. In this case, the goal is to measure promotion effectiveness, so sales volume is more reliable than revenue.

    ## (c) Alternative Modelling Strategy

        Instead of using one global model for all stores, a better approach would be to group stores based on similar characteristics and build separate models for each group.

        For example, stores can be grouped based on location type such as urban, semi urban, and rural. Another option is to include store specific behavior in the model.

        This works better because customers in different locations may respond differently to the same promotion. A single model may not capture these differences properly, while separate models can better learn patterns specific to each group.


# B2. Data and EDA Strategy

    ## (a) Data Joining and Final Dataset Structure

        The data is available in multiple tables, so the first step is to combine them into a single dataset. The transactions table can be used as the base since it contains the actual sales records. It can be joined with the store attributes table using store_id. The promotion details can be joined using the promotion type or promotion id, and the calendar table can be joined using transaction_date.

        After joining all the tables, the final dataset should have one row for each store on each date. So the grain of the dataset becomes store level per day.

        If the original data is at transaction level, then aggregation is required. For example, total items sold per store per day can be calculated. Other useful aggregations can include number of transactions per day or average basket size. These help in capturing overall store performance more clearly.

    ## (b) EDA Strategy

        Before building a model, it is important to understand the data.

        First, I would check the distribution of items_sold using a histogram. This helps to see if the data is skewed or if there are extreme values.

        Second, I would compare items_sold across different promotion types using boxplots. This helps to understand which promotions are generally performing better and how consistent they are.

        Third, I would analyze sales across different store types or locations using bar charts. This can show whether urban, semi urban, and rural stores behave differently.

        Fourth, I would look at time based patterns such as sales by day of week or over time. This helps to identify trends like higher sales on weekends or during festivals.

        These observations can guide feature engineering. For example, if weekends show higher sales, then including a weekend feature becomes important. If promotions behave differently across locations, then interaction features can also be considered.

    ## (c) Handling Imbalance in Promotions

        If most of the data has no promotion, the model may focus more on those cases and not learn the effect of promotions properly. This can reduce its ability to predict sales when a promotion is actually applied.

        To handle this, the data can be balanced by giving more importance to promotional cases, either through sampling or weighting. It is also useful to evaluate the model separately on promotional and non promotional data to make sure it performs well in both situations.


# B3. Model Evaluation and Deployment

    ## (a) Train-Test Split and Evaluation Metrics

        Since the data is time based and spans three years, the split should also follow time order. The model should be trained on earlier data and tested on more recent data. For example, the first two to two and a half years can be used for training, and the remaining recent months can be used as the test set.

        A random split is not suitable here because it can mix past and future data. This can lead to data leakage where the model indirectly learns from future information, which is not realistic in real world scenarios.

        For evaluation, I would use RMSE and MAE.

        RMSE gives more weight to larger errors, so it helps in understanding if the model is making big mistakes in predicting sales. This is important because large errors can affect business decisions significantly.

        MAE gives the average error in prediction, which is easier to interpret. It shows how far off the predictions are on average in terms of number of items sold.

        Both metrics together give a better understanding of model performance.

    ## (b) Explaining Different Recommendations

        The model may recommend different promotions for the same store in different months because the input features change over time. Factors like month, festival periods, weekends, and customer behavior can affect how a promotion performs.

        Using feature importance, we can identify which features are influencing the model the most. For example, if the month or festival feature has high importance, it may explain why a different promotion is recommended in December compared to March.

        To communicate this to the marketing team, we can explain that the model is not giving fixed recommendations per store, but is adapting based on seasonal patterns and customer behavior. We can also show examples where certain features change and how that affects the recommendation.

    ## (c) Deployment and Monitoring

        After training, the model can be saved using a method like joblib so that it can be reused without retraining every time.

        At the start of each month, new data for all stores can be collected and prepared in the same format as the training data. This includes applying the same feature engineering steps and preprocessing pipeline. The saved model can then be used to generate predictions or recommendations for each store.

        For monitoring, the model’s predictions can be compared with actual sales once the data becomes available. If the error starts increasing over time, it may indicate that the model performance is degrading. This could happen due to changes in customer behavior or market conditions.

        In such cases, the model should be retrained using more recent data. Regular monitoring helps ensure that the model remains accurate and useful for decision making.

        This ensures the model remains reliable and aligned with changing business conditions over time.