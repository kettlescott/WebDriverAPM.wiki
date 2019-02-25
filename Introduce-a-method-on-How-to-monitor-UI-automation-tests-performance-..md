## Problems we are facing

We were told that managers are not happy with the performance of our UI automation suite , they wanted us to optimize the current suite and made it run fast. 

We actually realized the issue and we found as the suite is getting bigger and bigger , it requires more time to complete.

The the solution we were using is to distribute tests to different remote workers by leveraging Docker + Selenium Hub.

Unfortunately, managers were still not happy with the solution and wanted us to design a better solution for the problem .

We finally decided to analyze each individual test and tried to find out bottlenecks . 

## Reasons for these problem
We found three main reasons for our suite's slowness.

1. An automation test is slow, this is due to data structures /algorithms / synchronization strategies our test developers 
   selected.

2. Application under test has performance issues. we found some tests were already optimized but still have 
   performance problems . However, after we manually check our AUT and we found out the application we test is not salable and  has performance issues .

3. Duplicated / Similar tests found, we found some tests ' steps are pretty similar, if we 
   could remove or merge some tests, then our test suite would become smaller.   


## How we resolve the problems ?
 We have designed a Automation Performance Monitor System which is able to monitor our automation tests performance and find similarities between tests.

The system has two components.

1. Agent 

2. Analyzer 

## Agent 

The agent we developed is an annotation based agent which is able to collect runtime information of Webdriver , then later send to an analyzer to generate a topology graph for an UI automation test.

currently , 4 java based annotations provided

**@TraceAction** will trace user actions , like clicking , selecting.

**@TraceTestNGBeforeAgent** will trace testNG @BeforeMethod

**@TraceTestNGAfterAgent** will trace testNG  @AfterMethod

**@TracePage** will trace page objects creation

## Analyzer

After a test completed ,the information collected from our agent will be sent to an analyzer server which will create a topology for the test.
![](https://github.com/kettlescott/WebDriverAPM/blob/master/testTopology.png)

The  test topology shows the request/response time switching from one page to another page .

![](https://github.com/kettlescott/WebDriverAPM/blob/master/statistics.png)

We give every test a time based threshold value and if one of operations of an automation test consume time cost more than our predefined threshold value, then the color of the edge will be changed to red

When an edge's color is red , it indicates there are some potential performance issues happening.

The dashed line shows that there is a Strongly Connected Component in the topology , if we can remove these Strongly 
Connected Component then we can highly improve the efficiency of a test


## Test Topology
 A test topology is actually a Weighted Directed Graph and cost is the request/response time switching from one page to another page 


## Why we need to know similarities of two automation scripts ?
1. We can identify and remove duplicated automation tests. 
2. We can merge two similar automation tests into one test.

We actually can benefit more if we know similarities of two automation tests.

## How to find similarities between two automation scripts ? 
Because a automation test is mapped to a Weighted Directed Graph , then finding similarities will become finding similarities between two Weighted Directed Graphs .

We developed a Directed Graph Similarity Algorithm based on GED (Graph Edit Distance). with the help of the algorithm , we can easily identify the similarities of two automation scripts .

You can find code from here [GraphEditDistance](https://github.com/kettlescott/GraphEditDistance/tree/master/src/main/java/com/automation)

## Grouping Tests into different Business Groups based on GED.
For every single test graph, we will treat it as a singer component in a 
undirected graph, we will need to group different test graphs based on their GED values.
By building an adjacency matrix /adjacency list, we can find all connected components in an undirected graph. 





## What benefits we have acquired through the System.

We have been using the System for a while and found some tests performance issue based on test topology graphs. 

We also found heaps of test which have similar test steps .

By removing/merging similar tests , the total number of our tests have been decreased by 20% and total runtime has been decreased by 30%.






