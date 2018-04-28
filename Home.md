# Overview
This is a Spring-Boot project to demo the functionality of Reactor Core and Webflux. I'm new to Reactor Core and reactive programming in general, but I'm enjoying trying it out, as it seems to be what I have been looking for for a long time: a framework to facilitate push-based, asynchronous, data-streams.

The application is a monte carlo simulator for equity market data price series. You can create configurations for the simulator (persisted to MongoDB), then run a specific configuration as a monte carlo simulator. Using the reactive framework, the simulated data will stream to the web browser.

The tech stack is as follows:

* Spring Boot 2
* Spring 5
* Webflux
* Reactor Core
* MongoDB (embedded, reactive)
* Netty (embedded)
* Spring Data
* Lombok
* Maven

# Requirements
* Maven
* Java 8

# How To Run (assumes Maven is installed)
1. Execute the Maven goal "spring-boot:run"
2. Open http://localhost:8080/ in your browser to view the web app

If running from an IDE, you will want plugins for Lombok and Spring Boot.

