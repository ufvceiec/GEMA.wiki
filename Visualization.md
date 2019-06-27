Visualization is a Gema module that allows us to get some ways of getting some graphics about the map and the classification.

#### Heatmap

`visualization.heat_map(classification)`: It receives a classification object and shows a heatmap of activations.
![](https://gema.adriiiprieto.es/assets/images/Image03.png)

#### Elevation map

`visualization.elevation_map(classification) `: The same as the heat_map but on 3D
![](https://gema.adriiiprieto.es/assets/images/Image04.png)
#### Characteristics Graphs

`visualization.characteristics_graph(map, row, column, labels) `: 

​	Provides a line graph to show a neuron's weights. The neuron is located on the `row` and `column` of the `map`. `labels`is an array containing the names of each of the characteristics.
![](https://gema.adriiiprieto.es/assets/images/Image02.png)

`visualization.characteristics_bargraph(map, row, column, labels) `: 

​	Same as the previous one, but provides a bar-graph instead of a line graph.
#### Neurons per Number of Activations

`visualization.neurons_per_num_activations_map(classification)`:

It shows how many patterns (X axis) have been recognized by how many neurons (Y axis).
![](https://gema.adriiiprieto.es/assets/images/Image01.png)

#### Codebook vector

`visualization.codebook_vectors(map, headers)`:

It shows one heat map per codebook vector, which allows to see map distribution of all of it's characteristics. `headers`is an array containing the names of each of the characteristics.

`visualization.codebook_vector(map, index, header)`:

It shows the heat map of the codebook vector indicated by `index`, which allows to see map distribution of all of this characteristic. `header`is a string containing the name of the characteristic.

#### U-matrix

`visualization.umatrix(classification, colorscale)`:

Shows the _Unified Distance Matrix_ which indicates the distance between neurons weights, allowing for detection of clusters inside the map. `colorscale` is a valid matplotlib colorscale value.