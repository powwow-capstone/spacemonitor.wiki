## Running with Docker

1. Install and launch Docker. (For Windows, install docker toolbox)

2. Get the .env file and put it in the root

```
$ docker-compose up --build
```

To see on Windows:
```
192.168.99.100:5000 for backend
192.168.99.100:3000 for frontend
```

To see on Mac:
```
localhost:5000 for backend
localhost:3000 for frontend
```

## Running only frontend
Install frontend node packages: 
```
cd frontend
npm install 
```

To start the frontend:
Make sure you're in the frontend directory
```
npm start
```
