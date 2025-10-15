# crypto-exchange
## features
- spring cloud architecture for scalability and resilience
- Spring Boot based RESTful API for handling trading operations
- User authentication and authorization, OAuth2.0 and JWT support
- Real-time market data and price updates
- Memory based trading engine for executing buy and sell orders, faster than traditional database systems
- Wallet management for storing and transferring cryptocurrencies
- Admin panel for managing users and monitoring transactions
- MySql, MongoDB, Redis support for data storage and caching
- kafka for handling high-throughput data streams
- Netty for handling network communication, K-line protocol support
- hot wallet and cold wallet support for enhanced security
- Comprehensive logging and monitoring with ELK stack (Elasticsearch, Logstash, Kibana)
- Docker and Kubernetes support for containerization and orchestration

## requirements
- Java 17 or higher
- Maven 3.6 or higher
- MySQL 5.7 or higher
- MongoDB 4.0 or higher
- Redis 5.0 or higher
- Kafka 2.0 or higher
- Docker and Kubernetes (optional, for containerization and orchestration)

## technologies used
### backend
- Spring Boot: RESTful API development
- Spring Cloud : microservices architecture
- Spring Security : authentication and authorization
- Spring Data JPA : relational database
- Spring Data MongoDB: NoSQL database
- Spring Data Redis : caching and session management
- mybatis-plus : ORM framework
- nacos : service discovery and configuration management
- kafka: distributed event streaming platform
- rocketmq: distributed messaging and streaming platform
- netty: k-line protocol
- seata: distributed transaction management
- zookeeper: distributed coordination service
- JWT: JSON Web Tokens for secure authentication
- redsisson: distributed locks and synchronization
- jetcache: caching solution
- disruptor: high-performance inter-thread messaging library
- fastjson: JSON processing library
- fastdfs: distributed file system
- swagger: API documentation
- jenkins: continuous integration and deployment
- maven: project management and build automation
- akka: concurrent and distributed applications

### frontend
- vue.js: frontend framework
- element-ui: UI component library
- axios: HTTP client
- xlsx: Excel file processing
- showdown: markdown parser and renderer
- screenfull: full-page scrolling library

## architecture
backend architecture:
![CoinExchange 后台管理.png](doc%2Fimages%2FCoinExchange%20%E5%90%8E%E5%8F%B0%E7%AE%A1%E7%90%86.png)

frontend architecture:
![CoinExchange 前台系统.png](doc%2Fimages%2FCoinExchange%20%E5%89%8D%E5%8F%B0%E7%B3%BB%E7%BB%9F.png)

mobile architecture:
![CoinExchange 移动全栈.png](doc%2Fimages%2FCoinExchange%20%E7%A7%BB%E5%8A%A8%E5%85%A8%E6%A0%88.png)