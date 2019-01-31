This is an annotation based agent which is able to collect runtime information of Webdriver , then later send to an analyzer which is able to generate a topology for a webdriver test.

currently , 4 java based annotations provided

**@TraceAction** will trace user actions , like clicking , selecting.

**@TraceTestNGBeforeAgent** will trace testNG @BeforeMethod

**@TraceTestNGAfterAgent** will trace testNG  @AfterMethod

**@TracePage** will trace page objects creation

after a test complete , the test analyzer service will create a topology for the test.
![](https://github.com/kettlescott/WebDriverAPM/blob/master/testTopology.png)

The  test topology shows the request/response time switching from one page to another .

![](https://github.com/kettlescott/WebDriverAPM/blob/master/statistics.png)

Also, from the topology you can visualize a test and measure your test performance or performance of AUT

I also developed a Directed Graph Similarity Algorithm based on GED (Graph Edit Distance). with the help of the algorithm , we can easily identify the similarities of two automation scripts .

## Why we need to know similarities of two automation scripts ?
1. We can identify duplicate tests 
2. We can merge two similar tests into on test.

We actually can benefit more than above two points if know we automation tests similarities.



