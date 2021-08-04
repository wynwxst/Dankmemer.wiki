# Windows build docs

# Dependencies
Redis-server
Rethinkdbdash
Nodejs

# Running dependencies:
go to redis folder and run `redis-server.exe`
go to rethinkdb folder and run `rethinkdb.exe`

# Building from source
```
git clone https://github.com/apollyon9/Dankmemer
cd Dankmemer
npm install
```

Go to config page and configure the files
files needed:
+config.example.json
+secrets.example.json

(while running a redis server check redis page)
```
cd scripts
node createDB.js
cd ..
cd src
node memer.js
```

For modification info go to the modification page
