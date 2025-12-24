 to run typescript file properly >> herre is best setup {on-time}

 1. tsc --init  >> 📄 tsconfig.json  
 2. npm init -y   >> 📄 package.json
 

3. => 📄 tsconfig.json  setting --------------

    {
  "compilerOptions": {
    "outDir": "./dist",  ✅
    "module": "commonjs",
    "target": "es2022",
    "types": ["node"],
    "strict": true
  }
}



4. npm install -D nodemon {D >> ionly for build time not for deployment}


5. => 📄 package.json  setting ----------------------

    {
  "name": "ts",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {   
    "test": "echo \"Error: no test specified\" && exit 1",  ✅
    "build": "tsc",  ✅
    "watch": "tsc --watch",  ✅
    "start": "nodemon ./dist/index.js"  ✅
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "devDependencies": {
    "nodemon": "^3.1.11"
  }
}



6. use 2- terminal 
terminal-1 >> npm run watch
terminal-2 >> npm start

