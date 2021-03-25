Steps to test Oracle Query/Response

1. Open two repos
    * zap-hardhat BRANCH- feature/typescript-oracle-dispatch
    * zap-oracle-template BRANCH-master


1. Zap-oracle-template 
    1. Npm i
    2. ./helper.sh
    3. Npm start 
2. Zap-hardhat
    1. Npm i
    2. ./start.sh (wait for it to load entirely)
    3. Open anther terminal and run ```npx hardhat initiateProvider --network localhost```
    4. In the same terminal ```npx hardhat initiateProviderCurve -
—network localhost```
    5. ```npx hardhat dispatchCoinGecko --network localhost```
    6. ```npx hardhat checkClient --network localhost```      (this step is to verify that the query went through. There should be some indication in the  zap-oracle template that a response is issued)