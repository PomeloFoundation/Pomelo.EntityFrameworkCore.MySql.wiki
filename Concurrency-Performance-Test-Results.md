## Test Information

| Description | Value |
|---|---|
| Date | May 6, 2017 |
| Methodology | Run 3 iterations of each test and take the fastest time. Max Pool Size=1000 |
| Hardware | Intel i5-6600K (4 cores), 32GB RAM |
| MySQL Version | 5.7.18 |
| Test Script Commit | [e18175f3585969c15de3838c8d0967c9bf5e7afc](https://github.com/PomeloFoundation/Pomelo.EntityFrameworkCore.MySql/blob/e18175f3585969c15de3838c8d0967c9bf5e7afc/test/Pomelo.EntityFrameworkCore.MySql.PerfTests/Commands/TestPerformanceCommand.cs) |
| Pomelo.EntityFrameworkCore.MySql Version | 1.1.2 |
| SapientGuardian.EntityFrameworkCore.MySql Version | 7.1.23 |

Note: Could not get MySql.Data.EntityFrameworkCore 7.0.7-m61 to work with tests.  Hit exceptions when trying to run tests.  It has been omitted from the results.

## Results

All test values are in Seconds.

<table>
<tr><th>&nbsp;</th><th colspan="3">10 Concurrent Connections</th><th colspan="3">100 Concurrent Connections</th><th colspan="3">1000 Concurrent Connections</th></tr>
<tr><td></td><td>Pomelo</td><td>Sapient</td><td>Speedup</td><td>Pomelo</td><td>Sapient</td><td>Speedup</td><td>Pomelo</td><td>Sapient</td><td>Speedup</td></tr>
<tr><td>1x Insert</td><td>0.015</td><td>0.085</td><td>469.25%</td><td>0.09</td><td>0.82</td><td>797.80%</td><td>0.46</td><td>8.22</td><td>1675.95%</td></tr>
<tr><td>10x Insert</td><td>0.166</td><td>0.759</td><td>357.17%</td><td>0.50</td><td>7.44</td><td>1386.84%</td><td>2.40</td><td>78.04</td><td>3149.25%</td></tr>
<tr><td>100x Insert</td><td>1.977</td><td>7.928</td><td>301.09%</td><td>3.20</td><td>70.62</td><td>2105.84%</td><td>25.94</td><td></td><td></td></tr>
<tr><td>1x Select</td><td>0.005</td><td>0.005</td><td>0.35%</td><td>0.05</td><td>0.05</td><td>-4.80%</td><td>0.43</td><td>0.49</td><td>14.26%</td></tr>
<tr><td>10x Select</td><td>0.041</td><td>0.046</td><td>10.30%</td><td>0.19</td><td>0.23</td><td>22.18%</td><td>1.68</td><td>2.39</td><td>42.57%</td></tr>
<tr><td>100x Select</td><td>0.281</td><td>0.266</td><td>-5.47%</td><td>2.40</td><td>3.96</td><td>64.92%</td><td>19.69</td><td></td><td></td></tr>
<tr><td>1x Sleep</td><td>0.006</td><td>0.017</td><td>201.49%</td><td>0.03</td><td>0.23</td><td>663.83%</td><td>0.23</td><td>2.49</td><td>974.90%</td></tr>
<tr><td>10x Sleep</td><td>0.046</td><td>0.214</td><td>366.85%</td><td>0.16</td><td>2.37</td><td>1414.69%</td><td>1.24</td><td>18.83</td><td>1422.89%</td></tr>
<tr><td>100x Sleep</td><td>0.385</td><td>2.311</td><td>499.64%</td><td>1.27</td><td>18.31</td><td>1344.41%</td><td>15.09</td></tr>
</table>