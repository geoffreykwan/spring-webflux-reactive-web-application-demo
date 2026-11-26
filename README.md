# spring-webflux-reactive-web-application-demo
Playing around with Spring WebFlux.

# create postgres docker container
docker run --name my-postgres -e POSTGRES_PASSWORD=mysecretpassword -p 5432:5432 -d postgres

# connect to postgres command line
docker exec -it my-postgres psql -U postgres

# todo add items to orders
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id)
);

SELECT * FROM orders;

CREATE TABLE items (
  id SERIAL PRIMARY KEY,
  name VARCHAR
);

INSERT INTO items (name)
VALUE ('computer')

SELECT * FROM items;

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR NOT NULL
);

SELECT * FROM users;

INSERT INTO users (username)
VALUES ('spongebob');