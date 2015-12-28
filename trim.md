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
<caption>Table continues below</caption>
<colgroup>
<col width="8%" />
<col width="45%" />
<col width="37%" />
</colgroup>
<thead>
<tr class="header">
<th align="left">x</th>
<th align="left">trim(x, &quot;value&quot;, lo=2, hi=4)</th>
<th align="left">trim(x, &quot;value&quot;, lo=2)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><p>1</p></td>
<td align="left"><pre><code>        **2**</code></pre></td>
<td align="left"><pre><code>     **2**</code></pre></td>
</tr>
<tr class="even">
<td align="left"><p>2</p></td>
<td align="left"><pre><code>          2</code></pre></td>
<td align="left"><pre><code>       2</code></pre></td>
</tr>
<tr class="odd">
<td align="left"><p>3</p></td>
<td align="left"><pre><code>          3</code></pre></td>
<td align="left"><pre><code>       3</code></pre></td>
</tr>
<tr class="even">
<td align="left"><p>4</p></td>
<td align="left"><pre><code>          4</code></pre></td>
<td align="left"><pre><code>       4</code></pre></td>
</tr>
<tr class="odd">
<td align="left"><p>5</p></td>
<td align="left"><pre><code>        **4**</code></pre></td>
<td align="left"><pre><code>       5</code></pre></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col width="37%" />
</colgroup>
<thead>
<tr class="header">
<th align="left">trim(x, &quot;value&quot;, hi=4)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><pre><code>       1</code></pre></td>
</tr>
<tr class="even">
<td align="left"><pre><code>       2</code></pre></td>
</tr>
<tr class="odd">
<td align="left"><pre><code>       3</code></pre></td>
</tr>
<tr class="even">
<td align="left"><pre><code>       4</code></pre></td>
</tr>
<tr class="odd">
<td align="left"><pre><code>     **4**</code></pre></td>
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
