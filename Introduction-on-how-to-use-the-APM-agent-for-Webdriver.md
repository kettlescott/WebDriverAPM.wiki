This is an annotation based agent which is able to collect runtime information of Webdriver , then later send to an analyzer which is able to generate a topology for a webdriver test.

currently , 4 java based annotations provided

**@TraceAction** will trace user actions , like clicking , selecting.

**@TraceTestNGBeforeAgent** will trace testNG @BeforeMethod

**@TraceTestNGAfterAgent** will trace testNG  @AfterMethod

**@TracePage** will trace page objects creation

after a test complete , the test analyzer service will create a topology for the test.
![](https://github.com/kettlescott/WebDriverAPM/blob/master/testTopology.png)

The  test topology shows the request/response time switching from one page to another .


<a href="url"><img src="https://github.com/kettlescott/WebDriverAPM/blob/master/statistics.png" align="left" height="800" width="600" ></a>

Also, from the topology you can visualize a test and measure your test performance or performance of AUT
