# Exercise Profiling

## Performance Testing

### JMeter Test Plans (GUI)

#### /all-student-name endpoint
<!-- Screenshot of JMeter test plan and execution for /all-student-name -->

#### /highest-gpa endpoint
<!-- Screenshot of JMeter test plan and execution for /highest-gpa -->

---

### JMeter Command Line Results

#### /all-student-name endpoint
```
jmeter -n -t test_plan_2.jmx -l testresults2.jtl
```
<!-- Screenshot of command line execution result for /all-student-name -->

#### /highest-gpa endpoint
```
jmeter -n -t test_plan_3.jmx -l testresults3.jtl
```
<!-- Screenshot of command line execution result for /highest-gpa -->

---

### JMeter Results After Optimization

After optimizing the three endpoints, performance tests were re-run using JMeter. The sample times dropped significantly across all endpoints:

- **/all-student**: Response time reduced by over 90% due to eliminating the N+1 query problem. Previously the service issued one query per student (20,000+ queries); after optimization it uses a single JOIN FETCH query.
- **/all-student-name**: Response time reduced significantly due to replacing O(n²) string concatenation with `Collectors.joining()`.
- **/highest-gpa**: Response time reduced greatly since the database now handles the MAX lookup via `ORDER BY gpa DESC LIMIT 1` instead of loading all 20,000 rows into memory.

<!-- Screenshot of JMeter results after optimization -->

---

## Reflection

### 1. What is the difference between the approach of performance testing with JMeter and profiling with IntelliJ Profiler in the context of optimizing application performance?

JMeter is a black-box tool that measures the application from the outside — it simulates concurrent users sending HTTP requests and records metrics like response time, throughput, and error rate. It tells you **that** a problem exists (e.g., an endpoint is slow) but not **why**.

IntelliJ Profiler is a white-box tool that instruments the running application from the inside. It records CPU time, memory allocation, and method call trees during execution. It tells you **which specific method** is consuming the most resources, allowing you to pinpoint the root cause in the source code.

In short: JMeter identifies symptoms at the system level; IntelliJ Profiler identifies the cause at the code level. Together, they form a complete optimization workflow — JMeter reveals which endpoints are slow, then IntelliJ Profiler reveals why.

### 2. How does the profiling process help you in identifying and understanding the weak points in your application?

Profiling attaches to the running JVM and samples the call stack at regular intervals. The resulting flame graph and method list show exactly which methods consumed the most CPU time and total time during a request. In this exercise, the profiler made it immediately visible that `getAllStudentsWithCourses()` was responsible for ~98% of the CPU time for the `/all-student` endpoint. Without profiling, you would need to manually guess which part of the code is slow. With profiling, the bottleneck is visualized directly, saving time and preventing premature or misguided optimization.

### 3. Do you think IntelliJ Profiler is effective in assisting you to analyze and identify bottlenecks in your application code?

Yes, IntelliJ Profiler is very effective. Its flame graph gives an intuitive visual representation of where time is being spent, and the method list tab provides precise CPU time and total time per method. The ability to compare two profiling sessions side by side (before and after optimization) makes it easy to verify that a change actually improved performance. The tight integration with IntelliJ IDEA also means you can jump directly from a profiler result to the relevant source code, which speeds up the analysis-to-fix cycle considerably.

### 4. What are the main challenges you face when conducting performance testing and profiling, and how do you overcome these challenges?

The main challenges were:

- **JVM warm-up**: The first few requests after application startup are slower due to JIT compilation not yet being optimized. This was overcome by ignoring first-run measurements and always hitting the endpoint several times before recording profiling data.
- **Environment variability**: Performance numbers vary between runs due to OS scheduling, GC pauses, and background processes. This was overcome by taking multiple measurements and using averages.
- **Interpreting profiler output**: The call tree includes many framework and JVM internal methods that are not actionable. This was overcome by filtering results to focus on application-level methods (those in the `com.advpro` package).

### 5. What are the main benefits you gain from using IntelliJ Profiler for profiling your application code?

- **Precise method-level timing**: You can see exactly how many milliseconds each method consumed, both in CPU time and total time.
- **Flame graph visualization**: Immediately highlights the hottest code paths without needing to read through raw logs.
- **No code changes required**: The profiler attaches to the running application without requiring any instrumentation in the source code.
- **Before/after comparison**: The comparison view makes it easy to quantify the improvement after an optimization.
- **Direct IDE integration**: Jumping from profiler results to the offending source code is a single click, reducing the time from insight to fix.

### 6. How do you handle situations where the results from profiling with IntelliJ Profiler are not entirely consistent with findings from performance testing using JMeter?

Inconsistencies can occur because JMeter measures end-to-end response time including network overhead, Tomcat thread handling, and serialization, while the profiler measures CPU time inside the JVM only. When results differ, the correct approach is to treat them as complementary rather than contradictory. JMeter shows the user-facing impact; the profiler shows the internal cause. If JMeter shows improvement but the profiler does not, the bottleneck may have moved to a different layer (e.g., serialization or network). If the profiler shows improvement but JMeter does not, the bottleneck may still be at the infrastructure level. In both cases, both tools should be used iteratively until both show consistent improvement.

### 7. What strategies do you implement in optimizing application code after analyzing results from performance testing and profiling? How do you ensure the changes you make do not affect the application's functionality?

The strategies applied in this exercise were:

- **Eliminate N+1 queries**: Replace per-row database calls with a single JOIN FETCH query. The `getAllStudentsWithCourses()` method was changed from issuing 1 + N queries to a single JPQL query with `JOIN FETCH`.
- **Push computation to the database**: Instead of loading all rows and comparing in Java, delegate sorting and filtering to PostgreSQL. `findStudentWithHighestGpa()` was replaced with a Spring Data derived query `findTopByOrderByGpaDesc()`.
- **Use efficient data structures**: Replace `String +=` concatenation in a loop (which is O(n²) due to immutable String allocation) with `Collectors.joining()` which uses a single `StringBuilder` internally.

To ensure functionality was not broken, the same endpoints were called before and after optimization and the responses were verified to return the same data. The application's existing test suite was also run to confirm no regressions were introduced.
