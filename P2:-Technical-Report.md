# INFO 201 Group Technical Report

### The Effect and Viability of Electric Vehicles in the US
Project: **Code: Green**
- Davis Kurniawan
- Jareese Espinosa
- Ryan Angliss
- Spencer Boat
- Zhiyuan Kerwin Jiao

INFO-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019

### I. Introduction
- **Problem situation:** The problem situation is how vehicle emissions are impacting the climate in the US as well as the alternatives to emission producing vehicles. Specifically, the stakeholders in this situation are people in the US who are looking into buying vehicles currently or in the near future, however, much of the data we are using affects people globally. People are valuing our environment more and more, and with a growing debate around climate change, this topic is helpful in explaining one part of the problem.
- **What is the problem?:** The problem has to do with the viability and impact of electric vehicles in the US, and how they might impact carbon emission on a global scale. Since the electric vehicle burns no gasoline and has no tailpipe, we thought that the electric vehicle might be a possible solution to relieve the pace of global warming. But we still need to analyze the data to see if an electric vehicle is really the best alternative.
- **Why does it matter?:** We are concerned about carbon emissions because carbon dioxide is one of the greenhouse gases that absorb radiation. It can also prevent heat from escaping our atmosphere which may disrupt weather patterns, higher global temperatures, and other changes in the climate. It has already had observable effects on the environment. Glaciers have shrunk, ice on rivers and lakes is breaking up. Intense heatwaves and severe hurricanes occurred.
- **How will it be addressed?:** Prior to delving into the data, a possible solution in sight could be electric vehicles or similar functioning transportation options that rely on a reproducible fuel supply (electricity, water, etc.). A key factor in this solution will be considering the context of the consumer, meaning the price of a car. As the average electric car is still around $20,000 more than a typical gas-powered car. Affordable fuel-efficient transportation is needed, as, without the consumer on board, the impact of carbon emissions may not be reducible.

### II. Research Questions
1. What are the largest contributors to carbon emissions in the US today?
2. How can alternatives become more accessible and practical in the future to reduce emissions?

### III. The Data Sets

The data set on country CO2 emissions from fossil-fuels since 1751 till 2014 was created by the Carbon Dioxide Information Analysis Center (CDIAC) whose goal in creating this data set (along with other similar data sets) is to improve general understanding about CO2 related topics that influence global change. Our team obtained this data set through the datahub.io page “CO2 Emissions from Fossil Fuels since 1751, By Nation” by Boden, T.A., G. Marland, and R.J. Andres. In the data set an observation entails a specific country in a specific year (ex: Canada 1856) with variables of total carbon emissions, CO2 emission from solid, liquid, and gas fuel consumption, CO2 emissions from cement production, CO2 emissions from gas flaring, per capita carbon emissions, and CO2 emissions from bunker fuels. The data set originally contains 17,232 entries with 10 columns, however since this dataset contains countries outside of the US we took a subset of the original to contain only the United States of America which narrowed the set down to 215 entries with the same columns. 

### IV. Information Visualizations

![CO2 emission by country by year](https://i.imgur.com/SUk2BQS.png)
The data set was visualized using a bar chart graph in which carbon emissions were displayed over a time series. The time series can vary at user discretion and the carbon emissions totals can be manually filtered based on fuel type. This approach was taken due to the unique conditions of our data set, showing CO2 emissions from 1751 to recent times (2014). After filtering our set down to just US country statistics, the data set was now organized around the year which allowed us to display the largest contributors to carbon emissions in the US on a year by year basis from 1751 to 2014. Allowing the user to compare the largest contributors to CO2 emissions today to a year of their choice such as 1945 at the end of World War II. This data visualization as a result not only helps to address and clearly see our query in question 1 (the largest contributor to CO2 emissions in the US) but expands on that idea as comparisons across years, decades, and even centuries can be made in regards to CO2 emissions. The bar plot fits the best here because measuring a large change over time is best represented in bar graphs. The comparison between variables is very easy to see.

### V. Technical Description of Shiny App

Our shiny application uses data sets that are loaded in csv format. All of our data sets can be found in `data/`. We will be using dplyr for data wrangling and taking subsets of the data sets for more focused analysis.

The major libraries we will be using are:
- `shiny` as the back end for the web app
- `plotly` to build interactive charts
- `ggplot2` as the primary way to create plots
- `dplyr` for data wrangling

### VI. Conclusion

By the end of this project, we hope to have a better understanding about the impacts of electric vehicles on global emission. Looking into the future, it is clear that people will be moving to more sustainable approaches to energy, and electric vehicles may play and important role in that transition. Though we focused on a small factor in global greenhouse emissions, the conclusions we made can be expanded to relate to other topics in the study of environmental impacts. 

We found that there was a lot of data about this specific topic, which ended up being a strength of the project. A specific weakness of the project is the fact that many of the data sets about this topic are immense, and take a significant amount of sub setting to be useful for the scope of this project.

### References
[1] Per Country CO2 Emissions from fossil-fuels annually from 1751 till 2014 (n.d.). Retrieved from https://datahub.io/core/co2-fossil-by-nation#data  

### Appendix 1: Data Dictionary
| Name        | Description                        | Data Type   | Measurement Type |
| ----------- | ---------------------------------- | ----------- | ---------------- |
| Year        | The year data is collected         | Numeric     | Interval    |
| Country     | The nation where data is collected | Character   | Nominal     |
| Total       | Total carbon emissions from fossil fuel consumption and cement production | Numeric | Ratio |
| Solid Fuel | Carbon emissions from solid fuel consumption | Numeric | Ratio |
| Liquid Fuel | Carbon emissions from liquid fuel consumption | Numeric | Ratio |
| Gas Fuel | Carbon emissions from gas fuel consumption | Numeric | Ratio |

### Appendix 2: Reflections

**Davis Kurniawan**
From this project, I learned that RStudio is a powerful programming language for manipulating and visualizing data. With little knowledge of the language, people can produce a professional-like report about different kinds of important issues. I found it satisfying to be able to process raw data into something that is useful. What I found frustrating about the project is creating the web application in shiny because of the structure of the HTML that is hard to read compared to the regular HTML structure. What I would do differently in the future is to invest more time in creating a more detailed report. I feel like creating a detailed report requires a great amount of time which I am lacking personally. The project allows me to explore many areas and perspectives, and it shows the importance of roles and teamwork in a group project. Not only did a group project can help you tackle a complex problem, but it also blends complementary strength which is important in understanding your individual strength.

**Ryan Angliss**
Creating this project has been helpful, not only in the world of data science, but also in terms of teamwork and collaboration. I was able to use powerful pieces of code to transform data sets in order to analyze them more effectively, and learned how to share that code online using shiny. I also was introduced to git, and collaboration through coding, which ended up being a little frustrating at times. I think the most satisfying aspect of this project was creating the UI to display the project, and showing off our coding work in a clean and presentable way. This project has definitely helped me become a better thinker and coder, and it has put me in a position to start other projects of a similar nature.

**Zhiyuan Kerwin Jiao**
In this project, learned how to collect data online, rearrange and clean the data. Then, display the interactive visualization of the data and our findings online. During this process, I understand the importance of teamwork. It is way easier to divide the work and let everyone do the part they are good at. No one can just do it all on his own. I found it quite satisfying that every member in our team is really friendly and helpful. Whenever one member got a question or issue, the others will always willing to help kindly. The only thing that is frustrating that happened during project two is that we kind of start a little late. Fortunately, we still get to finish it on time. Maybe in the future, we will start the assignment early. This project gets me think more about the influence of the data on our daily life. 

**Spencer Boat**
This was my first practice using the Shiny framework and doing collaborative coding using the branch method on GitHub. While I feel like I understand Shiny for the most part, at least what we have needed to do so far, for some reason running the app locally on my machine does not work, even when using the same exact code as the rest of my team. I have tried deleting the repo off my computer and re-cloning it to no avail. But other than that, I feel like I’ve learned a lot of valuable skills for making my own data-based websites with user-interaction. This project has gotten me thinking about how I can take data sets and turn them into interactive visualizations. I started messing around with it today using some fantasy sports rest-of-season projection stats. I also recently realized that a [sports statistics website](http://www.corsica.hockey) I have been using for years uses Shiny, which is pretty cool.

**Jareese Espinosa**
From this project I thought it was satisfying to see our data being visualized as we were able to compare emissions across time periods, seeing the drastic incline in CO2 emissions and the general trend line was interesting. Thinking how to manipulate this broad data set to match our research questions was also rewarding and beneficial to grow as a thinker/innovator. Also I learned how to track down the source of a data set, that the website that your first see is not the original source. However moving forward I would work on selecting a data set that better addresses our questions as the I believe the second question is a bit tough to answer given the current set.

### Appendix 3: Use of Envisioning Cards
We found that a lot of the envisioning cards related to our particular topic. When thinking about our direct stakeholders, we would have to consider people with vehicle in the US who may be directly impacted by a choice of whether to buy an electric vehicle or not. An indirect stakeholder then might be car manufactures of both gas and electric vehicle, who may see an impact in sales without actually interacting with our data.

Another interesting envisioning card deals with looking into the future and how our data might be impacted. Theoretically,  if the entire country shifted to only using electric vehicles, our data would be entirely obsolete.
