*This setup is in 3 parts. We have repl.it, glitch.com, and Visual Studio Code.*

# Repl.it
## Step 1
Go to repl.it and create a new repl. Change it to github and paste this following link.
`https://github.com/CipherHYT/Starter-Discord-Bot`
Then Click create new repl. It should clone the repository and when finished, it will ask for you what package and run script it'll be.
Click on node.js on the package script, then change the run script to `node index.js`. Click finish and wait for repl.it to refresh.
## Step 2
Create a new file called `config.json`. This will store the things that you will need. Then, go to the console and enter the following command: `git clone https://github.com/CipherHYT/Starter-Discord-Bot.git` Then wait until it clones.
## Step 3
Run the command: `npm i` when git has finished cloning. And now when npm has finished, enter this following code: `cp config-example.json config.json`. Then, we get to go to the fun part.
### Step 4
Go to [Discord Developer Portal](https://discord.com/developers/applications) and create a new application.
Go to the bot section and create a new bot. When you created the bot, copy the token and paste it to config.json under in `"YOUR TOKEN HERE"`
Now invite the bot to your server Using OAuth 2