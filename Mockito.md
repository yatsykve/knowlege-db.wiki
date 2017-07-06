##Unit tests. Mockito  

1. [AssertThat syntax](https://objectpartners.com/2013/09/18/the-benefits-of-using-assertthat-over-other-assert-methods-in-unit-tests/)  

    | Old syntax                             | New Syntax                                 |  
    | ---                                    | ---                                        |  
    | assertEquals(“expected”, “actual”);    | assertThat(“actual”, is(“expected”));      |  
    | assertNotEquals(“expected”, “actual”); | assertThat(“actual”, is(not(“expected”))); |  
    | assertNull(value);                     | assertThat(actual, nullValue());           |  
    | assertNotNull(value);                  | assertThat(actual, notNullValue());        |  
    | assertTrue(1 > 3);                     | assertThat(1, greaterThan(3));             |  
    | assertTrue(“abc”.contains(“d”));       | assertThat(“abc”, containsString(“d”));    |  

1. Argument Captor  
    ```java  
    @Captor  
    private ArgumentCaptor<Account> accountCaptor;  
  
    @Test  
    public void testSaveAccount() {  
        AccountRO accountRO = new AccountRO();  
      
        myHandler.start(accountRO);  
     
        verify(accountDao, times(1)).saveAccount(accountCaptor.capture());  
        Account account = accountCaptor.getValue(); // last value that was captured  
        //or if times > 1  
        List<Account> accounts = accountCaptor.getAllValues(); // all captured values  
        //some Asserts  
    }  
    ```  
  
1. Exception expectation (not relevant for JUnit5)  
If you can use JUnit 4.7, you can use the ExpectedException Rule.  
    
    ```java
    @RunWith(MockitoJUnitRunner.class)
    public class MyHandlerTest {

        @InjectMocks
        private MyHandler myHandler;

        @Rule
        public final ExpectedException exception = ExpectedException.none();

        @Test
        public void testMethodWithException() throws Exception {
            doThrow(new Exception("Exception message")).when(accountParser).foo();
            exception.expectMessage("Exception message");
            exception.expect(Exception.class);

            myHandler.methodWithException();
        }
    }
    ```  
    This is much better than `@Test(expected=Exception.class)` because the test will fail if `Exception` is thrown before `myHandler.methodWithException()`.  
See [this article](http://www.infoq.com/news/2009/07/junit-4.7-rules) for details  

1. Logger Captor  
    ```java  
    @Mock  
    private Appender mockAppender;  
    @Captor  
    private ArgumentCaptor<LoggingEvent> captorLoggingEvent;  
  
    @Before  
    public void setup() {  
        LogManager.getRootLogger().addAppender(mockAppender);  
    }  
  
    @After  
    public void teardown() {  
        LogManager.getRootLogger().removeAppender(mockAppender);  
    }  
  
    @Test  
    public void testMethodWithException() throws Exception {  
        doThrow(new Exception()).when(accountParser).foo();  
  
        myHandler.methodWithException();  
  
        verify(mockAppender, times(1)).doAppend(captorLoggingEvent.capture());  
        LoggingEvent loggingEvent = captorLoggingEvent.getValue();  
        assertThat(loggingEvent.getLevel(), is(Level.FATAL));  
        assertThat(loggingEvent.getRenderedMessage(), is("java.lang.Exception"));  
    }  
    ```  

1. doAnswer  
    ```java
    @Test  
    public void testStart() {  
        AccountRO accountRO = new AccountRO();  
        accountRO.setId(45);  
  
        doAnswer(new Answer() {  
            public Void answer(InvocationOnMock invocationOnMock) throws Throwable {  
                Object[] args = invocationOnMock.getArguments();  
                AccountRO accountRO = (AccountRO) args[0];  
                accountRO.setId(125);  
                return null;  
            }  
        }).when(accountParser).convertAccountRO(accountRO);  
  
        myHandler.convert(accountRO);  
    }  
    ```

1. 