<h1 id="microvsmacro">Microservices vs Monolith Architectures :man_technologist:</h1>

<img src="assets/monovsmicrologo.jpg" align="left" alt="Microservices vs Monolith Logo" width="200" margin-right=""/>

We will now discuss two different types of architectures of building projects: The Microservice architecture and The Monolith architecture.

We will learn the advantages and disadvantages of each of the two architectures, and when you should use each.

The Monolith architecture:

In this architecture the application is built as a single block, where all the code is placed together and run together.

This can make starting to write an application easier as there are less things to worry about and it would have higher performace and easier to test and debug than its microservice counterpart

The downside of this though is they are not as scalable, such that when an application gets large in scale it would be harder to develop and maintain.

This would also make the application less reliable as if anything goes wrong the entire application stops functioning.

The Microservice architecture:

In this architecture we divide our application into small services/features/chunks and each of them would run seperately and independently, where they would communicate with each other by sending messages.

This makes devloping an application much easier and more flexible because each service can be managed by a different individual and would be independent of the other services.

And in this case if one service fails all the others keep running as normal (unless if they need to communicate with said service)

The disadvantages of this however is that it is more complex to manage such an application, since you would need to coordinate between different services.

An application running this architecture would also run slower due to the overhead of communication between the different services.

<img src="assets/monovsmicroIllustration.jpg" align="center" alt="Microservices vs Monolith Illustration" width="250"/>

<h2 id="table-of-contents">:scroll: Table of Contents</h2>

-   [Microservices vs Monolith Architectures :man_technologist:](#microvsmacro)
    -   [:scroll: Table of Contents](#table-of-contents)
    -   [:books: Resources](#resources)
    -   [:clipboard: Topics](#topics)
    -   [:dart: Assignments](#assignments)

<h2 id="resources">:books: Resources</h2>

-   [Microservices vs. Monolithic architecture](https://www.atlassian.com/microservices/microservices-architecture/microservices-vs-monolith) Here you can read about all the things we discussed and more.

-   [Monolithic](https://www.geeksforgeeks.org/monolithic-architecture-system-design/) Here you can read about the Monolithic architecture

-   [Microservices](https://www.geeksforgeeks.org/microservices/) Here you can read about the Microservice architecture

-   [Message queues](https://medium.com/cloud-native-daily/message-queues-a-key-concept-in-microservices-architecture-bba8547705a8) Here you can read about the Message queues that microservices use.

★ _Even though I highly recommend using the above resources, feel free to use any other resource you find online. Just make sure it is up to date and covers the [**topics**](#topics) listed below._

<h2 id="topics">:clipboard: Topics</h2>

-   The Monolithic architecture
-   The Microservice architecture
-   Microservices vs Monolith Architectures
-   Advantages and Disadvantages of the Monolithic architecture
-   Advantages and Disadvantages of the Microservice architecture
-   Message queue

    ★ _Feel free to search the MDN Web Docs or other resources for more information on any of the topics._

<h2 id="tips-and-tricks">:bulb: Tips and Tricks</h2>

<h2 id="assignments">:dart: Assignments</h2>
<h2 id='assignment-i'> :dart: Assignment I: Aggregation Service </h2>

In this assignment you will add an aggergation service for your server side mission.

The service has to run the following calculation: `Get the supplier whose items brought the most profit`, and save it's result into a mongoDB document. 
- The calculation must run in a scheduled interval ([CRON]([url](https://en.wikipedia.org/wiki/Cron)) that can be changed with env configuration.
- Your backend must fetch the calculated document instead of running the aggregation.
- Add the new service to your `docker-comopse.yml` file.

