This project analyzes the New York Public Library's historical menu database, "What's on the Menu?", available at <http://menus.nypl.org/data>

Current status: data cleaning and categorizing.

Some graphs showing initial findings:

![Distribution of menu items before and after cleaning](https://github.com/amesshaps/NYPL-menus/blob/master/distribution.png)
These graphs show the distribution of dollar prices of menu items over time, with histograms below, before and after outlier removal. Remaining point prices are less than or equal to 3 standard deviations away from the mean price per decade.


![Selected dish frequencies before, during, and after WWI](https://github.com/amesshaps/NYPL-menus/blob/master/wartime.png)

This graph shows changes in the frequency of selected dishes (normalized by all dishes from the time period) before World War I (1910-1914), during the war (1915-1918), and after the war (1919-1940; this is a larger time period to make the sample sizes equivalent). Some items, like salads and potatoes, became more popular during wartime and remained popular after the war. Other items, like oysters, became popular during the war but decreased in popularity afterwards, while staples like ham and ice cream remained relatively the same over time.