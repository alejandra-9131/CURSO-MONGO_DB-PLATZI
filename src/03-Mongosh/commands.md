## Connect to container
docker-compose exec mongodb bash

## Connect with mongosh
mongosh "mongodb://root:root123@localhost:27018/?authSource=admin"
mongosh "mongodb+srv://alejandra9131_db_user:12345@cluster0.puogj90.mongodb.net/"

## show dbs
show collections
use("platzi_store")
db.products.find()