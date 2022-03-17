Artizen Highlevel System design

## Requirements and Goals of the System:
Artizen system must meet the following requirements:

### Functional Requirements:
Users should be able to participate in the NFT auctions and grants using FIAT money, ETH on the Ethereum chain and USDC in the Polygon chain.
Users should be able to use an email to log in and use a crypto wallet.
Auction NFT participants receive an NFT participation badge after donations.
Grant administrators receive 10% of the grant donations.


### Non-Functional Requirements:

Donations are saved in the stablecoin USDC to prevent volatility in the price.
Auction NFT are minted on the Ethereum chain due to higher market appreciation for NFT on that chain.
Smart contracts run on the Polygon chain to keep gas fees low.
Client queries data from the database through a GraphQL API

Extended Requirements:

---TBD--- 

Basic System Design:

![global_system_design](https://user-images.githubusercontent.com/1488156/158807645-36ff7d2c-f83b-46ab-a17f-d3ba4485c303.jpg)



