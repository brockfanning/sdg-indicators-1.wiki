Previously in this series:
* [[Wide vs Tidy 1: SDG datasets]]
* [[Wide vs Tidy 2: Human readability]]
* [[Wide vs Tidy 3: Machine readability]]
* [[Wide vs Tidy 4: Data maintenance]]
* [[Wide vs Tidy 5: Disaggregation]]

## The question of "Wide vs Tidy"

Given the complexity of the differences between Wide and Tidy, even with the insights provided in this series, it can be tricky to know which is more appropriate for you. Here are two questions that can be used to guide your decision.

### 1. How disaggregated are your datasets?

In other words, where do your datasets lie, between the two extremes of:
1. One value for each year
2. Values for every available combination of variables (gender, age group, income level, etc).

The closer your datasets are to the #1 extreme, the more likely that the Tidy format is more appropriate for you.

### 2. Will you need to integrate with any scripts or tools?

In other words, will you need to visualize the data with any tools, or manipulate the data with any scripts? Also, will you need to expose the data so that other consumers can visualize or manipulate it?
The more scripts and tools you will need to integrate, the more likely that the Tidy format is more appropriate for you.

## General conclusions

It can be generally concluded that the simpler the dataset, and the simpler the applications of a dataset, the more appropriate it is to use the Wide format. Conversely, the more complex the dataset, and the more ambitious the applications of a dataset, the more appropriate it is to use the Tidy format.

The differences discussed here center around questions of maintenance and interoperability. It is important to recognize that questions of presentation are not relevant to this comparison. Thanks to a multitude of data-manipulation tools, a Tidy dataset can be presented to end-users as a Wide-formatted table, and vice-versa.
