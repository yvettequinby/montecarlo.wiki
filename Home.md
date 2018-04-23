# Overview
This is a Spring-Boot project to demo the functionality of Reactor Core and Webflux. I'm new to Reactor Core and reactive programming in general, but I'm very excited to be trying it out, as it seems to be what I have been looking for for a long time: a framework to facilitate push-based, asynchronous, data-streams.

In this project, I want to create a market data and trading simulator. There will be a reactive web-based UI (implemented in WebFlux) and reactive services streaming the market data and trade events to the web-based UI.

To start with, I have created a monte carlo market data simulator, implemented as a Reactor publisher. There are unit tests to run the simulator. More to come soon!

# DONE
1. Monte Carlo Simulator, producing based level 1 market data
2. Webflux controller to display ThymeLeaf page and to stream data via a web socket
3. Thymeleaf page that displays the streaming market data

# TODO
1. Everything not mentioned above! This is a work in progress and very early stages :)

# How To Run
1. Execute the Maven goal "spring-boot:run"
2. Open http://localhost:8080/ in your browser to view the web app
