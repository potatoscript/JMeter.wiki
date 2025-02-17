# Samplers in JMeter

## What are Samplers?

In JMeter, **Samplers** are the core components of a Test Plan that send requests to the server. Each sampler simulates a type of request (e.g., HTTP, FTP, JDBC) and waits for the response. Samplers allow you to test different protocols and measure the performance of your system under load.

### Why Use Samplers?
- To test the performance and reliability of specific operations (e.g., web page loading, database queries, API calls).
- To simulate user activity and observe how your system behaves under various conditions.
- To check if your application correctly processes requests and responds as expected.

---

## Types of Samplers in JMeter

JMeter supports many types of samplers for different protocols. Here are the most commonly used ones:

1. **HTTP Request**: Simulates HTTP or HTTPS requests (e.g., GET, POST).
2. **JDBC Request**: Tests database operations (e.g., SQL queries).
3. **SOAP/XML-RPC Request**: Tests web services using SOAP or XML-RPC.
4. **FTP Request**: Simulates file upload/download using FTP.
5. **JMS Request**: Tests messaging systems (e.g., Apache ActiveMQ).
6. **SMTP Sampler**: Sends emails via SMTP.
7. **TCP Sampler**: Tests raw TCP protocol-based services.

---

## Step-by-Step Guide: Configuring Common Samplers

### 1. **HTTP Request Sampler**

#### Purpose:
Simulates HTTP or HTTPS requests, such as loading a web page or calling an API.

#### Steps:
1. **Add an HTTP Request Sampler**:
   - Right-click on the **Thread Group** in your Test Plan.
   - Select:
     ```
     Add → Sampler → HTTP Request
     ```

2. **Configure the HTTP Request**:
   - In the HTTP Request window, set the following:
     - **Server Name or IP**: Enter the domain name or IP address of the server.
       - Example: `www.example.com`
     - **Port Number**: Enter the server's port number (default is `80` for HTTP and `443` for HTTPS).
       - Example: `443`
     - **Protocol**: Specify `HTTP` or `HTTPS`.
       - Example: `HTTPS`
     - **Method**: Choose the HTTP method (GET, POST, PUT, DELETE).
       - Example: `GET`
     - **Path**: Enter the specific path to the resource.
       - Example: `/api/test`
     - **Parameters**: Add key-value pairs if the request requires parameters.
       - Example:
         ```
         Key: userId
         Value: 123
         ```

3. **Add Assertions** (optional):
   - Add an **Assertion** to validate the server's response.
     - Example: Add a **Response Assertion** to check if the response contains the word "Success."

4. **Add a Listener**:
   - Add a listener like **View Results in Table** to view the response.

5. **Run the Test**:
   - Click the **Start** button (▶️) in the toolbar to execute the test.

---

### 2. **JDBC Request Sampler**

#### Purpose:
Tests database operations, such as executing SQL queries.

#### Prerequisites:
- Install the appropriate JDBC driver for your database.
- Copy the driver `.jar` file into JMeter’s `lib` folder.

#### Steps:
1. **Add a JDBC Connection Configuration**:
   - Right-click on the **Test Plan**.
   - Select:
     ```
     Add → Config Element → JDBC Connection Configuration
     ```
   - Configure the following:
     - **Database URL**: Enter the JDBC connection string.
       - Example: `jdbc:mysql://localhost:3306/mydatabase`
     - **JDBC Driver Class**: Enter the driver class name.
       - Example: `com.mysql.cj.jdbc.Driver`
     - **Username/Password**: Provide database credentials.

2. **Add a JDBC Request Sampler**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Sampler → JDBC Request
     ```

3. **Configure the JDBC Request**:
   - In the JDBC Request window, set the following:
     - **Variable Name**: Enter the same variable name used in the JDBC Connection Configuration.
       - Example: `mydb`
     - **Query Type**: Choose the query type (Select Statement, Update Statement, Callable Statement).
       - Example: `Select Statement`
     - **Query**: Enter the SQL query to execute.
       - Example: `SELECT * FROM users WHERE id = 1`

4. **Add a Listener**:
   - Add a listener like **View Results in Table** to see the query results.

5. **Run the Test**:
   - Click the **Start** button (▶️) to execute the query.

---

### 3. **FTP Request Sampler**

#### Purpose:
Tests FTP servers for file upload/download operations.

#### Steps:
1. **Add an FTP Request Sampler**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Sampler → FTP Request
     ```

2. **Configure the FTP Request**:
   - Set the following parameters:
     - **Server Name or IP**: Enter the FTP server’s address.
       - Example: `ftp.example.com`
     - **Remote File**: Specify the file path on the server.
       - Example: `/uploads/test.txt`
     - **Local File**: Specify the file path on your local machine.
       - Example: `/Users/username/Documents/test.txt`
     - **Action**: Choose the operation (Upload, Download).

3. **Run the Test**:
   - Click the **Start** button to execute the FTP request.

---

### 4. **SOAP/XML-RPC Request Sampler**

#### Purpose:
Tests web services using SOAP or XML-RPC protocols.

#### Steps:
1. **Add a SOAP/XML-RPC Request Sampler**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Sampler → SOAP/XML-RPC Request
     ```

2. **Configure the Request**:
   - Set the following:
     - **URL**: Enter the endpoint URL of the web service.
       - Example: `https://example.com/soap-service`
     - **SOAP/XML-RPC Data**: Enter the SOAP/XML request payload.
       - Example:
         ```xml
         <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
           <soapenv:Body>
             <ns1:getUserDetails xmlns:ns1="http://example.com/">
               <userId>123</userId>
             </ns1:getUserDetails>
           </soapenv:Body>
         </soapenv:Envelope>
         ```

3. **Run the Test**:
   - Click **Start** to execute the SOAP request.

---

### Common Sampler Settings

- **Timeouts**:
  - Set timeouts to avoid indefinite waits:
    - **Connect Timeout**: Maximum time to establish a connection.
    - **Response Timeout**: Maximum time to wait for a response.

- **Dynamic Data**:
  - Use variables to make requests dynamic (e.g., parameterize the URL or payload).

---

## Best Practices for Using Samplers

1. **Use Appropriate Listeners**:
   - Use **View Results Tree** to debug and **Aggregate Report** for performance analysis.
2. **Parameterize Requests**:
   - Use **CSV Data Set Config** to provide dynamic data for requests.
3. **Add Timers**:
   - Introduce timers to simulate real-world delays.
4. **Test in Non-GUI Mode**:
   - For large-scale tests, use:
     ```bash
     jmeter -n -t test_plan.jmx -l results.jtl
     ```

---

## Additional Resources

- 📖 [JMeter Official Sampler Documentation](https://jmeter.apache.org/usermanual/component_reference.html)
- 🎥 [JMeter Samplers Tutorial](https://www.youtube.com/results?search_query=jmeter+samplers)
- 📂 [Example Test Plans with Samplers](https://github.com/potatoscript/JMeter-TestPlans)
