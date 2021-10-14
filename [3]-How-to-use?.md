# Setting things up

First of, you'll need an IDE that works with Java, I recommend [IntelliJ Idea Community](https://www.jetbrains.com/idea/download/#section=windows) since it's totally free, feature-packed and can run the program just fine.

After installing/opening the IDE you want to use, clone the repository wherever you want and open the `ERP_System` folder into the IDE and make a project out of the folder itself, then download the comma-separated value database available [here](https://www.kaggle.com/datafiniti/electronic-products-prices).
Once you download the database, copy/move it onto the `./ERP_System/_database` folder.

Finally, edit the location of the database between quotation marks at `./ERP_System/src/main/java/br/edu/ifsul/erp_system/database/DB_Loader.java:36`, this pinpoints where the database is (it's currently pointing to a folder in my SSD), be sure to use double backslashes instead of the usual one.

That's it, after this, move onto the next section.

# Running the program

This program works exclusively with console, since I haven't learned much about working with GUI libraries, but it was made to be as easy to use as possible.
For now, the program runs by selecting the `./ERP_System/src/main/java/br/edu/ifsul/erp_system/database/DB_Loader.java` file and running it since the database is first loaded into RAM, there's a lot of data, so I would recommend to have at least 8GB, it'd help the IDE work better too.

After that, the program is ready to use, just run it from said file every time you're going to operate with the system.