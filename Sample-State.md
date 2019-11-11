```{
  {
  entitites: {
    users: {
      id: 1, 
      username: 'wildlouth93',
    },
    watchedStocks: {
      id: 1, 
      company_id: 1,
      user_id: 1
    },
    holdings: {
      id: 1,
      user_id: 1,
      company_id: 1
    },
    companies(stocks): {
      id: 1, 
      company_name: 'Facebook', 
      symbol: 'FB',
      ...
    }
  },
  session: {
    id: 1
  },
  errors: {
    session: []
  }
}
```