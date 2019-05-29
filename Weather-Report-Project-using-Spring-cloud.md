```
micro-weather-eureka-server    port=8761
msa-weather-collection-eureka-feign     port=8081
msa-weather-collection-eureka-feign     port=8082
msa-weather-data-eureka    port=8083
msa-weather-data-eureka    port=8084
msa-weather-city-eureka    port=8085
msa-weather-city-eureka    port=8086
msa-weather-report-eureka-feign-gateway-hystrix    port=8087
msa-weather-report-eureka-feign-gateway-hystrix    port=8088
msa-weather-eureka-client-zuul    port=8089
```
Techs: 
1. Use Eureka Server and Eureka Client to implement service discovery and service registration.
2. Use OpenFeign to implement a client-side load balancer
3. Use Zuul to implement API gateway as an intelligent routing micro-service
4. Use Config Server and Config Client to implement externalized configuration to have a central place to manage external properties for applications across all environments.
5. Use Hystrix Circuit Breaker to implement fallback method. If there is such a failure, it will open the circuit and forward the call to a fallback method.
6. Introduce auto-scaling.
![micro-service](https://github.com/jeness/spring-cloud/raw/master/micro-weather-all-in-one/readmeImage/micro-service.png)
![architecture](https://github.com/jeness/spring-cloud/raw/master/micro-weather-all-in-one/readmeImage/archit.png)