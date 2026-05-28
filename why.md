# Different imports
![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)

# Why are we using fastify in place of express
![alt text](image-8.png)
- main reason is schema-driven flow
![alt text](image-9.png)
![alt text](image-10.png)

# Why do we need logger here
![alt text](image-11.png)
![alt text](image-12.png)

# ADD dot/env config at top
![alt text](image-13.png)

# how to take in ioredis 
// ============================================================================
// ERROR 1484 (verbatimModuleSyntax) & ERROR 2351 (Not Constructable)
// ============================================================================
// WHAT THEY MEANT:
// - Code 1484: Your tsconfig has 'verbatimModuleSyntax' enabled. This strictly 
//   forces you to mark types with the 'type' keyword so the compiler knows 
//   exactly what to strip out when converting to JavaScript.
// - Code 2351: Because of your strict module resolution, TypeScript didn't 
//   recognize the default import (`import Redis from 'ioredis'`) as a class 
//   that could be instantiated with the `new` keyword.
//
// HOW WE SOLVED IT:
// We switched to named imports for both. We import the `Redis` class directly, 
// and we explicitly add the `type` keyword before `RedisOptions`.
import 'dotenv/config'; 
import { Redis, type RedisOptions } from 'ioredis';

# // Now this works perfectly because `Redis` is properly imported as a class.
export const connection = new Redis(redisOptions);

connection.on('connect', () => console.log('✅ Connected to Redis'));

// ============================================================================
// ERROR 7006 (Implicit 'any')
// ============================================================================
// WHAT IT MEANT:
// You have `strict` or `noImplicitAny` enabled in your tsconfig. TypeScript 
// refuses to automatically guess the type of the `err` variable inside this 
// callback function, and it defaults to `any`, which your linter rejects.
//
// HOW WE SOLVED IT:
// We explicitly tell TypeScript that `err` is an `Error` object using `(err: Error)`. 
// This satisfies the strict type checking and gives us safe access to `err.message`.
connection.on('error', (err: Error) => {
  console.error('❌ Redis error:', err.message);
});


# there are many things you see for example when you pass contents if you pass array of strings in content then you will get 1st index , 2nd index
![alt text](image-21.png)

# why embedding is generated
![alt text](image-22.png)
![alt text](image-23.png)
