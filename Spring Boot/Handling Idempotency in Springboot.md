Idempotency is important when it comes to building robust API backend. Idempotent basically means operations that can be performed multiple times without changing the result beyond the first execution. In the simple case for example user want to create an order and accidentally clicked the button multiple times, we dont want to charge the user multiple times right? So that's why idempotency is very important.

There's several way to handle idempotency in backend server, in this article I will show you how to handle it using tools called Redis.

Redis is a tools commonly for temporary memory or caching. 
![[Screenshot 2025-11-02 at 19.53.48.png]]
References
- https://www.berkansasmaz.com/every-programmer-should-know-idempotency/