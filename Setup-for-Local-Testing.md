# Steps
Here are the steps to create a testing version of the bot:

1. Create a discord application (https://discord.com/developers/applications)

2. Add bot by adding your application's client id to this link `https://discord.com/oauth2/authorize?client_id=<YOUR_BOT_CLIENT_ID>&scope=bot&permissions=8`, then press on the link to add it to your selected server.

3. Create a MongoDB database (https://www.mongodb.com/), get the MongoDB URI (connection string), and add your IP address to the IP access list inside the network access tab.

4. Make sure you first have chrome installed on your computer. Find the path to your chrome executable. On Windows, find the path to `chrome.exe` such as `C:/Users/UserName/AppDataLocal/Google/Chrome/chrome.exe`. In a Linux distro, it may be something like `/usr/bin/chromium-browser`. Make sure that you convert all `\` to `/` in the path. This path is needed for /stats to work.

5. Create a .env file within the root of the project and add these environment variables. Insert your Discord Bot Token (client secret) and MongoDB URI (connection string) into the specified environment variables
> `TOKEN=<your_discord_bot_token>`  
> `MONGODB_URI=<your_mongodb_uri>`  
> `BROWSER_EXECUTABLE_PATH=<path_to_chrome_executable>`  
> `PRODUCTION=False`  
> `UPDATE_STATS_ON_START=False`  
> `DAILY_RESET_ON_START=False`  
> `WEEKLY_RESET_ON_START=False`  

6. Install and use python version `3.11` or higher.

7. Setup a virtual environment (https://docs.python.org/3/library/venv.html)

8. Install required libraries using `pip install -r requirements.txt`

9. Run `python main.py`. Whilst the file is running, you will be able to run the bot commands on your server.

## Optional
Running the database utils inside `/tests/database_utils`
1. Within a terminal inside the root folder, run `python tests/database_utils/<name_of_file>.py`
2. Enter the required data asked in the terminal
3. The util will run