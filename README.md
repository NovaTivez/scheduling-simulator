# CPU and Disk Scheduling Simulator

ICS26012 Operating Systems | 3ITE | Group 7

A Java Swing application for simulating CPU and disk scheduling. It runs offline using only the Java standard library. Results are calculated from the inputs entered in the program.

Repository: https://github.com/NovaTivez/scheduling-simulator

## Group members

| Member | Algorithm | Role |
| --- | --- | --- |
| Aileen Shein V. Banzuela | C-LOOK | Leader |
| Hannah P. Muñoz | Preemptive Priority | Documentation Lead |
| Aurora Maria Gabrielle Nuestro | Shortest Seek Time First (SSTF) | Video Lead |
| Roz Alexi A. Tengco | Round Robin (RR) | Testing Lead |

## What you need

- Java 17 or later to run the program.
- JDK 17 or later to build it. The JDK includes the `java`, `javac`, and `jar` commands.
- Windows PowerShell to use the included build and test scripts.

No database, internet connection, or additional Java libraries are needed. The project was tested with JDK 23.0.2 and compiled for Java 17.

## How to run

### From the submission ZIP

1. Extract `SourceCode.zip`.
2. Open the extracted folder. Click the File Explorer address bar, type `powershell`, and press Enter.
3. Enter this command:

   ```powershell
   java -jar SchedulingSimulator.jar
   ```

The main menu should open.

### From the repository

1. Extract the downloaded repository ZIP, or open your cloned repository folder.
2. Open PowerShell in the folder containing `build.ps1` and `src`.
3. Build the program:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1
   ```

4. Run it:

   ```powershell
   java -jar build/SchedulingSimulator.jar
   ```

The build command creates `build/SchedulingSimulator.jar`. The execution-policy option applies only to that PowerShell process.

## Using the program

Select an algorithm under **CPU Scheduling** or **Disk Scheduling** in the main menu. **About** shows the group number and members, and **Exit** closes the application.

Every algorithm screen has **Load Sample Data**, a Run button, and a Clear or Reset button. Load a sample or enter your own values, then run the simulation. Use **Back to Menu** or close the algorithm window to return to the menu.

### CPU scheduling

Use **Add Process** to add a row for each process. Both CPU algorithms support at least 10 processes. The number of rows determines the number of processes. Preemptive Priority also has **Remove Selected**.

| Input | What to enter |
| --- | --- |
| PID | A unique, nonnegative whole number identifying the process |
| Arrival Time | When the process becomes ready, starting from 0 |
| Burst Time | The CPU time needed; must be greater than 0 |
| Priority | Preemptive Priority only: a nonnegative whole number; smaller numbers have higher priority |
| Time Quantum | Round Robin only: the time allowed per turn; must be greater than 0 |

Results include a Gantt chart drawn to a time scale with idle periods; completion, turnaround, waiting, and response time for each process; average waiting, turnaround, and response time; CPU utilization; and throughput.

### Disk scheduling

Both disk algorithms support at least 20 requests. Separate requests with commas or spaces.

| Input | What to enter |
| --- | --- |
| Disk size | The number of cylinders; the default is 200 |
| Initial head position | The cylinder where the head starts |
| Request queue | The cylinder numbers to service |
| Initial direction | C-LOOK only: Up or Down |

Cylinders start at 0 and end at disk size minus 1. A disk size of 200 allows cylinders 0–199. SSTF accepts disk sizes of 2–100,000 and up to 100 requests. C-LOOK accepts disk sizes of 1–100,000 and up to 1,000 requests.

Results include the service order, movement for each step, total head movement, average seek distance, and a graph of the head's path. C-LOOK includes the return jump in the total and shows it as a dashed red line.

### Sample data and validation

The CPU modules use the same 10-process sample, with priorities added for Preemptive Priority and a quantum of 3 for Round Robin. To compare the disk algorithms using the same 20 requests, select **2 - Group demonstration (20 requests)** in SSTF. C-LOOK loads this queue by default.

These are group demonstration inputs. The facilitator's practice datasets and answer keys still need to be checked against the program before submission.

If an input is blank, negative, not a whole number, or outside the allowed range, the program displays a message explaining what to correct. Duplicate process IDs and zero burst times or quantum values are also rejected. Duplicate disk requests are allowed.

## Scheduling rules

CPU time starts at 0, idle time is included, and context-switch time is 0. CPU ties use earlier arrival, then lower PID. Priority uses smaller numbers first, with no aging; only a strictly higher priority interrupts a running process. In Round Robin, new arrivals are queued before the process whose quantum just ended.

SSTF distance ties use the lower cylinder number. Duplicate disk requests are served separately. C-LOOK jumps at pending requests rather than the physical disk boundary, and its return jump counts toward total movement.

## Testing

Open PowerShell in the project folder and run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File test.ps1
```

To also check the interface and executable JAR, run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File test.ps1 -Ui
```

The interface checks open and close application windows automatically. Expected and actual results are recorded in [docs/TEST-LOG.md](docs/TEST-LOG.md).

## Submission files

Create the source package with:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1 -Package
```

This creates `build/SourceCode.zip`, containing `src`, the executable JAR, this README, build and test scripts, tests, and project notes.

The complete assessment submission needs:

| File | Contents |
| --- | --- |
| `Documentation.pdf` | Algorithm explanations, hand-worked examples, comparisons using the same data, user manual, conclusions, references, and Appendices A–D: signed contributions, hand-solved practice problems, test log, and tool declarations |
| `Presentation.mp4` | A video of no more than 15 minutes, at least 720p, covering the introduction, algorithms, demonstration, and conclusion, with every member participating |
| `SourceCode.zip` | Source code, executable JAR, and README with the Java version, run instructions, and repository link |

Place these in a folder named `ICS26012_3ITE_Group7`. Follow the facilitator's submission instructions and set the folder sharing to **Anyone with the link – Viewer**. Complete the required tool declarations in Appendix D of the documentation.

## Before submission

- Confirm the assigned CPU pair with the facilitator. The general guidelines specify one non-preemptive and one preemptive algorithm, while this project's listed pair is Preemptive Priority and Round Robin.
- Verify the samples and results using the facilitator's practice datasets and answer keys.
- Test the executable JAR on the laboratory computer.

## Common problems

| Problem | What to do |
| --- | --- |
| `java`, `javac`, or `jar` is not recognized | Install JDK 17 or later and add its `bin` folder to PATH. PATH tells Windows where to find the commands. Reopen PowerShell afterward. |
| `UnsupportedClassVersionError` | Use Java 17 or later. |
| `Unable to access jarfile` | Check that PowerShell is open in the correct folder and that the JAR exists. Build the program first if running from the repository. |
| An input error appears | Correct the field named in the message, then run again. |
| Results are cut off | Enlarge the window and use the available scrollbars. Dense Gantt charts may still be difficult to read. |

Use small, practical values for demonstrations. Round Robin can become unresponsive with very large idle gaps or too many execution turns. Accumulated times near the 64-bit limit can also overflow.
