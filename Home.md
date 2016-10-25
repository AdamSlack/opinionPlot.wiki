# Welcome to the opinionPlot wiki!

Opinion Plot is a graph/chart/diagram useful for visualising subjective or opinion based data. It was used when evaluating CV's and applications prior to interview. Each candidate received scores from the employer, the resulting chart would show the average opinion and a polygon that represents how well aligned each opinion was, the larger the area of the polygon, the greater the discrepancy.

There are 3 areas of functionality in this script right now:
- Opinion Plot
- Average Opinion Plot
- Opinion Cluster Plot

The Opinion Plot plots the opinions of each entity and the average opinion. drawing a polygon connecting the opinions The polygon drawing is only rudimentary, opinions need to be given in clockwise order (i suspect) else it would probably screw up.
![OpinionPlotExample](https://github.com/Adsey666/opinionPlot/blob/master/examples/opinions.png)

Average Opinion Plot graphs the average opinion of each entity, without the surrounding opinion points. This is more for clarity than anything else.
![AverageOpinionPlotExample](https://github.com/Adsey666/opinionPlot/blob/master/examples/average_opinions.png)

Opinion Cluster Plot uses K-Means clustering to find clusters that exist within the graph. For recruitment purposes, this can be used to clarify classification of CV's into 'Yes, No, Maybe' categories when deciding on those to interview.
![ClusteringPlotExample](https://github.com/Adsey666/opinionPlot/blob/master/examples/clusters.png)

In reality this is probably just a scatter graph with groups.