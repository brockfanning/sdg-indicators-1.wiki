Previously in this series:
* [[Wide vs Tidy 1: SDG datasets]]
* [[Wide vs Tidy 2: Human readability]]
* [[Wide vs Tidy 3: Machine readability]]

Having looked separately at the needs of humans and the needs of machines, we'll now look at a combination: how we (humans) add new data on our computers (machines). The Tidy format has an advantage here, mostly because of the way that "version control" software typically works. Before proceeding though, a bit of background on computer files.

The most common way to split up a computer file is by "lines": text ending with a line break. Because of this fact, just about any computer software that helps with editing files will be pretty obsessed with lines. For example, version control software (like Git) will compare revisions on a line-by-line basis. And spreadsheet software (like Excel) will treat each line as a "row".

The reason for the Tidy format’s advantage here is simple: adding new data means adding new lines to the file. For example, imagine you are starting with this Tidy dataset:

| year | age      | gender | value |
| ---  | ---      | ---    | ---   |
| 2010 | infants  |        | 0.9   |
| 2011 | infants  |        | 1.0   |

Imagine you want to add some data on females in 2010. You would simply add 1 new line, like so:

| year | age      | gender | value |
| ---  | ---      | ---    | ---   |
| 2010 | infants  |        | 0.9   |
| 2011 | infants  |        | 1.0   |
| 2010 |          | female | 1.2   |

Now let's back up and imagine that we had started with the same data, but in a Wide format:

| year | infants | female |
| ---  | ---     | ---    |
| 2010 | 0.9     |        |
| 2011 | 1.0     |        |

Adding data on females in 2010 involves changing an existing line, like so:

| year | infants | female |
| ---  | ---     | ---    |
| 2010 | 0.9     | 1.2    |
| 2011 | 1.0     |        |

Let's take some time to discuss the difference here. In the Tidy format, we added a new line. And in the Wide format, we *changed* an existing line.

As far as the actual data change goes, there is no obvious advantage. It's just as easy to change an existing line (Wide format) as it is to add a new line (Tidy format). In fact, adding the new line was slightly more trouble, because we had to type the year ("2010") again.

So where is this advantage for the Tidy format? It's in the review process. After you make the change, there will always be some review process. In this review process, it's easier to review a *new* line than it is to review a *changed* line.

Take, for example, the reporting of version control software like Git. When asked to show how a file changed, Git will give a list of lines that were removed, and a list of lines that were added. (Git uses the "-" and "+" symbols to indicate these, respectively.)

So in the Wide case, of changing an existing line, Git will report this:

```
-   2010, 0.9
+   2010, 0.9, 1.2
```

To translate what Git is reporting into English: "the line without the "1.2" was removed, and the line with the "1.2" was added."

Now this may seem reasonably clear in this case, but what if there were 100 columns of data? Imagine scanning 100 columns of values to find that one value that changed. This would not be quite as easy. As the number of columns in a Wide dataset increases, it becomes harder to review the changes.

Contrast this with the situation in a Tidy dataset. As mentioned above, in a Tidy dataset, you are not changing an existing line -- instead you're adding a new line. So in the review phase, the report from version control software would be something like:

```
+   2010, female, 1.2
```

There are no changes to compare, or columns to scan -- only a completely new line. You (or the reviewer) will simply confirm that the new line was added correctly.

## On the other hand...

User-interfaces for version control software like Git are constantly improving, which could make the Tidy format's advantage here negligible. For example, Github.com, a popular web interface for using Git, tries to actually highlight the text within each line that changed. This makes it much easier to review changed files on Github.com.

Next in this series:
* [[Wide vs Tidy 5: Disaggregation]]
* [[Wide vs Tidy 6: Questions and conclusions]]
