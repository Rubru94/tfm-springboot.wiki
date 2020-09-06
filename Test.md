Regarding the test coverage of the application, some [test batteries](https://github.com/Rubru94/tfm-springboot/tree/master/src/test/java/tfm/springboot) have been proposed that share functionality, but have different nature of execution.

- [Integration tests](https://github.com/Rubru94/tfm-springboot/blob/master/src/test/java/tfm/springboot/mockmvc/ControllerIntegrationTest.java) using ***MockMVC***

- [E2E tests](https://github.com/Rubru94/tfm-springboot/blob/master/src/test/java/tfm/springboot/restassured/ControllerE2ETest.java) with ***Restassured***

- [Unit tests](https://github.com/Rubru94/tfm-springboot/blob/master/src/test/java/tfm/springboot/unitTest/ControllerUnitTest.java)


***

Moreover, tests of use of the application are also carried out: