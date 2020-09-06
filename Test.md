Regarding the test coverage of the application, some [test batteries](https://github.com/Rubru94/tfm-springboot/tree/master/src/test/java/tfm/springboot) have been proposed that share functionality, but have different nature of execution.

- [Integration test](https://github.com/Rubru94/tfm-springboot/blob/master/src/test/java/tfm/springboot/mockmvc/ControllerIntegrationTest.java) using ***MockMVC***

- [E2E test](https://github.com/Rubru94/tfm-springboot/blob/master/src/test/java/tfm/springboot/restassured/ControllerE2ETest.java) with ***Restassured***

- [Unit test](https://github.com/Rubru94/tfm-springboot/blob/master/src/test/java/tfm/springboot/unitTest/ControllerUnitTest.java)


***

Moreover, application use test are also carried out using:

- [**Chaos-Pod-Monkey**](https://github.com/Rubru94/tfm-springboot/blob/master/script/chaos.sh): Code responsible for randomly removing pods from a kubernetes cluster in defined iterations of time (*chaos-test*).

- [**Jmeter's testplan**](https://github.com/Rubru94/tfm-springboot/blob/master/tfm-springboot.jmx): it will launch requests to the main url (*/customer/new*) taking advantage of the chaos situation

