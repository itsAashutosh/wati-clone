Introduction
----------------

This repository hosts the Live without tobacco ("Viva sem Tabaco") project, the first open-source web-assisted intervention for smoking cessation. The intervention content is based on the widely accepted guideline *Treating Tobacco Use and Dependence* (U.S Department of Health and Human Services).

Feel free to contact us if you would like to translate or extend it to other languages or platforms. We love science, therefore we love to collaborate.

Live without Tobacco is developed and maintained by the Center for Research, Intervention and Evaluation for Alcohol and Drugs from Federal University of Juiz de Fora / Brazil.

Development Setup
----------------

### Prerequisites
*   **Java Development Kit (JDK)**: Version 1.7
*   **Apache Maven**: Version 3.x
*   **MySQL Server**: Version 5.x or compatible
*   **GlassFish / Payara Server**: For deployment (JSF 2.x support)

### Database Configuration
1.  Ensure MySQL is running.
2.  Create the database and user using the provided script at `system/database/mysql_script.dat`.
    *   Database: `wati`
    *   User: `wati`
    *   Password: `wati1235`

### Build Instructions
The project uses Apache Maven for dependency management and building.

1.  Navigate to the `system` directory:
    ```bash
    cd system
    ```
2.  Build the project:
    ```bash
    mvn clean package
    ```
    This will generate a `wati.war` file in the `system/target` directory.

### Deployment
1.  Deploy the `wati.war` file to your GlassFish or Payara server.
2.  Ensure a JDBC Resource named `jdbc/wati` is configured in your application server, pointing to the MySQL database.
    *   See `system/setup/glassfish-resources.xml` for reference configuration.

### Security Note
**Important**: The current encryption implementation (`Encrypter.java`) uses **ECB mode**, which is insecure. It is recommended to migrate to a secure mode (e.g., GCM) before using this in a production environment with sensitive data.

Translation
----------------
If you're interested in helping smokers in your language, you can start translating Live without tobacco now. It is quite easy! You only need to access our project at crowdin https://crowdin.com/project/livewithouttobacco.

License
----------------
All content are licensed by GNU License. We are really proud to say you are free to study, adapt and distribute the source code. [Click here for further details](http://www.gnu.org/licenses/fdl-1.3.txt)



