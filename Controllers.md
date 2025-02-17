# Controllers in JMeter

## What are Controllers?

**Controllers** in JMeter determine the flow of your Test Plan. They dictate how and when requests (Samplers) are executed within a Thread Group. Controllers are split into two main categories:

1. **Logic Controllers**: Control the flow of Samplers and other elements in the test.
2. **Test Fragment Controllers**: Modularize reusable parts of the Test Plan.

Controllers give you the flexibility to simulate complex test scenarios, such as conditional execution, looping, and random behavior.

---

## Types of Controllers in JMeter

### 1. **Logic Controllers**
Logic Controllers control the order and execution of requests in your Test Plan. Common Logic Controllers include:

- **Simple Controller**: A container for grouping related elements.
- **Loop Controller**: Repeats a set of Samplers a specific number of times.
- **Random Controller**: Executes child elements in random order.
- **If Controller**: Executes child elements based on a condition.
- **Transaction Controller**: Measures the response time for a set of requests as a single transaction.
- **Switch Controller**: Selects one child to execute based on a given condition.
- **While Controller**: Repeats child elements while a condition is true.

### 2. **Test Fragment Controller**
- **Module Controller**: Refers to reusable fragments of your Test Plan.

---

## Step-by-Step Guide: Common Controllers

### 1. **Simple Controller**

#### Purpose:
A container to organize and group related Samplers or other Test Plan elements.

#### Steps:
1. **Add a Simple Controller**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Logic Controller → Simple Controller
     ```

2. **Add Samplers**:
   - Drag and drop or add Samplers (e.g., HTTP Request, JDBC Request) under the Simple Controller.

3. **Execution**:
   - When the Test Plan runs, the child Samplers under the Simple Controller will execute sequentially.

---

### 2. **Loop Controller**

#### Purpose:
Repeats its child elements a specific number of times.

#### Steps:
1. **Add a Loop Controller**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Logic Controller → Loop Controller
     ```

2. **Configure the Loop Count**:
   - In the Loop Controller settings:
     - **Loop Count**: Specify the number of iterations.
       - Example: Enter `5` to repeat the child elements 5 times.

3. **Add Samplers**:
   - Add Samplers or other elements (e.g., HTTP Requests) under the Loop Controller.

4. **Execution**:
   - The child elements will repeat according to the Loop Count.

---

### 3. **Random Controller**

#### Purpose:
Executes child elements in a random order.

#### Steps:
1. **Add a Random Controller**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Logic Controller → Random Controller
     ```

2. **Add Samplers**:
   - Add multiple Samplers (e.g., HTTP Requests) under the Random Controller.

3. **Execution**:
   - During the test, the child elements will execute in a random order.

---

### 4. **If Controller**

#### Purpose:
Executes child elements only if a condition is true.

#### Steps:
1. **Add an If Controller**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Logic Controller → If Controller
     ```

2. **Configure the Condition**:
   - In the If Controller settings:
     - **Condition**: Enter a JavaScript-based expression.
       - Example: Enter `${__javaScript(${userId} > 100)}` to execute child elements if `userId` is greater than 100.

3. **Add Samplers**:
   - Add the Samplers you want to execute conditionally under the If Controller.

4. **Execution**:
   - The child elements will only execute if the condition evaluates to `true`.

---

### 5. **Transaction Controller**

#### Purpose:
Groups multiple requests and measures their combined response time as a single transaction.

#### Steps:
1. **Add a Transaction Controller**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Logic Controller → Transaction Controller
     ```

2. **Configure the Transaction Controller**:
   - Enable or disable the option **Generate Parent Sample**:
     - If enabled, JMeter creates a single result for the entire transaction.
     - If disabled, each child Sampler generates its own result.

3. **Add Samplers**:
   - Add the Samplers (e.g., HTTP Requests) that you want to group under the Transaction Controller.

4. **Execution**:
   - The Transaction Controller will measure the total response time of all its child elements.

---

### 6. **Switch Controller**

#### Purpose:
Executes one child element based on the specified index or condition.

#### Steps:
1. **Add a Switch Controller**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Logic Controller → Switch Controller
     ```

2. **Configure the Index**:
   - In the Switch Controller settings:
     - **Switch Value**: Enter the index (starting from `0`) of the child element to execute.
       - Example: Enter `1` to execute the second child element.

3. **Add Samplers**:
   - Add multiple Samplers (e.g., HTTP Requests) under the Switch Controller.

4. **Execution**:
   - Only the specified child element (based on the index) will execute.

---

### 7. **While Controller**

#### Purpose:
Repeats its child elements while a condition is true.

#### Steps:
1. **Add a While Controller**:
   - Right-click on the **Thread Group**.
   - Select:
     ```
     Add → Logic Controller → While Controller
     ```

2. **Configure the Condition**:
   - In the While Controller settings:
     - **Condition**: Enter a JavaScript-based expression.
       - Example: Enter `${__javaScript(${counter} < 10)}` to repeat while `counter` is less than `10`.

3. **Add Samplers**:
   - Add the Samplers (e.g., HTTP Requests) under the While Controller.

4. **Execution**:
   - The child elements will repeat until the condition evaluates to `false`.

---

## Example Use Case: Combining Controllers

### Scenario:
You want to:
1. Simulate a user logging into a website.
2. Browse 3 random pages.
3. Log out of the website.

### Steps:
1. **Create a Test Plan**:
   - Add a **Thread Group** to simulate users.

2. **Add Controllers**:
   - Add a **Simple Controller** named "Login" and include a login HTTP Request.
   - Add a **Random Controller** named "Browse Pages" and include HTTP Requests for page browsing.
   - Add a **Simple Controller** named "Logout" and include a logout HTTP Request.

3. **Run the Test**:
   - Execute the Test Plan and monitor results in the Listeners.

---

## Best Practices for Using Controllers

1. **Organize Test Plans**:
   - Use Simple Controllers to organize related requests.
2. **Modularize Test Plans**:
   - Use Test Fragments and Module Controllers to reuse components.
3. **Avoid Infinite Loops**:
   - Use While Controllers carefully to prevent infinite execution.

---

## Additional Resources

- 📖 [JMeter Official Documentation: Logic Controllers](https://jmeter.apache.org/usermanual/component_reference.html#logic_controllers)
- 🎥 [JMeter Logic Controllers Video Tutorials](https://www.youtube.com/results?search_query=jmeter+logic+controllers)
- 📂 [Example Test Plans with Controllers](https://github.com/potatoscript/JMeter-TestPlans)
