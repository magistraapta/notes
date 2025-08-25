Tags: #Backend

# Why we need to create separate API for Desktop and Mobile

>If these different UIs want to make the same or very similar sorts of calls, then it can be easy for this sort of general-purpose API to be successful. However the nature of a mobile experience often differs drastically from a desktop web experience.
>
>Source: *https://samnewman.io/patterns/architectural/bff/

There are several reasons why we need to separate the API between Mobile and Desktop. Mobile app have less screen size which means we can't show a lot of things in mobile compared to Desktop. Opening too many connections in mobile will only drain the battery and limited data-plans. So basically mobile phone would need less data, less connection to the server-side, and show different display. That's why using general purpose API is not the right choice.
![[Screenshot 2025-08-24 at 11.54.35.png]]
Basic implementations of microservice is using API Gateway as the single-entry point from client to each service. BFF is kindly similar, but instead of using single-entry point, BFF separate API Gateway for specific client.
![[Screenshot 2025-08-24 at 12.01.04.png]]
# Conclusions
The need of client from mobile and desktop is different, that's why we need to treat each request from mobile different from desktop. With this separations each client will get the only data they needed. For example BFF that designed specifically for mobile only get send the require data for the mobile, making the application run faster and reducing data usage.
But BFF also have some disadvantages such as more complexity in the architecture making the cost for deployment more and adding network latency this delay can give negative impact for the user experiences.