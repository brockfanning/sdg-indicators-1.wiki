To maintain a dataset for a Sustainable Development Goals (SDG) indicator, you will be starting with a file -- most probably a CSV (comma-separated values) or an Excel file. When you begin to populate this file with data, however, you are faced with an interesting and impactful question: Should the data be formatted as "Wide" data or "Tidy" data?

Either choice has pros and cons, so you'll need to inform this decision by considering various factors. This guide aims to lay out these factors and help you get started with the format that is best for your data and preferred workflow.

## Defining the formats: Wide and Tidy

In its simplest form, an SDG indicator dataset is a set of values for a series of years. For example:

| year | value |
| ---  | ---   |
| 2000 | 1.0   |
| 2001 | 1.1   |
| 2002 | 1.2   |
| 2003 | 1.1   |
| 2004 | 1.6   |
| 2005 | 1.5   |

The example data above could be described as either Wide or Tidy, and both would be accurate. In other words, the dataset is so simple that it is both Wide and Tidy at the same time.

The two formats really only become different once a dataset gains some "disaggregations", such as measures or variables in the data. For example, what if we "disaggregate" the dataset by age group?

### Example of Wide

| year | infants | toddlers |
| ---  | ---     | ---      |
| 2010 | 0.9     | 1.1      |
| 2011 | 1.0     | 1.2      |
| 2012 | 1.1     | 1.3      |
| 2013 | 1.0     | 1.2      |
| 2014 | 1.5     | 1.7      |
| 2015 | 1.4     | 1.6      |

Whereas before, we were using 1 value column to show an aggregate of the whole population -- now we're showing separate values for distinct age groups, using 2 columns: "infants" and "toddlers". We have officially "disaggregated" our dataset.

And, by showing our disaggregation in extra columns, our dataset is now Wide. Why? Consider what it might look like if we continued adding age groups:

| year | infants | toddlers | kids | teenagers | etc... |
| ---  | ---     | ---      | ---  | ---       | ---    |

It's getting wider and wider. So "Wide" refers to what happens when you disaggregate your dataset: it gets wider.

The Tidy format is also known as the "Long" format, so you can probably guess what happens in the Tidy format. That's right: it's gets longer. How does this work? First we have to add a column for the measure itself -- in this case, "age".

### Example of Tidy

| year | age | value |
| ---  | --- | ---   |
| 2010 |     | 0.9   |
| 2011 |     | 1.0   |
| 2012 |     | 1.1   |
| 2013 |     | 1.0   |
| 2014 |     | 1.5   |
| 2015 |     | 1.4   |

Now we start filling in the "age" values, and add rows as needed.

| year | age      | value |
| ---  | ---      | ---   |
| 2010 | infants  | 0.9   |
| 2011 | infants  | 1.0   |
| 2012 | infants  | 1.1   |
| 2013 | infants  | 1.0   |
| 2014 | infants  | 1.5   |
| 2015 | infants  | 1.4   |
| 2010 | toddlers | 1.1   |
| 2011 | toddlers | 1.2   |
| 2012 | toddlers | 1.3   |

etc...
When we continue adding rows for toddlers, kids, etc, the dataset continues to get longer, but never gets any wider.

## Differences in practice

Now that we have defined Wide versus Tidy, how are they different in practice? Why would you choose one over the other?

Next in this series:
* [[Wide vs Tidy 2: Human readability]]
* [[Wide vs Tidy 3: Machine readability]]
* [[Wide vs Tidy 4: Data maintenance]]
* [[Wide vs Tidy 5: Disaggregation]]
* [[Wide vs Tidy 6: Questions and conclusions]]