Assuming that Git is already installed & running:
```
git clone https://github.com/hegdeashwin/Protocore
```

Assuming that Node.js is already installed & running, 

Install dependencies:
```
npm install
```

Generate CSS files from LESS: (First command after installing dependencies)
```
grunt compileless
```

To start the development server:
```
node server.js
```
or
```
NODE_ENV=development node server.js
```

To start the production server:
```
NODE_ENV=production node server.js
```