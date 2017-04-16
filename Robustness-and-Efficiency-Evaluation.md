# Software Test Suites
## Methodology
Tests are done using `phpunit` and the files can be found in the `tests` sub-directory in the project root directory.

## Tests for routes
**Routes tested**: 10/15. Three routes, namely login, register, and logout came from Laravel out-of-the-box, which don't need testing. The 15 routes are the custom routes that we created.

The routes are tested with mainly three different scenarios:
    - Test access as a guest user
    - Test access as a resource owner
    - Test access as a non-resource owner

## Tests for models
**Models tested:** 5/7

The models are tested in unit test style: each of the attributes and methods defined on the model are tested whether they behave as expected.

# Stress Test
## Methodology
[Apache HTTP server benchmarking tool -- ab](https://httpd.apache.org/docs/2.4/programs/ab.html), a tool for benchmarking Apache HTTP server is used in this procedure.

[Laravel-Debugbar](https://github.com/barryvdh/laravel-debugbar) was also used to profile the memory and SQL statements made for each of the routes.

### Types of tests
1. Sequential: 40 requests
2. Concurrent: 40 requests with 20 concurrent connections

The number of requests chosen is 40 because 40 can be considered a statistically significant number. Meanwhile, 20 concurrent connections were chosen just as a rule of thumb

### Measurements
In each of the routes, these measurements were made:
1. Time per request (TPR) for sequential test
2. Time per request (TPR) for concurrent test
3. Number of SQL statements
4. Front-end memory consumed
5. Number of failed requests in either sequential/concurrent test


## Results
First of all, there were two measurements that remain rather constant across the tests:
1. The front-end memory consumed: 2MB (after minification of assets)
2. Number of failed requests: 0.

| Routes  | Sequential TPR | Concurrent TPR | Number of SQL statements | Comments |  
| ------- | -------------- | -------------- | ------------------------ | -------- | 
| GET /  | 364.237ms  | 257.932ms | 0 | - | 
| GET /  | 364.237ms  | 257.932ms | 0 | - | 
| GET /  | 364.237ms  | 257.932ms | 0 | - | 
| GET /  | 364.237ms  | 257.932ms | 0 | - | 
| GET /  | 364.237ms  | 257.932ms | 0 | - | 