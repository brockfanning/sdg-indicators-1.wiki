Previously in this series:
* [[Wide vs Tidy 1: SDG datasets]]
* [[Wide vs Tidy 2: Human readability]]

## Machine-readability

Whereas the "clarity at a glance" difference was important to humans, we'll now turn our attention to the needs of the machines. Ultimately your dataset is going to be processed by some code somewhere, so "machine-friendliness" is important. A buzz-word that applies here is "interoperability".

And here, the Tidy format has an edge. All other things being equal, a Tidy dataset is going to be easier for a computer to understand. This can be illustrated by looking at what happens when the dataset gets "disaggregated" by 2 or more measures. For example, what if we also measured by gender? Using the Wide format, it might look like this:

| year | infants | toddlers | female | male   |
| ---  | ---     | ---      | ---    | ---    |
| 2010 | 0.9     | 1.1      | 1.2    | 0.8    |
| 2011 | 1.0     | 1.2      | 1.3    | 0.9    |
| 2012 | 1.1     | 1.3      | 1.4    | 1.0    |
| 2013 | 1.0     | 1.2      | 1.3    | 0.9    |
| 2014 | 1.5     | 1.7      | 1.8    | 1.4    |
| 2015 | 1.4     | 1.6      | 1.7    | 1.3    |

As a human, you can look at that and intuitively know that "infants" and "toddlers" are age groups, while "female" and "male" are genders. But machines just see 4 equally arbitrary words: "infants", "toddlers", "female", and "male" - with no clear reason to group them in any way.

Now, what if the dataset was in the Tidy format?

| year | age      | gender | value |
| ---  | ---      | ---    | ---   |
| 2010 | infants  |        | 0.9   |
| 2011 | infants  |        | 1.0   |
| 2012 | infants  |        | 1.1   |
| 2013 | infants  |        | 1.0   |
| 2014 | infants  |        | 1.5   |
| 2015 | infants  |        | 1.4   |
| 2010 | toddlers |        | 1.1   |
| 2011 | toddlers |        | 1.2   |
| 2012 | toddlers |        | 1.3   |
| 2013 | toddlers |        | 1.2   |
| 2014 | toddlers |        | 1.7   |
| 2015 | toddlers |        | 1.6   |
| 2010 |          | female | 1.2   |
| 2011 |          | female | 1.3   |
| 2012 |          | female | 1.4   |
| 2013 |          | female | 1.3   |
| 2014 |          | female | 1.8   |
| 2015 |          | female | 1.7   |
| 2010 |          | male   | 0.8   |
| 2011 |          | male   | 0.9   |
| 2012 |          | male   | 1.0   |
| 2013 |          | male   | 0.9   |
| 2014 |          | male   | 1.4   |
| 2015 |          | male   | 1.3   |

In this Tidy format, a machine doesn't need to make any intuitive leaps. Simply by looking at the column names, a machine can clearly see that "infants" and "toddlers" belong to the "age" group, while "female" and "male" belong to the "gender" group.

This allows for the creation of scripts and tools for working with Tidy datasets. Because the scripts and tools can make key assumptions about the data structure, they can work on any dataset, as long as it's in the Tidy format. Such scripts and tools are often called "opinionated" because they have strong opinions about what kind of input they receive. In the "R" programming language, for example, the developer community has produced a whole suite of tools, known collectively as the [Tidyverse](https://www.tidyverse.org/).

By contrast, since scripts and tools can make much fewer assumptions about Wide datasets, it is more difficult for general-purpose scripts and tools to work with them. It is possible, of course, but requires the script or tool to have much more specific information about each dataset.

## On the other hand...

It should be mentioned, though, that the Wide format can theoretically be tweaked to give more information to machines, by adopting a naming convention in the columns. For example:

| year | age:infants | age:toddlers | gender:female | gender:male |
| ---  | ---         | ---          | ---           | ---         |
| 2010 | 0.9         | 1.1          | 1.2           | 0.8         |
| 2011 | 1.0         | 1.2          | 1.3           | 0.9         |
| 2012 | 1.1         | 1.3          | 1.4           | 1.0         |
| 2013 | 1.0         | 1.2          | 1.3           | 0.9         |
| 2014 | 1.5         | 1.7          | 1.8           | 1.4         |
| 2015 | 1.4         | 1.6          | 1.7           | 1.3         |

In this way, a machine can be "told" which group each column belongs to. This does make Wide even wider, however. And it does require that the machine be configured to recognize this naming convention.

Next in this series:
* [[Wide vs Tidy 4: Data maintenance]]
* [[Wide vs Tidy 5: Disaggregation]]
* [[Wide vs Tidy 6: Questions and conclusions]]