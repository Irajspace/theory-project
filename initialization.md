# WebHook
A webhook is a way for one application to automatically send real-time data/events to another application when something happens.
![alt text](image.png)

## STEPS TO START

- Since we are building with pnpm
  (pnpm init)
- Now you have to add typescript compiler which will convert .tsx to js during compiletime
### pnpm add -D typescript tsx @types/node
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

- Now you have to initialize tsc config How to do this
  npx tsc --init

-Now i have to do what 
 add scripts so that i can run easliy
 "scripts": {
  "dev": "tsx watch src/index.ts",
  "build": "tsc",
  "start": "node dist/index.js"
}

- for current last 
add types module in package.json
"type": "module"

![alt text](image-4.png)

# there are two types of packages
![alt text](image-24.png)
![alt text](image-25.png)