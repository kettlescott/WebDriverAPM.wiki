This is an annotation based agent which is able to collect runtime information of Webdriver , then later send to an analyzer which is able to generate a topology for a webdriver test.

currently , 4 java based annotations provided

**@TraceAction** will trace user actions , like clicking , selecting.

**@TraceTestNGBeforeAgent** will trace testNG @BeforeMethod

**@TraceTestNGAfterAgent** will trace testNG  @AfterMethod
  ********
**@TracePage** will trace page objects creation

after a test complete , the runtime analyzer will create a topology for the test.
![topology](https://github.com/kettlescott/WebDriverAPM/blob/master/topology.PNG)
<img src="hhttps://github.com/kettlescott/WebDriverAPM/blob/master/topology.PNG" width="48">

The  test topology shows the request/response time switching from one page to another .

Also, from the topology you can visualize a test and measure your test performance or performance of AUT
