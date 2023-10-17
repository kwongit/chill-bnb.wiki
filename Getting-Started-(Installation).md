1. Install dependencies

   ```bash
   npm install
   ```

2. Create a **.env** file based on the example with proper settings for your
   development environment

3. Make sure the SQLite3 database connection URL is in the **.env** file

4. All tables inside the schema are defined by the `SCHEMA`
   environment variable. Replace the value for `SCHEMA` with a unique name,
   **making sure you use the snake_case convention**.

5. Inside the backend folder, migrate your database, seed your database, and run the app:

   ```bash
   npx dotenv sequelize db:migrate
   ```

   ```bash
   npx dotenv sequelize db:seed:all
   ```

   ```bash
   npm start
   ```

6. To run the React App in development, checkout the
   [README](./react-app/README.md) inside the `react-app` directory.