# A city-by-city look at latitude and weather

I built this dashboard so a reader could move from a pattern in a chart to the individual city records behind it. The [comparison page](comparison.html) puts temperature, humidity, cloud cover, and wind speed side by side. Each plot opens a page with a closer look.

In the [547-city dataset](Resources/cities.csv), the latitude–maximum temperature correlation is about −0.73 north of the equator and +0.83 south of it. In both halves of this sample, cities farther from the equator tended to be cooler.

![Maximum temperature by city latitude](Resources/assets/images/Fig1.png)

Download the repository and open `index.html` in a browser. Choose **Comparison** to see the four plots together or **Data** to inspect the observations. The dashboard uses static HTML, CSS, and saved charts.
