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

<table>
<colgroup>
<col width="27%" />
<col width="12%" />
<col width="8%" />
<col width="11%" />
<col width="11%" />
<col width="11%" />
</colgroup>
<thead>
<tr class="header">
<th align="center"> </th>
<th align="center">mpg</th>
<th align="center">cyl</th>
<th align="center">disp</th>
<th align="center">hp</th>
<th align="center">drat</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="center"><strong>Mazda RX4</strong></td>
<td align="center"><strong>21</strong></td>
<td align="center">6</td>
<td align="center"><strong>160</strong></td>
<td align="center"><strong>110</strong></td>
<td align="center">3.9</td>
</tr>
<tr class="even">
<td align="center"><strong>Mazda RX4 Wag</strong></td>
<td align="center"><strong>21</strong></td>
<td align="center">6</td>
<td align="center"><strong>160</strong></td>
<td align="center"><strong>110</strong></td>
<td align="center">3.9</td>
</tr>
<tr class="odd">
<td align="center"><strong>Datsun 710</strong></td>
<td align="center"><strong>22.8</strong></td>
<td align="center">4</td>
<td align="center"><strong>108</strong></td>
<td align="center"><strong>93</strong></td>
<td align="center">3.85</td>
</tr>
</tbody>
</table>

Percentile table:

|     |       x       | trim(x, "percentile", lo=.1, hi=.9) | trim(x, "percentile", lo=.1) | trim(x, "percentile", hi=.9) |
|-----|:-------------:|:-----------------------------------:|:----------------------------:|:----------------------------:|
|     |  Min. : 1.00  |             Min. :1.367             |         Min. : 1.367         |          Min. :1.000         |
|     | 1st Qu.: 3.25 |            1st Qu.:3.250            |        1st Qu.: 3.250        |         1st Qu.:3.250        |
|     | Median : 5.50 |            Median :5.500            |        Median : 5.500        |         Median :5.500        |
|     |  Mean : 5.50  |             Mean :5.500             |         Mean : 5.537         |          Mean :5.463         |
|     | 3rd Qu.: 7.75 |            3rd Qu.:7.750            |        3rd Qu.: 7.750        |         3rd Qu.:7.750        |
|     |  Max. :10.00  |             Max. :9.633             |         Max. :10.000         |          Max. :9.633         |
