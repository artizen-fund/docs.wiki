## Database Design
### A few observations about the nature of the data we will store:

*  Artizen data is stored in contract states on Polygon Chain and PostgreSQL Database. 
*  PostgreSQL Database is managed and accessed by a GraphQL API. 
*  Eventually all the platform logic and data will be running and saved on-chain. The data that currently is saved on-chain:
   *  Donation records
   *  Token governance distribution
   *  Users' funds
   *  Platform's funds        
   *  Grants' funds administration
   *  Match Fund calculations for the grant donations
   *  Any other sensible calculation 
  

### Database Schema:
   

