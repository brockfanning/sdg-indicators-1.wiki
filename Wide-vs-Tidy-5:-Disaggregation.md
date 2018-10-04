Previously in this series:
* [[Wide vs Tidy 1: SDG datasets]]
* [[Wide vs Tidy 2: Human readability]]
* [[Wide vs Tidy 3: Machine readability]]
* [[Wide vs Tidy 4: Data maintenance]]

## Disaggregation in detail

Our previous examples showing "disaggregation" were overly simplified for the sake of argument, but now we should examine a more thoroughly disaggregated dataset. This dataset includes both aggregated and disaggregated value at each level.

For example, a dataset with statistics for "infants" and "toddlers" is incomplete if it doesn't also have statistics for the population as a whole. And simply adding statistics for "male" and "female" is not enough, without also adding statistics for "male infants", "male toddlers", "female infants", and "female toddlers".
As you might imagine, achieving this level of completeness in a dataset's disaggregation will look quite different, depending on whether you're using Tidy or Wide format. Put simply, Wide gets much wider, and Tidy gets much longer. It's worth remembering that the Wide format's benefit of "clarity at a glance" suffers greatly when this level of disaggregation is reached.

Let's revisit our Wide example from above.

| year | infants | toddlers | female | male   |
| ---  | ---     | ---      | ---    | ---    |
| 2010 | 0.9     | 1.1      | 1.2    | 0.8    |
| 2011 | 1.0     | 1.2      | 1.3    | 0.9    |
| 2012 | 1.1     | 1.3      | 1.4    | 1.0    |
| 2013 | 1.0     | 1.2      | 1.3    | 0.9    |
| 2014 | 1.5     | 1.7      | 1.8    | 1.4    |
| 2015 | 1.4     | 1.6      | 1.7    | 1.3    |

Now let's "complete" its disaggregation with extra columns.

| year | total | infants | toddlers | female | male | female infants | female toddlers | male infants | male toddlers |
| ---  | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2010 | 1.0   | 0.9     | 1.1      | 1.2    | 0.8  | 0.9            | 1.1             | 1.2          | 0.8           |
| 2011 | 1.1   | 1.0     | 1.2      | 1.3    | 0.9  | 1.0            | 1.2             | 1.3          | 0.9           |
| 2012 | 1.0   | 1.1     | 1.3      | 1.4    | 1.0  | 0.9            | 1.1             | 1.2          | 0.8           |
| 2013 | 1.1   | 1.0     | 1.2      | 1.3    | 0.9  | 1.0            | 1.2             | 1.3          | 0.9           |
| 2014 | 1.0   | 1.5     | 1.7      | 1.8    | 1.4  | 0.9            | 1.1             | 1.2          | 0.8           |
| 2015 | 1.2   | 1.4     | 1.6      | 1.7    | 1.3  | 1.1            | 1.3             | 1.4          | 1.0           |

We've gone from 4 columns to 9. You can imagine how dramatically wider it would get as the number of age groups increases.

By contrast, with the Tidy format the width remains constant. But as before, new rows are added. Starting with the Tidy example from a previous post (which had 24 rows) we add 30 new rows.

| year | age      | gender | value |
| ---  | ---      | ---    | ---   |
| 2010 |          |        | 1.0   |
| 2011 |          |        | 1.1   |
| 2012 |          |        | 1.0   |
| 2013 |          |        | 1.1   |
| 2014 |          |        | 1.0   |
| 2015 |          |        | 1.2   |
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
| 2010 | infants  | female | 0.9   |
| 2011 | infants  | female | 1.0   |
| 2012 | infants  | female | 0.9   |
| 2013 | infants  | female | 1.0   |
| 2014 | infants  | female | 0.9   |
| 2015 | infants  | female | 1.1   |
| 2010 | toddlers | female | 1.1   |
| 2011 | toddlers | female | 1.2   |
| 2012 | toddlers | female | 1.1   |
| 2013 | toddlers | female | 1.2   |
| 2014 | toddlers | female | 1.1   |
| 2015 | toddlers | female | 1.3   |
| 2010 | infants  | male   | 1.2   |
| 2011 | infants  | male   | 1.3   |
| 2012 | infants  | male   | 1.2   |
| 2013 | infants  | male   | 1.3   |
| 2014 | infants  | male   | 1.2   |
| 2015 | infants  | male   | 1.4   |
| 2010 | toddlers | male   | 0.8   |
| 2011 | toddlers | male   | 0.9   |
| 2012 | toddlers | male   | 0.8   |
| 2013 | toddlers | male   | 0.9   |
| 2014 | toddlers | male   | 0.8   |
| 2015 | toddlers | male   | 1.0   |

Notice the first set of rows above, with blank values for both "age" and "gender". This corresponds to the "total" column in the Wide example. So, in a Tidy data set, a blank column means "all".

## Conclusions

This post has not pointed out any new differences between Wide and Tidy, but has pointed to the inevitable results as a dataset becomes more and more disaggregated:

1. The human readability advantage of the Wide format begins to suffer
2. The ease of reviewing changes to Wide rows becomes beings to suffer

So, as a dataset becomes more disaggregated, the Tidy format becomes more attractive.

Next in this series:
* [[Wide vs Tidy 6: Questions and conclusions]]

