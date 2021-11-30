# Stocks by Steve
Developed by: Zakaria Muhammad, Dylan Fox, Arsalan Karamat, Christian Skinner

# Problem
There is a significant disparity between the amount of people who are knowledgeable in investing and those who are not. There are about 61% of white families, 34% of black families, and 24% of Hispanic families that own some sort of stock. It's become apparent in the last several years that investing, making your money work for you, can be the key factor that creates generational wealth and significantly help families long-term. As the statistics above prove, there is a noticeable lack of individuals investing in the stock market -- specifically among minority families. 

# Solution
We at Stocks by Steve believe that the best way to create lasting generational wealth is to invest for the future, one dollar at a time.
<br><br>Steve is a tool aimed at helping first-time investors navigate the daunting task of understanding the stock market. Steve, uses Natural Language Processing to provide a human-like interaction for its users to walk them through investing for their future. 
Once Steve determines potential options for the user, it analyzes the sentiment surrounding the most recent Twitter Tweets concerning those options. It presents the results of a time series forecasting model to predict the future price of the stocks. 
From there, the user can choose which stock they would like to invest in.

# Motivation
The motivation for Steve stemmed from the fact that getting started with investing can prove to be a complicated task. Steve provides an efficient solution for users to learn about types of investing and increase their financial literacy. 
Specifically, Steve is aimed to disrupt the financial investment market by democratizing investing knowledge to help lower-income individuals. Often, a low financial literacy correlates with lower income and more significant economic disparity. By providing a way for these users to understand the stock market and choose potential options, they will increase their literacy and build generational wealth and help push the economy further for a better future.

# Steve
To create the conversation between user and application, we decided to use the IBM Watson Assistant service. This provided an interface to easily and quickly determine the flow of our conversation. 

This proved to be a critical step in our project. In order to make this process easy for the user, we needed to be sure to walk the user through the conversation, step by step. 

In order to determine the sort of investing the user would like to pursue, Steve will ask the user a series of questions. For example, the level of volatility preferred and the preferred business sector of stocks. This will help narrow down potential options for the user. Once the options are narrowed down, Steve will select 2-3 stocks that align closest with the user's preferences. 

At this point, Steve will communicate with the web application to query the necessary data from the database. For example, if Cloudflare, Amazon, and Microsoft were narrowed down by Steve, then the web application will query the database for the information regarding those stocks. From here, Steve has accomplished its mission. The web application will continue to graph and display the time series forecasting prediction and Twitter posts with the calculated sentiment. 

# Sentiment Analysis + Twitter API
Once Steve uses Natural Language Processing to narrow down potential stock options for the user, we can take that a step further. Because Stocks by Steve is an application aimed at helping those with little investing knowledge, it's crucial to provide a plethora of information for the user to make their own educated decision. 

This is where sentiment analysis can provide an edge for the user. By aggregating the most recent Twitter posts that pertain to a specific stock, users will be able to see how other individuals feel about the stock. As a beginning investor, this is super helpful because you are able to learn specifics about what makes the stock holders happy, or sad, and how that affects the stock price. 

To implement this, we started by accumulating our dataset of Twitter posts (Tweets). To establish access to these Tweets, we needed to create a Twitter Develop account and connect to the Twitter API. This simply included a few administrative tasks and a few lines of code. Python has a library specifically made for this, Tweepy. This provided a quick and easy way to access the Twitter API.

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/auth.png)

With access to the Twitter database, we can now search the most recent Tweets that pertain to a certain query. Thus, we can search for the most recent Tweets that mention the potential stocks. Once we accomplish this, our dataset will look as below.

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/tweets.png)

Now that we have our dataset populated with Tweets, we can move into the analyzing the sentiment of each one. The Python library, VaderSentiment, provided a quick and easy way to calculate the positive, neutral, negative, and total compounded sentiment for each Tweet. We chose VaderSentiment specifically because it specializes in the sentiment depicted in social media posts. After calculating the sentiment, we now have a dataset populated with the compounded sentiment for each Tweet.

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/sentiment.png)

From here, we can store this information in our Azure Database. We configured this Python script to run once a day and write to the database with the updated Tweets and sentiment. When the user converses with Steve, the application will pull the applicable stocks from the database that the chatbot decided were worthwhile stock options for the user. 

# Time Series Forecasting
Import all the required python libraries 
Last 1 year stocks data is read using DataReader function from the yahoo finance URL. 

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture1.png)

It has 6 columns which are basically 'High', 'Low', 'Open', 'Close', 'Volume', 'Adj Close', 'company_name'.
#Exploratory Data Analysis: 
Lets plot the historical closing prices of the 4 different stocks selected. 

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture2.png)

Now let's plot the total volume of stock being traded each day.

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture3.png)

Now that we've seen the visualizations for the closing price and the volume traded each day, let's go ahead and calculate the moving average for the stock. Moving averages for stocks are important measure, they smoothen out any uncertainties and helps to visualize in an effective manner.

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture4.png)

We found moving average for 10, 20 and 50 days and plotted them in a single graph. 

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture5.png)

What was the daily return of the stock on average? 
Now that we've done some baseline analysis, let's go ahead and dive a little deeper. We're now going to analyze the risk of the stock. To do so we'll need to take a closer look at the daily changes of the stock, and not just its absolute value. Let's go ahead and use pandas to retrieve the daily returns for the Apple stock.

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture6.png)

We have used pct_change() function to calculate the percentage change over certain time period. 
![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture7.png)

Plotting percentage change in stocks on histogram, to visualize the trend.
What was the correlation between different stocks closing prices?
Now what if we wanted to analyze the returns of all the stocks in our list? Let's go ahead and build a DataFrame with all the ['Close'] columns for each of the stocks dataframes. Now that we have all the closing prices, let's go ahead and get the daily return for all the stocks, like we did for the Apple stock.

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture8.png)

Now we can compare the daily percentage return of two stocks to check how correlated. So now we can see that if two stocks are perfectly (and positively) correlated with each other a linear relationship between its daily return values should occur.
Seaborn and pandas make it very easy to repeat this comparison analysis for every possible combination of stocks in our technology stock ticker list. We can use sns.pairplot() to automatically create this plot.
![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture9.png)

There exists a strong positive correlation between stocks such as AMZN, GOOGLE, MSFT and AAPL.
Using a correlation matrix it will be more clear of how strongly are the stocks correlated.

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture10.png)

Just like we suspected in our PairPlot we see here numerically and visually that Microsoft and Amazon had the strongest correlation of daily stock return. It's also interesting to see that all the technology comapnies are positively correlated.

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture11.png)

How much value do we put at risk by investing in a particular stock?
There are many ways we can quantify risk, one of the most basic ways using the information we've gathered on daily percentage returns is by comparing the expected return with the standard deviation of the daily returns.
So MSFT has a lower risk and higher expected return. 

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture12.png)

# USing LSTM for predicting stock prices

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture13.png)


![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture14.png)

Take Apple 10 years historical values, and run a LSTM model. 
Predicted closing price of APPLE. Calculating RMSE which is the difference between actual and predicted can give us better understanding on how the model performed. 

# Using FB Prophet to Predict stock prices 

![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture15.png)



![](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Picture16.png)

You have to provide the time interval for your model to predict the values. Calling the model.fit is pretty simple to execute. It also uses a make_future_dataframe method 

# Stocks by Steve

Initially the user will be directed towards the profile creation page.

![create profile](https://github.com/dylanfox5/stocksbysteve/blob/main/images/CreateProfile.png)

After creating the profile, the user will land at the let's get started page and our AI chat bot "Steve" will take over. Steve will be able to help direct the user to the different stock options available by asking a few questions about the type of stocks, volatility, restrictions and amount wanting to invest.

![lets get started](https://github.com/dylanfox5/stocksbysteve/blob/main/images/GetStarted.png)
![Steve 1](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Steve_1.png)
![Steve 2](https://github.com/dylanfox5/stocksbysteve/blob/main/images/Steve_2.png)

After Steve has enough information about what kind of stocks the user is interested in, they will be directed to a dashboard with the suggested stocks providing information on future stock price via time series forecasting and Twitter tweets sentiment analysis about the stocks.

The layout of the web app dashboard is as follows - 
1. The top portion is will provide name of the stocks suggested
2. The middle portion will be the time series forecast of the stock prices (color coordinated)
3. the bottom portion will be the sentiment analysis of twitter tweets (color coordinated)

![web app 1](https://github.com/dylanfox5/stocksbysteve/blob/main/images/WebApp_1.png)
![web app 2](https://github.com/dylanfox5/stocksbysteve/blob/main/images/WebApp_2.png)

# Web App Stack

Backend: Express JS node server that connects to the database
Routes: 

'/sentiment_analysis' - takes query params and retrieves stock list from StockList table and then takes the stocks and retrieves the sentiment analysis data from the StockSentiment table

'/time_series_forecast' - takes query params and retrieves stock list from StockList table and then takes the stocks and retrieves the time series forecast data from the StockValues table

Frontend: React JS UI to display the data retrieved by the backend server

The Steve chat bot will construct a url with query params appended based off of the users suggestion. When the link is clicked, it will call the backend server to retrieve the stocks/ stock values/ tweet sentiment. With that data it will display a dashboard with Stock Cards, Stock Value Graphs, and Tweet Sentiment tables.