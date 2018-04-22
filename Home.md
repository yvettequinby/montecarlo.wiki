# Overview
This is a Spring-Boot project to demo the functionality of Reactor Core and Webflux. I'm new to Reactor Core and reactive programming in general, but I'm very excited to be trying it out, as it seems to be what I have been looking for for a long time: a framework to facilitate push-based, asynchronous, data-streams.

In this project, I want to create a market data and trading simulator. There will be a reactive web-based UI (implemented in WebFlux) and reactive services streaming the market data and trade events to the web-based UI.

To start with, I have created a monte carlo market data simulator, implemented as a Reactor publisher. There are unit tests to run the simulator. More to come soon!

# TODO
1. All the web stuff
2. The trade engine

# How To Run
* (See TODO list. At the moment, only unit tests are in place for running. The web app is not there yet...)
1. Execute the Maven goal "spring-boot:run"
2. Open http://localhost:8080/ in your browser to view the web app
