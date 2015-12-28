------------------------------------------------------------------------

Prose, prose, prose.

Value table:

|  x  | trim(x, "value", lo=2, hi=4) | trim(x, "value", lo=2) | trim(x, "value", hi=4) |
|:---:|:----------------------------:|:----------------------:|:----------------------:|
|  1  |               2              |            2           |            1           |
|  2  |               2              |            2           |            2           |
|  3  |               3              |            3           |            3           |
|  4  |               4              |            4           |            4           |
|  5  |               4              |            5           |            4           |

    ## Warning: package 'pander' was built under R version 3.2.3

     row col

[1,] 4 1 [2,] 5 1 [3,] 4 2 [4,] 5 2 [5,] 4 3 [6,] 5 3 [7,] 4 4 [8,] 5 4

<table>
<caption>Table continues below</caption>
<colgroup>
<col width="5%" />
<col width="43%" />
<col width="33%" />
</colgroup>
<thead>
<tr class="header">
<th align="center">x</th>
<th align="center">trim(x, &quot;value&quot;, lo=2, hi=4)</th>
<th align="center">trim(x, &quot;value&quot;, lo=2)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="center">1</td>
<td align="center">2</td>
<td align="center">2</td>
</tr>
<tr class="even">
<td align="center">2</td>
<td align="center">2</td>
<td align="center">2</td>
</tr>
<tr class="odd">
<td align="center">3</td>
<td align="center">3</td>
<td align="center">3</td>
</tr>
<tr class="even">
<td align="center">4</td>
<td align="center">4</td>
<td align="center">4</td>
</tr>
<tr class="odd">
<td align="center">5</td>
<td align="center">4</td>
<td align="center">5</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col width="33%" />
</colgroup>
<thead>
<tr class="header">
<th align="center">trim(x, &quot;value&quot;, hi=4)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="center">1</td>
</tr>
<tr class="even">
<td align="center">2</td>
</tr>
<tr class="odd">
<td align="center">3</td>
</tr>
<tr class="even">
<td align="center">4</td>
</tr>
<tr class="odd">
<td align="center">4</td>
</tr>
</tbody>
</table>

Percentile table:

|     |       x       | trim(x, "percentile", lo=.1, hi=.9) | trim(x, "percentile", lo=.1) | trim(x, "percentile", hi=.9) |
|-----|:-------------:|:-----------------------------------:|:----------------------------:|:----------------------------:|
|     |  Min. : 1.00  |             **Min. :1.367**             |         Min. : 1.367         |          Min. :1.000         |
|     | 1st Qu.: 3.25 |            1st Qu.:3.250            |        1st Qu.: 3.250        |         1st Qu.:3.250        |
|     | Median : 5.50 |            Median :5.500            |        Median : 5.500        |         Median :5.500        |
|     |  Mean : 5.50  |             Mean :5.500             |         Mean : 5.537         |          Mean :5.463         |
|     | 3rd Qu.: 7.75 |            3rd Qu.:7.750            |        3rd Qu.: 7.750        |         3rd Qu.:7.750        |
|     |  Max. :10.00  |             Max. :9.633             |         Max. :10.000         |          Max. :9.633         |
