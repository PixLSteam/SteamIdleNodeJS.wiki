1. Download steamidle.js and package.json (it's recommended to create a separate folder)
 
      Branches:
* master: most stable version
* dev: pretty stable, might contain minor bugs
* experimental: almost completely untested
2. Install Node.JS & NPM
3. Install the dependencies via `npm install`
4. Create a file called "idleaccs.json"
5. Insert a [JSON](http://www.json.org/) object with your account data (use your account name(s) as key(s) and an object representing your account settings as corresponding value, take a look at the [examples](https://github.com/PixLSteam/SteamIdleNodeJS/tree/master/examples/idleaccs.json)!)
6. Congratulations! You should now be able to run the bot using `node steamidle.js`.