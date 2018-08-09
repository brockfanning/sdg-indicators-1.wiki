# Wide vs Long data, in SDG datasets

## Overview

To maintain a dataset for an SDG (Sustainable Development Goal) indicator, you will be starting with a file -- most probably a CSV (comma-separated values) file. When you begin to populate this file with data, however, you are faced with an interesting and impactful question: Should the data be formatted as "wide" data or "long" data?

Either choice -- Wide vs Long -- has pros and cons, so you'll need to inform this decision by considering various factors. This article aims to lay out these factors and help you get started with the format that is best for your data and preferred workflow.

## Defining the formats: Wide and Long

In its simplest form, an SDG indicator dataset is a set of values for a series of years. For example:

```
| year | value |
| 2000 | 1.0   |
| 2001 | 1.1   |
| 2002 | 1.2   |
| 2003 | 1.1   |
| 2004 | 1.6   |
| 2005 | 1.5   |
```

The example data above could be described as either Wide or Long, and both would be accurate. In other words, at this point, the dataset is so simple that it is both Wide and Long at the same time.

The two formats really only become different once a dataset gains some "disaggregations", such as measures or variables in the data. For example, what if we "disaggregate" the dataset by age group?

```
| year | infants | toddlers |
| 2010 | 0.9     | 1.1      |
| 2011 | 1.0     | 1.2      |
| 2012 | 1.1     | 1.3      |
| 2013 | 1.0     | 1.2      |
| 2014 | 1.5     | 1.7      |
| 2015 | 1.4     | 1.6      |
```

Whereas before, we were using 1 value column to show an aggregate of the whole population -- now we're showing separate values for distinct age groups, using 2 columns: "infants" and "toddlers". We have officially "disaggregated" our dataset.

And, by showing our disaggregation in extra columns, our dataset is now Wide. Why? Consider what it might look like if we continued adding age groups:

```
| year | infants | toddlers | kids | teenagers | etc... |
```

It's getting wider and wider. So "Wide" refers to what happens when you disaggregate your dataset: it gets wider.

You can probably guess what happens in the Long format... That's right: it's gets longer. How does this work? First we have to add a column for the measure itself -- in this case, "age".

```
| year | age | value |
| 2010 |     | 0.9   |
| 2011 |     | 1.0   |
| 2012 |     | 1.1   |
| 2013 |     | 1.0   |
| 2014 |     | 1.5   |
| 2015 |     | 1.4   |
```

Now we start filling in the "age" values, and add rows as needed.

```
| year | age      | value |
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
```

When we continue adding rows for toddlers, kids, etc, the dataset continues to get longer, but never gets any wider. Hence, we call this the Long format.

## Differences in practice

Now that we have defined Wide versus Long, how are they different in practice? Why would you choose one over the other?

### Difference #1: Clarity at a glance

One area where the Wide format can have an edge is clarity at a glance. Look at these two datasets and observe which is clearer:

Wide format:
```
| year | infants | toddlers |
| 2010 | 0.9     | 1.1      |
| 2011 | 1.0     | 1.2      |
| 2012 | 1.1     | 1.3      |
| 2013 | 1.0     | 1.2      |
| 2014 | 1.5     | 1.7      |
| 2015 | 1.4     | 1.6      |
```

Long format:
```
| year | age      | value |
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
```

The Wide format is the clear winner here.

#### On the other hand...

What if, however, there are 10 different age groups? Or 20? Or 100? As the dataset gets more and more "disaggregated", the "clarity at a glance" benefit is not such a clear win for Wide. See this example:

```
| year | 0 to 4     | 5 to 9     | 10 to 14   | 15 to 19   | 20 to 24   | 25 to 29   | 30 to 34   | 35 to 39   | 40 to 44   | 45 to 49   | 50 to 54   | 55 to 59   | 60 to 64   | 65 to 69   | 70 to 74   | 75 to 79   | 80 to 84   | 85 to 89   | 90 to 94   | 95 to 99   |
| 2010 | 1.9        | 1.4        | 1.6        | 1.3        | 1.2        | 1.9        | 1.3        | 1.2        | 1.6        | 1.3        | 1.9        | 1.4        | 1.6        | 1.3        | 1.2        | 1.9        | 1.3        | 1.2        | 1.6        | 1.3        |
| 2011 | 2.9        | 1.7        | 1.1        | 1.7        | 1.4        | 1.8        | 1.1        | 1.2        | 1.7        | 1.1        | 2.9        | 1.7        | 1.1        | 1.7        | 1.4        | 1.8        | 1.1        | 1.2        | 1.7        | 1.1        |
| 2012 | 0.9        | 1.2        | 1.0        | 1.2        | 1.5        | 1.7        | 1.0        | 1.3        | 1.8        | 1.5        | 0.9        | 1.2        | 1.0        | 1.2        | 1.5        | 1.7        | 1.0        | 1.3        | 1.8        | 1.5        |
| 2013 | 4.9        | 1.8        | 1.9        | 1.0        | 1.7        | 1.4        | 1.2        | 1.3        | 1.9        | 1.7        | 4.9        | 1.8        | 1.9        | 1.0        | 1.7        | 1.4        | 1.2        | 1.3        | 1.9        | 1.7        |
| 2014 | 3.9        | 1.9        | 1.4        | 1.0        | 1.8        | 1.3        | 1.3        | 1.4        | 1.0        | 1.8        | 3.9        | 1.9        | 1.4        | 1.0        | 1.8        | 1.3        | 1.3        | 1.4        | 1.0        | 1.8        |
| 2015 | 2.9        | 1.2        | 1.2        | 1.9        | 1.9        | 1.2        | 1.4        | 1.4        | 1.1        | 1.3        | 2.9        | 1.2        | 1.2        | 1.9        | 1.9        | 1.2        | 1.4        | 1.4        | 1.1        | 1.3        |
```

It's not that the Long format would be any better - it's just that the dataset has become too complicated for any human's glance to realistically handle.

### Difference #2: Machine-friendliness

Whereas the "clarity at a glance" difference was important to humans, we'll now turn our attention to the needs of the machines... Ultimately your dataset is going to processed by some code somewhere, so "machine-friendliness" is important. And here, the Long fomat has an edge.

This edge is more clear when the dataset gets "disaggregated" by 2 or more measures. For example, what if we also measured by gender? Using the Wide format, it might look like this:

```
| year | infants | toddlers | female | male   |
| 2010 | 0.9     | 1.1      | 1.2    | 0.8    |
| 2011 | 1.0     | 1.2      | 1.3    | 0.9    |
| 2012 | 1.1     | 1.3      | 1.4    | 1.0    |
| 2013 | 1.0     | 1.2      | 1.3    | 0.9    |
| 2014 | 1.5     | 1.7      | 1.8    | 1.4    |
| 2015 | 1.4     | 1.6      | 1.7    | 1.3    |
```

As a human, you can look at that and intuitively know that "infants" and "toddlers" are age groups, while "female" and "male" are genders. But machines just see 4 equally arbitrary words: "infants", "toddlers", "female", and "male" - with no clear reason to group them in any way.

Now, what if the dataset was in the Long format?

```
| year | age      | gender | value |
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

```

In this Long format, a machine doesn't need to make any intuitive leaps. Simply by looking at the column names, a machine can clearly see that "infants" and "toddlers" belong to the "age" group, while "female" and "male" belong to the "gender" group.

#### On the other hand...

It should be mentioned, though, that the Wide format can theoretically be tweaked to give more information to machines, by adopting a naming convention in the columns. For example:

```
| year | age:infants | age:toddlers | gender:female | gender:male |
| 2010 | 0.9         | 1.1          | 1.2           | 0.8         |
| 2011 | 1.0         | 1.2          | 1.3           | 0.9         |
| 2012 | 1.1         | 1.3          | 1.4           | 1.0         |
| 2013 | 1.0         | 1.2          | 1.3           | 0.9         |
| 2014 | 1.5         | 1.7          | 1.8           | 1.4         |
| 2015 | 1.4         | 1.6          | 1.7           | 1.3         |
```

In this way, a machine can be "told" which group each column belongs to. This does make "wide" even wider, however. And it does require that the machine be configured to recognize this naming convention.

### Difference #3: Adding new data

Having looked separately at the needs of humans and the needs of machines... we'll now look at a sort of combination: how we (humans) add new data on our computers (machines). The Long format has an advantage here. Before proceeding though, a bit of background on computer files.

The most common way to split up a computer file is by "lines" -- also known as "a bunch of text ending with a line break". Because of this fact, just about any computer software that helps with editing files will be pretty obsessed with lines. For example, revisioning software (like Git) will compare revisions on a line-by-line basis. And spreadsheet software (like Excel will treat each line as a "row".

Now back to the Long format's advantge... The reason for this advantage is simple: adding new data is literally adding new lines to the file. For example, imagine you are starting with this Long dataset:

```
| year | age      | gender | value |
| 2010 | infants  |        | 0.9   |
| 2011 | infants  |        | 1.0   |
```

Now imagine you want to add some data on females in 2010. You would simply add 1 new line, like so:

```
| year | age      | gender | value |
| 2010 | infants  |        | 0.9   |
| 2011 | infants  |        | 1.0   |
| 2010 |          | female | 1.2   |
```

Now let's back up and imagine that we had started with the same data, but in a Wide format:

```
| year | infants | female |
| 2010 | 0.9     |        |
| 2011 | 1.0     |        |
```

Adding data on females in 2010 involves changing an existing line, like so:

```
| year | infants | female |
| 2010 | 0.9     | 1.2    |
| 2011 | 1.0     |        |
```

Let's take some time to discuss the difference here. In the Long format, we added a new line. And in the Wide format, we changed an existing line.

Big deal? Well, yes, but not at first. As far as the actual data change goes, there is no obvious advantage. It's just as easy to change an existing line (Wide format) as it is to add a new line (Long format). In fact, adding the new line was slightly more trouble, because we had to type the year ("2010") again.

So where is this advantage for the Long format? It's in the review process. After you make the change, there will always be some review process, even if it's just you, proofing the change you just made. In this review process, it's easier to review a *new* line than it is to review a change to an existing line.

Take, for example, the reporting of revisioning software like Git. When asked to show how a file changed, Git will give a list of lines that were removed, and a list of lines that were added. (Git uses the "-" and "+" symbols to indicate these, respectively.)

So in the Wide case, of changing an exisitng line, Git will report this:

```
-   | 2010 | 0.9     |        |
+   | 2010 | 0.9     | 1.2    |
```

To translate what Git is reporting into English: "the line *without* the "1.2" was removed, and the line *with* the "1.2" was added."

Now this may seem perfectly clear in this case, but what if there were 100 columns of data? Imagine scanning 100 columns of values to find that *one* value that changed... This would not be quite as easy.

So the takeaway is: as the number of columns in a Wide dataset increases, it becomes harder to review the changes.

Contrast this with the situation in a Long dataset. As mentioned above, in a Long dataset, you are not changing an existing line -- instead you're adding a new line. So in the review phase, the report from revisioning software would be something like:

```
+    | 2010 |      | female   | 1.2    |
```

There are no changes to compare, or columns to scan -- only a completely new line. You (or the reviewer) will simply confirm that the new line was added correctly.

#### On the other hand...

User-interfaces for revisioning software (like Git) are constantly improving, which could make the Long format's advantage here negligible. For example, Github.com, a popular web interface for using Git, tries to actually highlight the text within each line that changed. This makes it much easier to review changed files on Github.com.

### Difference #4: True disaggregation

Our previous examples showing "disaggregation" were overly simplified for the sake of argument, but now we should examine a truly disaggregated dataset. By "truly disaggregated" I mean this: a dataset that includes both aggregated and disaggregated value at each level.

For example, a dataset with statistics for "infants" and "toddlers" is incomplete, if it doesn't also have statistics for the population as a whole. And simply adding statistics for "male" and "female" is not enough, without also adding statistics for "male infants", "male toddlers", "female infants", and "female toddlers".

As you might imagine, achieving this level of completeness in a dataset's disaggregation will look quite different, depending on whether you're using Long or Wide format. The Long format has an edge here, in what could be seen as a corollary of the "On the other hand..." in difference #1: If increased disaggregation makes Wide get wider, then this so-called "true disaggregation" will make Wide get *exponentially* wider.

Let's revisit our Wide example from above.

```
| year | infants | toddlers | female | male   |
| 2010 | 0.9     | 1.1      | 1.2    | 0.8    |
| 2011 | 1.0     | 1.2      | 1.3    | 0.9    |
| 2012 | 1.1     | 1.3      | 1.4    | 1.0    |
| 2013 | 1.0     | 1.2      | 1.3    | 0.9    |
| 2014 | 1.5     | 1.7      | 1.8    | 1.4    |
| 2015 | 1.4     | 1.6      | 1.7    | 1.3    |
```

Now let's "complete" its disaggregation with extra columns.

```
| year | total | infants | toddlers | female | male | female infants | female toddlers | male infants | male toddlers |
| 2010 | 1.0   | 0.9     | 1.1      | 1.2    | 0.8  | 0.9            | 1.1             | 1.2          | 0.8           |
| 2011 | 1.1   | 1.0     | 1.2      | 1.3    | 0.9  | 1.0            | 1.2             | 1.3          | 0.9           |
| 2012 | 1.0   | 1.1     | 1.3      | 1.4    | 1.0  | 0.9            | 1.1             | 1.2          | 0.8           |
| 2013 | 1.1   | 1.0     | 1.2      | 1.3    | 0.9  | 1.0            | 1.2             | 1.3          | 0.9           |
| 2014 | 1.0   | 1.5     | 1.7      | 1.8    | 1.4  | 0.9            | 1.1             | 1.2          | 0.8           |
| 2015 | 1.2   | 1.4     | 1.6      | 1.7    | 1.3  | 1.1            | 1.3             | 1.4          | 1.0           |
```

We've gone from 4 columns to 9. You can imagine how dramatically wider it would get as the number of age groups increases.

By contrast, with the Long format the width remains constant. But as before, new rows are added. Starting with the Long example from Difference #2 above (which had 24 rows) we add 30 new rows.

```
| year | age      | gender | value |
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
```

Notice the first set of rows above, with blank values for both "age" and "gender". This corresponds to the "total" column in the Wide example. So, in a Long data set, a blank column means "all".
