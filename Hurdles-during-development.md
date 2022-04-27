While developing the model several gaps and assumptions were made:

1. There are missing quotes for certain dates. Looking at the first row of data, since we are using close price to calculate the daily return there is the first data point is the close of the first day. Therefore the first return calculated is for day 2. Another issue was for FX quotes where missing for certain days like 2017-07-11. I was not able to determine why these FX rates were missing. (below 2 screenshots show how some of the gaps in the pricing data). 
One assumption made is that the current day return is independent of the previous day. This assumption may make the model less accurate but it enables me to mend the data by deleting rows where prices don't exist for all products and fx. Reason this assumption allows us to delete the data since in our model we looking to stich together a set of consecutives and given each day is independent from the next, this would mean removing a couple days would not effect the outcome of the results in a meaningful way.

![image](https://user-images.githubusercontent.com/72945072/165432119-06fcf21b-c58c-4de0-9453-7864b4190662.png)
![image](https://user-images.githubusercontent.com/72945072/165432407-e0a95c6c-79ff-44ed-91dd-64e1a20ee1f6.png)

2. The calculation of fx returns were hardcoding in which limits the equities that can be used in calculations to CAD and USD. This was done since the data for ccy pairs requires analysis to know how to stitch them together. To enable the program to accept equities from other markets (like GBP) a few changes would need to be made across the program.
> * update the functions initial_fx and fx_daily_change to calculate the additional currency pair
    
> `cadusdinitial = np.multiply(np.reciprocal(fx_rate('EURUSD=X', date, date)),
                                fx_rate('EURCAD=X', date, date))`
> * update the functions initial_price and equity_daily_return to include new currency in if statements and ensure yahoo finance has data for the equities
> * add code to apply fx rate to forecasted equity values before calculating the portfolio returns

> `forecastsTemp[(portfolio['baseCurrency'].values == 'USD')] = forecastsTemp[
                                                                         (portfolio['baseCurrency'].values == 'USD')] * \
                                                                     forecastsFX[i]`