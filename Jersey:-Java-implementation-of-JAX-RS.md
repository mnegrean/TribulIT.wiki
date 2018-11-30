## Jersey – Java implementation of JAX-RS

### 1. What is JAX-RS?

JAX-RS is a JAVA api for creating rest web services. JAX-RS provides a series of annotations through which web services and clients for them can be developed. It also provides the specifications on how those services should be implemented. Using these tools we can map a simple Java class (POJO - plain old Java object) as a web resource.

### 2. What is Jersey?

Jersey is the official JAX-RS implementation in Java. In other words, JAX-RS defines how the web services should be implemented and Jersey provides those implementations based on the JAX-RS specifications. A web based project that contains web services depends on the JAX-RS libraries and Jersey libraries as well. This is necessary because JAX-RS provides a set of interfaces that are implemented in Jersey.

### 3. Code sample

Let's have a look over a code sample in order to exemplify creating a simple web service. We will use an http server that is easy to configure: [Grizzly](https://javaee.github.io/grizzly/). In order to build the project we will use [Apache Maven](https://maven.apache.org/). In order to exemplify Jersey, the best build method is Maven because Jersey also uses Maven. The complete code for our example can be found [here](https://github.com/mnegrean/TribulIT/tree/master/jersey-jax-rs-implementation).

In the project we will have 2 classes in the source package `ro.tribulit`:
* `Main` - responsible of starting the Grizzly server and the Jersey configuration
* `MyResourceRestService` - responsible of exposing the resources that will be mapped as web services

The code looks like this:

```
public class Main {
    public static final String BASE_URI = "http://localhost:8081/tribulit/";
    public static HttpServer startServer() {
        final ResourceConfig resourceConfig = new ResourceConfig().packages("ro.tribulit.rest");
        return GrizzlyHttpServerFactory.createHttpServer(URI.create(BASE_URI), resourceConfig);
    }

    public static void main(String[] args) throws IOException {
        final HttpServer server = startServer();
        System.out.println(String.format("Jersey app started at %s", BASE_URI));
        System.out.println("Press Enter to stop the server.");
        System.in.read();
        server.shutdownNow();
    }
}
```

All the configuration needed for the server startup and Jersey are in the static method `startServer()`. We specify here that we want Jersey to scan the package `ro.tribulit.rest` in order to find the resources that we want to expose as web services. After that we start the Grizzly server using an url and the object that encapsulates the Jersey configuration.

In the static method `main(String[] args)` - which is also the application entry point - we call `startServer()` and display some information in the console. 

```
@Path("resource")
public class MyResourceRestService {
    @GET
    @Produces(MediaType.TEXT_PLAIN)
    public String getResource() {
        return "This is the resource.";
    }
}
```
Here, in the `MyResourceRestService` class, we need to observe some aspects:

* `@Path` - this annotation gives the option to define a way (or a path) towards the web resource. It can be used at class level, method level or combined. What does this mean? It means that in order to access the `getResource()` method that is exposed as a web service, we need to use the url initially defined in the `Main` class followed by the text specified here - `resource`.
* `@GET` - we must also specify the http method that we want to use in order to access the web resource. In this example we will use the GET method. Other possible methods: PUT, POST, DELETE, HEAD, OPTIONS and more. This annotation can be used only at the method level.
* `@Produces` - using this annotation we can specify the content type (also known as media type or MIME) of the response that will be sent to the client. In our example the response will have the `text/plain` type. Other possible values are `application/json` (in case the response is a JSON), `text/html` (in case the response is of type text, subtype HTML) and others.

Moreover, let's have a look over a class that is used to test this web service:

```
public class MyResourceTest {
    private HttpServer server;
    private WebTarget target;
    
    @Before
    public void setUp() throws Exception {
        server = Main.startServer();
        Client client = ClientBuilder.newClient();
        target = client.target(Main.BASE_URI);
    }

    @Test
    public void testGetResource() {
        String responseMessage = target.path("resource").request().get(String.class);
        assertEquals("This is the resource.", responseMessage);
    }    

    @After
    public void tearDown() throws Exception {
        server.shutdownNow();
    }
}
```

In order to test our web service, we start the server in the `setUp()` method and we create a web client that will call the web service that we have exposed. In the method `testGetResource()` we invoke this service using the full url and we check that it works as we expect it to do.

### 4. Running the project

In order to run the project we have 2 options:
* we import it inside Intellij Idea (or other IDE) and start the Maven targets directly from there
* we start the project or run the tests using a terminal

If we choose the second option then in order to run the tests we need to open a terminal, navigate to the folder `jersey-jax-rs-implementation` and input the command:
```
mvn clean test
```
In case of success we need to see the output:
```
Results :
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 7.502 s
[INFO] Finished at: 2016-01-19T13:11:12+02:00
[INFO] Final Memory: 14M/185M
[INFO] ------------------------------------------------------------------------
```

In order to start the server and be able to access the web service we need to input the following command:
```
mvn exec:java
```
The output should be similar to this:
```
Jan 19, 2016 1:12:37 PM org.glassfish.grizzly.http.server.NetworkListener start
INFO: Started listener bound to [localhost:8081]
Jan 19, 2016 1:12:37 PM org.glassfish.grizzly.http.server.HttpServer start
INFO: [HttpServer] Started.
Jersey app started at http://localhost:8081/tribulit/
Press Enter to stop the server.
```

We can now access this web service by using a rest client. The browser is a good example of rest client. So if we open the browser and navigate to the address where the Jersey server is listening `http://localhost:8081/tribulit/` - surprise. We don't see anything. But we didn't get any error message, which means that we are on the good path. If we think a little bit of the way that we have exposed the web service we will realize that seeing nothing at that address is absolutely normal. We used the `@Path` annotation to specify that our resource should be mapped under the base url + `resource`. So in order to access the resource we need to navigate to: `http://localhost:8081/tribulit/resource`.

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/jersey-jax-rs-implementation/browser.jpg" alt="Jersey resource">
</p>

We have also specified that we want the method through which we access the web service to be GET. Where does this intervene in the test that we did from the browser?

It turns out that the implicit method the browsers use when accessing a resource is GET. So we don't need to worry about this. But if we want to test a web service that can be accessed using the POST or DELETE methods we will need some other rest client. This project can be cloned from here: https://github.com/mnegrean/TribulIT/tree/master/jersey-jax-rs-implementation
