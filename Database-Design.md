

### A few observations about the nature of the data we will store:

*  Artizen data is stored on-chain in contracts memory on Polygon Chain and off-chain in a PostgreSQL Database. 
*  The postgreSQL Database is managed and accessed by a GraphQL API. 
*  Eventually all the platform logic and data will be running and stored on-chain. The data that currently is saved on-chain:
   *  Donation records
   *  Token governance distribution
   *  Users' funds
   *  Platform's funds        
   *  Grants' funds administration
   *  Match Fund calculations for the grant donations
   *  ...Any other sensible calculation 
  

## Off-chain Database Schema:


![Data_Schema](https://user-images.githubusercontent.com/1488156/167643631-8e6d5d81-b813-4dee-9725-03965a6dcbd4.jpg)


