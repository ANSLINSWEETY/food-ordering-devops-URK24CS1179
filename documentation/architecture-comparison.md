# Activity 7: Architecture Comparison

## Monolithic vs Microservices Architecture

| Criteria | Monolithic Architecture | Microservices Architecture |
|---|---|---|
| Structure | One integrated application | Independent services |
| Deployment | Deploy the application as one unit | Services can be deployed independently |
| Scaling | Often scale the application as a whole | Scale selected services |
| Fault Isolation | A failure may affect more of the application | Can isolate failures when designed well |
| Development Complexity | Often simpler to start | More distributed-system complexity |
| Technology Flexibility | Usually more uniform | Services can use different technologies |

## Recommended Architecture

I would choose **Microservices Architecture** for the Online Food Ordering System. It allows services such as Order, Payment, and Delivery to be developed and deployed independently. It also helps scale selected services based on customer demand and makes the system easier to maintain as it grows.

## Conclusion

Both architectures have their own advantages. Monolithic architecture is simpler to start with, while microservices provide flexibility, independent deployment, and selective scaling for a growing food ordering platform.