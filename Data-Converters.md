Since 0.3.7, users are able to import user data into MCMMOCredits from multiple sources. Users are also able to change between database types. The following types of data conversions/imports are available:
* **INTERNAL_SQLITE:** Internal SQLITE -> H2, MYSQL
* **INTERNAL_H2:** Internal H2 -> SQLITE, MYSQL
* **INTERNAL_MYSQL:** Internal MYSQL -> SQLITE, H2
* **EXTERNAL_CSV:** MCMMOCredits/database.csv file -> SQLITE, H2, MYSQL
* **EXTERNAL_MORPH:** MorphRedeem/PlayerData directory -> SQLITE, H2, MYSQL
* **EXTERNAL_GRM:** GuiRedeemMCMMO/playerdata directory -> SQLITE, H2, MYSQL

This conversion is controlled by the config.yml section, "converter":
```yml
# Data Converter settings.
converter:
  # If the converter is enabled. Should be disabled after running once to avoid running the converter multiple times.
  enabled: false
  # Converter type. Available types: INTERNAL_SQLITE, INTERNAL_H2, INTERNAL_MYSQL, EXTERNAL_MORPH, EXTERNAL_GRM, EXTERNAL_CSV
  type: INTERNAL_SQLITE
  # Internal Conversion Database Properties. Should match configuration of previous internal database.
  # config.yml -> settings -> database will manage the destination of the converted data.
  internal:
    properties:
      type: SQLITE
      host: 127.0.0.1
      name: database
      user: root
      password: passw0rd+
      port: 3306
      ssl: true
```
# Data Conversion Process
Some warnings:
* Take sufficient backups and follow backup best practices.
* Conversions do not overwrite data, it adds converted data to data that already exists in the destination database. Ensure you are not adding duplicate user data, as this will cause the plugin to stop functioning properly. If running an internal conversion, it is best to convert into an empty/new destination to ensure duplicate data cannot be added.
* For large user sets, the SQL transaction log will be large. Ensure you have sufficient storage space to handle this.
* Conversions are always a last resort. Some conversions are not validated (ex. CSV), and some require exorbitant Mojang profile API calls (MorphRedeem, GuiRedeemMCMMO) to populate missing information. Any conversion is at your own risk, we are not responsible for any data loss or consequences as a result of conversion.
* Plugin based converters are considered experimental at this time.
### Data Preparation
First, ensure that your source data is prepared. 
* If the conversion type is internal, no data preparation is required. Leave the data source as is, and do not delete it.
* If the conversion type is a plugin, make sure you have used the latest version of the plugin.
* If the conversion type is MorphRedeem, make sure the **MorphRedeem/PlayerData** directory exists and is not empty. If it is empty, you have no user data.
* If the conversion type is GuiRedeemMCMMO, make sure the **GuiRedeemMCMMO/playerdata** directory exists and is not empty. If it is empty, you have no user data.
* If the data source is CSV, you'll need to place a file named **database.csv** into the MCMMOCredits plugin folder. The file should have no header, and each row should have the following information in the following order: UUID (dashed), Username, Credit Balance, Credits Redeemed. An example of valid CSV data:
```csv
083b6928-8830-4a03-808c-8112cae98ba0,JWsmmvxKKrOhamM6,3273359,3671921
31b22b78-1d31-4996-aa09-0de7ac350c24,a2VxvuTtHxRoZoyB,6444658,41990
3775b789-8201-4220-a0ee-59293e65f443,S6gEMkqm9HuXU5rU,8442692,3346880
9798726e-900c-4846-a58e-a0646a78121b,5FMVvhJmFClQsn7h,6578323,4443057
8070d098-c095-46d5-a74d-5e6a943e25fe,H24j1jKuKCsFKD1V,2893993,7674309
```
### Steps
1. Ensure you have read all warnings/data preparation information above. Take a backup of your current user data if you haven't already.
2. Stop the server and configure the conversion. Set the type to match your data source. In config.yml, set "converter", "enabled" to true.
3. Whitelist your server and ensure no one can join on next server startup.
4. If the data source is internal, configure "converter" -> "internal" -> "properties" to match your previous database settings.
5. Ensure the destination database has been configured in config.yml -> "settings" -> "database". This will be the destination for all converted data.
6. Conversion can now run. Start the server and watch console. You will see logged messages relating to conversion. It will indicate if conversion was successful or if there was an issue. Server startup will pause while conversion is occurring.
7. Once conversion is complete, the server will proceed to startup. Stop the server again, and check the data that has been added properly to the destination database. Data Converters do run basic verification, but checking manually is also highly recommended.
8. If the data is correct, then you are almost done! Go back into config.yml and set "converter", "enabled" to false. This is to ensure conversion is not ran again.
9. If the data is incorrect, verify you have setup conversion correctly. If there is an error in console, investigate it. A database connection may be incorrect, or files may be missing depending on conversion type. If conversion is still not working, feel free to file a GitHub issue. Set "converter", "enabled" to false and use user data from your backup in the meantime.

TODO: video tutorial for data converters.