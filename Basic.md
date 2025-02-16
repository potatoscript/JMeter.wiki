# Basic Setup

## What is JMeter?

Apache JMeter is an **open-source Java-based application** designed for **load testing** and **performance testing** of various systems, applications, and services. Originally developed for web applications, JMeter now supports a wide range of protocols and applications, including HTTP, HTTPS, FTP, WebSocket, REST APIs, databases, and more.

### Key Features:
- **Load Testing**: Simulates heavy user traffic to assess system behavior under stress.
- **Performance Testing**: Measures response times, throughput, and system stability under various loads.
- **Versatility**: Supports multiple protocols like HTTP, FTP, SMTP, JDBC, and others.
- **Extensibility**: Can be extended via plugins and supports custom scripting using Groovy or Java.
- **Distributed Testing**: Allows load testing across multiple machines.
- **GUI and Non-GUI Modes**: Use the GUI for designing test plans and the CLI (Non-GUI) for executing large-scale tests.

### Why Use JMeter?
JMeter is widely used by QA engineers and developers to:
1. Identify **performance bottlenecks** in applications.
2. Simulate **real-world user traffic**.
3. Monitor system behavior under **varied load conditions**.
4. Verify system **scalability** before production.
5. Automate **performance tests** in CI/CD pipelines.

---

## Step-by-Step Guide for Basic Setup

### 1. **Install JMeter**
1. **Prerequisites**: Ensure Java (JDK) is installed on your system. JMeter requires Java 8 or later.
   - Verify Java installation:
     ```bash
     java -version
     ```
2. **Download JMeter**:
   - Visit the [Apache JMeter Downloads Page](https://jmeter.apache.org/download_jmeter.cgi).
   - Download the latest stable version.
3. **Extract JMeter**:
   - Unzip the downloaded `.zip` or `.tgz` file to a desired location on your system.
4. **Run JMeter**:
   - Navigate to the `bin` folder inside the extracted JMeter directory.
   - Run the JMeter GUI:
     - On Windows: Double-click `jmeter.bat`.
     - On Mac/Linux: Run `./jmeter` in the terminal.

---

### 2. **Understanding the JMeter Interface**
Once JMeter is launched, you’ll see the following components in the GUI:
- **Test Plan**: The root container for all elements in your test.
- **Thread Group**: Represents virtual users and controls load simulation parameters.
- **Samplers**: Send requests to the server (e.g., HTTP, FTP, JDBC).
- **Listeners**: Collect and visualize results (e.g., Summary Report, Graph Results).
- **Controllers**: Add logic to the test (e.g., Loop Controller, If Controller).
- **Timers**: Introduce delays between requests.
- **Assertions**: Validate responses to ensure accuracy.

---

### 3. **Create a Basic Test Plan**
#### Step 1: Add a Test Plan
1. Right-click on the **Test Plan** in the left-hand pane.
2. Select:
   ```
   Add → Threads (Users) → Thread Group
   ```
3. Configure the Thread Group:
   - **Number of Threads (Users)**: Number of virtual users to simulate.
   - **Ramp-Up Period (seconds)**: Time to start all threads.
   - **Loop Count**: Number of iterations each user performs.

#### Step 2: Add an HTTP Request Sampler
1. Right-click on the **Thread Group**.
2. Select:
   ```
   Add → Sampler → HTTP Request
   ```
3. Configure the HTTP Request:
   - **Server Name or IP**: Enter the server address (e.g., `example.com`).
   - **Path**: Enter the endpoint path (e.g., `/api/test`).
   - **Port**: Specify the port if required (e.g., `80` for HTTP or `443` for HTTPS).

#### Step 3: Add a Listener
1. Right-click on the **Thread Group**.
2. Select:
   ```
   Add → Listener → View Results Tree
   ```
3. This will display detailed results of each request.

---

### 4. **Run the Test Plan**
1. Save the Test Plan: 
   - File → Save As → Choose a location and name.
2. Start the Test:
   - Click the green **Start** button (▶️) in the toolbar.
3. View Results:
   - Go to the **View Results Tree** or other configured Listeners to monitor the output.

---

### 5. **Common Configurations for Basic Setup**
#### 1. **Thread Group Settings**:
- Simulate increasing traffic by gradually ramping up the number of threads (users).
- Example: 
  - **Threads**: 100
  - **Ramp-Up Period**: 60 seconds (start 100 users in 60 seconds)
  - **Loop Count**: Infinite (use with caution).

#### 2. **CSV Data Set Config**:
- Parameterize requests using a CSV file.
1. Right-click on the **Test Plan**.
2. Select:
   ```
   Add → Config Element → CSV Data Set Config
   ```
3. Configure the CSV file location and variables.

---

### 6. **Best Practices for Basic Setup**
1. **Use Non-GUI Mode for Larger Tests**:
   - Save resources by running tests from the command line:
     ```bash
     jmeter -n -t testplan.jmx -l results.jtl
     ```
2. **Limit Listeners in Large Tests**:
   - Use less resource-intensive listeners like **Simple Data Writer**.
3. **Parameterize Tests**:
   - Avoid hardcoding values; use variables and functions for flexibility.
4. **Monitor Resource Usage**:
   - Monitor CPU, memory, and network usage during testing to avoid overloading the test machine.

---

### Example: Basic Test Plan (Summary)
```plaintext
1. Add a Test Plan → Thread Group (100 users, 10s ramp-up).
2. Add HTTP Sampler:
   - Server: example.com
   - Path: /api/test
3. Add Listener → View Results Tree.
4. Run the Test → Analyze Results.
```

---

### Additional Resources
- 📖 [JMeter Official Documentation](https://jmeter.apache.org/usermanual/index.html)  
- 🎥 [Video Guide: Getting Started with JMeter](https://www.youtube.com/results?search_query=JMeter+basic+setup)  
- 📂 [Sample JMeter Test Plans](https://github.com/potatoscript/JMeter-TestPlans)







# home

* [Test Spec](#Test-Spec)
* [Test Plan](#Test-Plan)

### Test-Spec
1. **Performance Test** <br>
This test sets the best possible performance expectation under a given configuration of infrastructure. <br>
It also highlights early in the testing process if any changes need to be made before the application goes into production.

2. **Load Test** <br>
This test is basically used for testing the system under the top load it was designed to operate under.

3. **Stress Test** <br> This test is an attempt to break the system by overwhelming its resources.

[home](#home)
### Test-Plan

1. **Test Plan node** <br> is where the real test plan is kept.

2. **Workbench node** <br> It simply provides a place to temporarily store test elements while not in use, <br>
   for copy/paste purposes. When you save your test plan, Workbench items are not saved with it.

3. **Thread Group**<br>
Thread Group elements are the beginning points of your test plan. As the name suggests, <br>
the thread group elements control the number of threads JMeter will use during the test.<br> 
We can also control the following via the Thread Group :
   - Setting the number of threads
   - Setting the ramp-up time
   - Setting the number of test iterations


