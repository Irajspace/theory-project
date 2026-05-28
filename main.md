## When you are importing port no as process.env.port it is imported as string so you need to convert to number Number(process.env.port)

## ![alt text](image-14.png)

## we need maxRetriesperRequest to be null because we dont want conflict between retries of redis and bullmq
![alt text](image-15.png)
![alt text](image-16.png)

## backoff
![alt text](image-17.png)

## flow
here bullmq is storing messages to queue  and working is pulling job from redis one by one
![alt text](image-18.png)

## worker
![alt text](image-19.png)
this is our own business logic which will be added

## There can be two names for issue
- first is issue-name
- second is job-name
 ![alt text](image-20.png)
 the one you are pushing in redis is queue-name and other is what type of job is in that particular queue

 ## why are we using glob
 ![alt text](image-26.png)
 ![alt text](image-27.png)
 ![alt text](image-28.png)