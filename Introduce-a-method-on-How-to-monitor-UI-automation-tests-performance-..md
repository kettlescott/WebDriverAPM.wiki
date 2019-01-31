## Problems we are facing

## Reasons for these problems

## How we resolve the problems ?


## Agent 

the agent we developed is an annotation based agent which is able to collect runtime information of Webdriver , then later send to an analyzer which is able to generate a topology for a Webdriver test.

currently , 4 java based annotations provided

**@TraceAction** will trace user actions , like clicking , selecting.

**@TraceTestNGBeforeAgent** will trace testNG @BeforeMethod

**@TraceTestNGAfterAgent** will trace testNG  @AfterMethod

**@TracePage** will trace page objects creation

## Analyzer

After a test complete ,the information collected from our agent will be sent to the test analyzer service which will create a topology for the test.
![](https://github.com/kettlescott/WebDriverAPM/blob/master/testTopology.png)

The  test topology shows the request/response time switching from one page to another page .

![](https://github.com/kettlescott/WebDriverAPM/blob/master/statistics.png)

Also, from the topology you can visualize a test and measure your test performance or performance of AUT

## Test Topology
 A test topology is actually a Weighted Directed Graph and cost is the request/response time switching from one page to another page 


## Why we need to know similarities of two automation scripts ?
1. We can identify and remove duplicated automation tests 
2. We can merge two similar automation tests into one test.
We actually can benefit more than above two points if we know similarities of two automation tests.

## How to find similarities between two automation scripts ? 
Because a automation test is mapped to a Weighted Directed Graph , then finding similarities will become finding similarities between two Weighted Directed Graphs .

We developed a Directed Graph Similarity Algorithm based on GED (Graph Edit Distance). with the help of the algorithm , we can easily identify the similarities of two automation scripts .






