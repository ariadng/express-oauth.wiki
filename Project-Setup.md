# Project Setup

To create an API project using express-oauth, there are few steps to follow:

1. Download the Starter Kit
2. Install Dependencies
3. Setup the Environment Variable

There are few requirements that need to be fulfilled on your system:

1. NodeJS - minimum version 16.17.0 LTS
2. PostgreSQL - minimum version 14
3. Optional: Yarn Package Manager

## 1. Download the Starter Kit

The easiest way is to download a ZIP file from the releases page. You can also clone the [git repository](https://github.com/ariadng/express-oauth), if it is more preferable.

If you chose to download the ZIP, extract it to your development environment directory.

## 2. Install Dependencies

Navigate to the extracted starter kit using Terminal, then run this command to install the required dependencies:

```
$ yarn install
```

We will use `yarn` throughout this documentation. If you prefer `npm`, you can use the `npm install` command.

## 3. Setup the Environment Variable

Environment variable file is required to connect to the database and various project configurations.

To start, copy the included `.env.example` file by using this command:

```
$ cp .env.example .env
```

The command above will create a new `.env` file with example configuration that we will change. Open the `.env` file in your favorite code editor to start configuring, the file will look like this:

```
SERVER_PORT=4000
SECRET_KEY="92bd07dcced1002b92bcbed4eb25cddb0272b34e35849a3a65078d381acf3bb8"
DATABASE_URL="postgresql://dbuser:dbpass@localhost:dbport/dbname?schema=public"
JWT_REFRESH_TOKEN_EXP=604800
JWT_AUTH_TOKEN_EXP=3600
```

### Server Configuration

There are two parameters inside the `.env` to configure the server:
- `SERVER_PORT`: The port where the API will run (the default is 4000)
- `SECRET_KEY`: The secret key that will be used in encryption specific to your deployment (please make sure not to share this key to anyone)

### Database Configuration

Change `DATABASE_URL` content according to your database configuration.

- `dbuser`: PostgreSQL user (role) name
- `dbpass`: PostgreSQL user (role) password
- `dbport`: PostgreSQL server port (the default is 5432)
- `dbname`: PostgreSQL database name

The [Prisma Library](https://www.prisma.io/) is used to manage the database. To populate the tables required, run this command:

```
$ npx prisma migrate dev --name apply_migrations
```

The command above will try to connect to your database and apply the migrations in `./prisma/migrations` directory to create required tables.
After that, we will need to generate Prisma Client by using this command:

```
$ npx prisma generate
```

### Authentication Configuration

We are using OAuth 2.0 protocol and JWT (JSON Web Token) for authentication. Inside the `.env` file, we can configure how long the authentication tokens will expire:

- `JWT_REFRESH_TOKEN_EXP`: refresh_token duration before it expires, in seconds (the default is one week, or 604800 seconds)
- `JWT_AUTH_TOKEN_EXP`: access_token duration before it expires, in seconds (the default is one hour, or 3600 seconds)

## Run the Project

After successfully setting the project up, now is the time to test the API.

To start in development, run this command:

```
$ yarn dev
```

Then access `http://localhost:<SERVER_PORT>` via web browser or Postman to test the endpoints. 