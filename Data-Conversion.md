Since 0.3.7, users are able to import user data into MCMMOCredits from multiple sources. **Please fully read this section before proceeding with conversion.**
# Warnings
* Take sufficient backups and follow backup best practices. If a conversion fails, you should revert to any backup data you have.
* Conversions do not overwrite data, it adds converted data to data that already exists in the destination database. Ensure you are not adding duplicate user data, as this will cause the plugin to stop functioning properly. If running an internal conversion, it is best to convert into an empty/new destination to ensure duplicate data cannot be added. Conversions work best when they are ran during initial setup, this way you are not mixing existing user data with converted user data.
* If the conversion fails, the server will proceed to startup. It is highly recommended to shut off the server if conversion cannot be completed, and try again.
* For large user sets, the SQL transaction log will be large. Ensure you have sufficient storage space to handle this.
* Conversions are always a last resort. Any conversion is at your own risk, we are not responsible for any data loss or consequences as a result of conversion. 
* CSV, Internal Conversions: Data from these sources are not validated. They are simply read and written to the database. Ensure your data is valid before running conversion.
* Plugin (MorphRedeem, GuiRedeemMCMMO) Conversions: These conversions have to source the username for each user converted, as it is not provided in the data. This is done by first checking the server's usercache.json for a UUID match. If this is not found, a web request to Mojang is then processed. This makes conversion of this type both experimental in nature, and more time consuming due to the rate limit implemented by Mojang.

# Types
The following types of data conversions are available:
* **INTERNAL**: Transfer between the plugin's database types. Example: SQLITE -> H2, H2 -> MYSQL.
* **CSV**: Transfer user data from a database.csv file into the currently configured database.
* **MORPH_REDEEM**: Transfer user data from the MorphRedeem plugin, into the currently configured database. Reads files from the "PlayerData" directory.
* **GUI_REDEEM_MCMMO**: Transfer user data from the GuiRedeemMCMMO plugin, into the currently configured database. Reads files from the "playerdata" directory.

# Process
All attempts are made to keep the conversion process as straightforward as possible.
* On startup, the plugin will look to see if conversion is enabled in the configuration. If it is enabled, the plugin will attempt to load data from the source location, which changes based on conversion type. As indicated above, this could be a CSV file, another plugin, or another MCMMOCredits database.
* The plugin will attempt to load the data by mapping it to a user.
* The plugin will attempt to add all users to the currently configured database. This is the database that is configured in the "settings" section of the configuration.
* The plugin will verify that the current database contains all of the mapped users.
* If all users are found, the conversion is successful! Server startup will proceed as normal.

# Settings
The Data Converter is controlled by the config.yml section, "converter":
```yml
converter:
  # Converter type. Available types: INTERNAL, MORPH_REDEEM, GUI_REDEEM_MCMMO, CSV
  type: INTERNAL
  # Database properties to determine source of users for internal conversion. The configured database must have a MCMMOCredits compatible table.
  old-database:
    type: H2
    url: jdbc:mysql://127.0.0.1:3306/DATABASE_NAME
    user: root
    password: passw0rd+
  # Delay between failed attempts when parsing usernames via Mojang web request.
  failure-delay: 60000
  # Delay between successful attempts when parsing usernames via Mojang web request.
  request-delay: 300
  # If the converter is enabled. Should be disabled after running once to avoid running the converter multiple times.
  enabled: false
```
# How to Prepare Data for Conversion
### CSV
To run CSV conversion, you will need to place a file named "database.csv" into the plugin's directory. The template for this file is shown below. The file should have no header, and should have the following information (in order): dashed UUID, username, credit balance, credits spent (redeemed).
```csv
083b6928-8830-4a03-808c-8112cae98ba0,JWsmmvxKKrOhamM6,3273359,3671921
31b22b78-1d31-4996-aa09-0de7ac350c24,a2VxvuTtHxRoZoyB,6444658,41990
3775b789-8201-4220-a0ee-59293e65f443,S6gEMkqm9HuXU5rU,8442692,3346880
9798726e-900c-4846-a58e-a0646a78121b,5FMVvhJmFClQsn7h,6578323,4443057
8070d098-c095-46d5-a74d-5e6a943e25fe,H24j1jKuKCsFKD1V,2893993,7674309
```
### Internal
No data preparation is required for internal conversions. However, you need to ensure that your source data still exists, and you will need to configure the converter to use your old database. 

To configure your source database in the converter's settings, simply use the same settings you used when first setting up the database in the plugin.

Old Database Settings:
```yml
settings:
  database:
    type: MYSQL
    url: jdbc:mysql://127.0.0.1:3306/CREDITS_DATABASE
    user: amazinguser
    password: padfsadfssw0rd+1
```
Converter Settings for Internal Conversion:
```yml
converter:
  type: INTERNAL
  old-database:
    type: MYSQL
    url: jdbc:mysql://127.0.0.1:3306/CREDITS_DATABASE
    user: amazinguser
    password: padfsadfssw0rd+1
  failure-delay: 60000
  request-delay: 300
  enabled: true
```
### Plugin (MorphRedeem, GuiRedeemMCMMO)
No data preparation is required for plugin data conversion. However, you need to ensure that your source data still exists and is readable by the plugin.
As of v0.3.9, MCMMOCredits will read the following file formats for each plugin:

MorphRedeem:

**NOTE:** Conversion for this plugin only supports flat-file storage. The plugin will not convert data stored in Redis by MorphRedeem.
* The player data directory: /plugins/MorphRedeem/PlayerData
* File name should be the UUID of the user (ex. 0a3a04d8-c965-4d05-827e-83be8630093b.yml)
* The contents of the file we are expecting is below:
```yml
Credits: 9999
Credits_Spent: 100
```
GuiRedeemMCMMO:

**NOTE:** When converting from GRM, the user's credits spent balance will always be 0, as this is not tracked by GRM.
* The player data directory: /plugins/GuiRedeemMCMMO/playerdata
* File name should be the UUID of the user (ex. 0a3a04d8-c965-4d05-827e-83be8630093b.yml)
* The contents of the file we are expecting is below:
```yml
Credits: 100
```
# How to Run Data Conversion
Once data has been prepared, we can now run the data conversion.
1. Ensure you have read all information up to this point. Take a backup of your current user data if you haven't already.

2. Stop the server and configure the conversion. In config.yml, go to the "converter" section. Set the type of the conversion to match your desired conversion, and set "enabled" to true. Your converter settings should look similar to what's shown below (example is for CSV). If your Conversion type is INTERNAL, be sure that the "old-database" section is configured to point at your old database. If your old database is H2 or SQLITE, ensure that the file is still in the plugin's directory and change the type in "old-database" to match. 
```yml
converter:
  # Note that the converter type has been changed.
  type: CSV
  old-database:
    type: H2
    url: jdbc:mysql://127.0.0.1:3306/DATABASE_NAME
    user: root
    password: passw0rd+
  failure-delay: 60000
  request-delay: 300
  # Note that the converter is now enabled.
  enabled: true
```
3. Whitelist your server and ensure no one can join on next server startup. This can be done via the server.properties file.
4. **DOUBLE CHECK.** Be sure that all steps up to this point (including data prep) is setup correctly, all data is present, and that you have a backup of your data should something go wrong. Ensure that the currently configured database in config.yml -> "settings" -> "database", is valid and working.
5. Conversion can now be executed. Start the server and monitor it's console. During the plugin's startup, you will see messages logged relating to conversion. An error will throw if an issue is hit during conversion.
7. Once conversion is complete, the server will proceed to startup. Stop the server again, and check the data that has been added properly to the destination database. Manually checking the resulting database is highly recommended. If the data is correct, you are almost done!
8. If the data is incorrect, verify you have setup conversion correctly. Here are some common issues with conversion:
- Error Code 429: When running a Plugin Conversion, the Mojang web request returns a 429 error code. This occurs when too many requests have been sent to their endpoint. You'll need to turn off the server, and increase the converter setting, "request-delay". This will increase the amount of time between attempts to contact Mojang's servers.
- Invalid UUID: When running a Plugin Conversion, the Mojang web request fails because an invalid UUID was passed through to Mojang. This occurs when an invalid UUID was extracted from another plugin's player data. Delete the file that matches the UUID, and restart conversion.
- No other issues are known at this time. If you face an issue not listed, file an issue on this repository.

9. If there are no issues with data, **GO INTO CONFIG.YML AND SET CONVERTER -> ENABLED TO FALSE**. This will prevent the converter from running again. This is imperative, as you will end up adding duplicate data to your database if this setting is not changed, and conversion is ran again.