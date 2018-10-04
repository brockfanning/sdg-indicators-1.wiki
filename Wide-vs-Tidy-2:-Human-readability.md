Previously in this series:
* [[Wide vs Tidy 1: SDG datasets]]

Previously we discussed some basic definitions for Wide vs Tidy data format. Next we'll look into specific differences, to identify why one would choose one over the other. First up is the question of "human readability".

## Human readability

One area where the Wide format can have an edge is human readability. A more direct way of describing this might be "clarity at a glance". Look at these two datasets and observe which is clearer:

### Wide format:

| year | infants | toddlers |
| ---  | ---     | ---      |
| 2010 | 0.9     | 1.1      |
| 2011 | 1.0     | 1.2      |
| 2012 | 1.1     | 1.3      |
| 2013 | 1.0     | 1.2      |
| 2014 | 1.5     | 1.7      |
| 2015 | 1.4     | 1.6      |

### Tidy format:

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
| 2013 | toddlers | 1.2   |
| 2014 | toddlers | 1.7   |
| 2015 | toddlers | 1.6   |

The Wide format is the clear winner here, when it comes to a human being able to glance at the data in a table form, and quickly interpret what the data means.

## On the other hand...

What if, however, there are 10 different age groups? Or 20? Or 100? As the dataset gets more and more "disaggregated", the "clarity at a glance" benefit diminishes. See this example:

| year | 0 to 4     | 5 to 9     | 10 to 14   | 15 to 19   | 20 to 24   | 25 to 29   | 30 to 34   | 35 to 39   | 40 to 44   | 45 to 49   | 50 to 54   | 55 to 59   | 60 to 64   | 65 to 69   | 70 to 74   | 75 to 79   | 80 to 84   | 85 to 89   | 90 to 94   | 95 to 99   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2010 | 1.9        | 1.4        | 1.6        | 1.3        | 1.2        | 1.9        | 1.3        | 1.2        | 1.6        | 1.3        | 1.9        | 1.4        | 1.6        | 1.3        | 1.2        | 1.9        | 1.3        | 1.2        | 1.6        | 1.3        |
| 2011 | 2.9        | 1.7        | 1.1        | 1.7        | 1.4        | 1.8        | 1.1        | 1.2        | 1.7        | 1.1        | 2.9        | 1.7        | 1.1        | 1.7        | 1.4        | 1.8        | 1.1        | 1.2        | 1.7        | 1.1        |
| 2012 | 0.9        | 1.2        | 1.0        | 1.2        | 1.5        | 1.7        | 1.0        | 1.3        | 1.8        | 1.5        | 0.9        | 1.2        | 1.0        | 1.2        | 1.5        | 1.7        | 1.0        | 1.3        | 1.8        | 1.5        |
| 2013 | 4.9        | 1.8        | 1.9        | 1.0        | 1.7        | 1.4        | 1.2        | 1.3        | 1.9        | 1.7        | 4.9        | 1.8        | 1.9        | 1.0        | 1.7        | 1.4        | 1.2        | 1.3        | 1.9        | 1.7        |
| 2014 | 3.9        | 1.9        | 1.4        | 1.0        | 1.8        | 1.3        | 1.3        | 1.4        | 1.0        | 1.8        | 3.9        | 1.9        | 1.4        | 1.0        | 1.8        | 1.3        | 1.3        | 1.4        | 1.0        | 1.8        |
| 2015 | 2.9        | 1.2        | 1.2        | 1.9        | 1.9        | 1.2        | 1.4        | 1.4        | 1.1        | 1.3        | 2.9        | 1.2        | 1.2        | 1.9        | 1.9        | 1.2        | 1.4        | 1.4        | 1.1        | 1.3        |

It's not that the Tidy format would be any better - it's just that the dataset has become a bit harder to interpret at a glance. If you imagine replicating all those columns for "female", and then again for "male", you will understand how a highly disaggregated dataset becomes more difficult for humans to interpret in its raw form.

Next in this series:
* [[Wide vs Tidy 3: Machine readability]]
* [[Wide vs Tidy 4: Data maintenance]]
* [[Wide vs Tidy 5: Disaggregation]]
* [[Wide vs Tidy 6: Questions and conclusions]]