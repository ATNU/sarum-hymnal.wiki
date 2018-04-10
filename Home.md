![sarum hymnal - atnu](https://user-images.githubusercontent.com/3694024/38360444-1c52073c-38c2-11e8-946d-add63b096cec.png)

## Web Client ##
The web client will be written using [Angular](https://angular.io/) to help create responsive and interactive web application. [Open SeaDragon](https://openseadragon.github.io/) will be used to create the image viewer component

## Web Server ##
The webserver will be used to serve up meta data for the images. This is built on [Node.js](https://nodejs.org/en/) and [Express](https://expressjs.com/) - metadata with be stored in [PostgreSQL](https://www.postgresql.org/) and accessed using [sequelize](http://docs.sequelizejs.com/). If we need to scale/shard the DB we can consider [citus](https://www.citusdata.com/product/community)

## Image Server ##
Images will be served up using [Cantaloupe](https://medusa-project.github.io/cantaloupe). Images will be served using iiif V2.0

## Image storage ##
Images will be stored to disk using [Minio](https://www.minio.io/) - Minio is an AWS S3 compatible object store which means that we can easily swap out this component for something else if we need to scale things up or run out of disk space etc
