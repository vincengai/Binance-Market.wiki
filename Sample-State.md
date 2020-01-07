# Sample State #
``` javascript 

{
entities: {
        users: {
            1: {
                id: 1,
                email: 'rick@gmail.com',
                portfolio: {BTC:1}, 
                watchList: [ 1, 2, 3, 5 ], 
                transactions: [ {quantity:1, price:8143, transactionType:'BUY', created_at:2019-10-22,  
                    currency_symbol:'BTC'}, {}, ... ],
                cash_balance: 10000.00
            }
        },
        cryptocurrencies: {
            1: {
                id: 1,
                symbol: 'BTC',
                currentPrice: 7892.57,
                priceChange: 7.6,
            },
            2: {
                id: 2,
                symbol: 'XRP',
                currentPrice: 0.312,
                priceChange: 4.1,
            },
           3: {
                id: 3,
                symbol: 'TRX',
                currentPrice: 1.421,
                priceChange: 5.1,
            },
        },
        transactions: {
          1: {
               id: 
    }, 
    errors: {
        login: ["Incorrect username and/or password"]
    },
    session: { currentUserId: 10 }
}

```