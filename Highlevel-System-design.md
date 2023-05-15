
## Artizen fundraises core initiatives:

* NFT auctions: 
Monthly NFT auctions collect funds that later are used to top up donations in grants community-driven grants. 

* Community-driven grants: 
Artizen members create, participate and decide the fund distribution. Donations to grants are matched with collected funds from the NFT auctions.

## Requirements and Goals of the System:
Artizen system must meet the following requirements:

### Functional Requirements:
* Users should be able to participate in the NFT auctions and grants using FIAT money, ETH on the Ethereum chain and USDC in the Polygon chain.
* Users should be able to use an email to log in and use a crypto wallet.
* Auction NFT participants receive an NFT participation badge after donations.
* Grant administrators receive 10% of the grant donations.


### Non-Functional Requirements:

* Donations are swapped and stored in the USDC stablecoin to prevent volatility in the price.
* NFT Auctions are minted on the Ethereum chain due to higher market appreciation for NFT on that chain.
* Smart contracts run on the Polygon chain to keep gas fees low.
* Client queries data from the database through a GraphQL API

### Extended Requirements:

---TBD--- 

## System design diagram:

![global_system_design](https://user-images.githubusercontent.com/1488156/158807645-36ff7d2c-f83b-46ab-a17f-d3ba4485c303.jpg)

## Components definitions:

### **Client** 
Standalone NextJS app running on a NodeJS x12 and served with AWS Beanstalk.

### **GraphQL API** 
This service plays a central role in orchestrating the off-chain logic of the system. It protects the database by assigning user roles and calls serverless functions via data resolvers.  
Hasura provides an open-sourced GraphQL framework and a paid cloud dashboard.

### **Client SSL, DNS and DDoS protection** 
Cloudflare handles platfrom traffic and prevents potential attackers with its security layer

### **Blockchain and Smart contracts** 
On-chain logic runs on this chain, and smart contracts are written with Solidity. 

### **Server logic** 
AWS Lambda functions provide server services to the GraphQL client. 

### **Database** 
Data is stored in an AWS RDS PostgreSQL database.  

### **Images DNS** 
Images for the client are stored, transformed,  cached and delivered via Cloudinary API

### **Polygon Node Provider** 
Alchemy RPC helps speed up blockchain queries and reliability

### **User authentification and crypto wallet** 
Magic.link provides simple user signups and crypto wallets without passwords.

### **Fiat On-Ramp**  
SendWyre provides FIAT on-ramp and instant token swapping 

## Funds flow across the system



![system_money_flow](https://user-images.githubusercontent.com/1488156/167635991-3981b34c-8423-45f4-9def-fc72b36c5b2c.jpg)



