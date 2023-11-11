## Welcome to our code :)

Our documentation will be divided into:

- [1. Motivation](#1-Motivation)
- [2. Objectives](#2-Objectives)
- [3. Features](#3-Features)
- [4. Authors](#4-Authors)
- [5. Bibliographic References](#5-Bibliographic-References)

## 1. Motivation
According the to World Health Organization (WHO), climate change stands as the most urgent emergency of our time, threatening particularly the food security of the population. Climate changes, especially global warming, contributes to increased concentrations of greenhouse gasses in the atmosphere. Such a surge elevates temperatures and disrupts traditional rainfall patterns, consequently fostering more favorable conditions for the proliferation of pests, fungi, and diseases. This, in turn, poses challenges to large-scale agricultural production. 

One of the solutions found by great producers is the use of pesticides, a chemical compounds used to kill and repel organisms by inhibiting their enzyme productions and affecting their nervous systems. This compound is chosen for its ability to increase the productivity of a hectare by ensuring a reduction in production loss and enhancing its autonomy. However, it is now known that the consumption of these compounds is harmful to the health of those who consume them, with chronic exposure being highly toxic to the human body, particularly the endocrine system.

## 2. Objectives
Considering the previously presented motivation, our goal in the data analysis is to establish and showcase the true relationship between climate change and the rise in pesticide usage. Through the data and conclusions derived from our research, we aim to identify areas less susceptible to future climate changes. These insights, combined with other data such as altitude and crop type, enable the identification of 'safer' locations for future agricultural activities.

Furthermore, we aim to emphasize how this data can be utilized by countries heavily reliant on agriculture to recognize their vulnerability to the impacts of climate change. This involves an assessment of how such changes can impact public health. Based on this analysis, our goal is to guide the need for implementing new supportive policies and restructuring commercial strategies, offering a more sustainable and resilient approach to environmental changes.

## 3. Features

Sure, let's break down the functionalities of your code in a more informal tone:

Reading Data:
The code starts by reading two CSV files, one containing annual surface temperature changes and the other with info on pesticide use.

Cleaning and Treating Pesticide Data:
There's this cool function called clean_columns_pesticides that cleans up pesticide data, getting rid of unwanted rows, fixing formats, and making a fancy pivot table for easier handling.

Merging Data:
The code mixes things up a bit by merging temperature and pesticide data using the pd.merge function. It's like introducing two friends who didn't know they had so much in common.

Exporting and Importing Treated Data:
After the big merge party, the data gets exported to an Excel file named "arquivo_merge.xlsx". Later, they bring back the treated data after it's been given some special attention externally.

Creating Graphs:
There's a function called create_graphs that's supposed to make some cool graphs. Right now, it's just chilling there, commented out. But the plan is to use specific data from the dataframe to make these graphs.

Cleaning and Treating Temperature Data:
There's this other function called clean_columns_temperature that was mentioned, but it seems like it took a coffee break and didn't make it to the code party. It was probably intended to do something with the temperature data.
Main Execution Condition:
The script makes sure the main() function throws the main event only if the script is the star of the show.

Syntax Oopsie:
There's a small syntax oopsie in the main condition. It should be double underscores "__" instead of single ones "_".

## 4. Authors
- [Helena Espinosa Maia](https://www.linkedin.com/in/helena-maia-409211257/)
- [Isadora Ferreira Guerra](https://www.linkedin.com/in/isadora-ferreira-guerra-648b25239/)
- [João Pedro Friedrich Pfeifer](https://www.linkedin.com/in/joao-pedro-friedrich-pfeifer-0ab88416b/)
- [Lucas Tabelli Berr](https://www.linkedin.com/in/lucasberr/)

## 5. Bibliographic References
Monteiro, J. A. (2011). Vindima e qualidade da uva. Available at: https://ainfo.cnptia.embrapa.br/digital/bitstream/item/36328/1/MONTEIRO-Vindima-v4n30p15-2011.pdf

Instituto de Pesquisa Econômica Aplicada, Ipea. Uma jornada pelos contrastes do Brasil - Capítulo 12. Available at: https://portalantigo.ipea.gov.br/agencia/images/stories/PDFs/livros/livros/201201_livro_uma_jornada_pelos_contrastes_do_brasil_cap12.pdf